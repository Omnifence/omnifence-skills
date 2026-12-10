# Account configuration that changes an integration

What a moderation job checks, and what a rejection `reason` says, depends on the account's
own configuration. Read this before you write code that branches on a decision.

**Do not change an account's configuration on the user's behalf.** These are live
production settings for every job the account submits, not integration scaffolding.
Read them to understand the decisions the integration will receive, and report what you
find. Change one only when the user explicitly asks.

Reading needs no extra scope. Every write — the toggles and custom categories — needs the
`account:config` scope, which is **off by default on API keys**, so an integration key gets
`403 FORBIDDEN`. That is deliberate: a key that only submits content must not be able to
switch coverage off. Point the user to the dashboard under **Account**; do not ask for the
scope on the integration key.

## Custom categories

A custom category is the account's own prohibited-content rule, written in plain language.
Every **enabled** category runs on **every endpoint** — text, image, video and audio — and
a match rejects the job exactly as a built-in policy breach does.

This matters to an integration for one reason: `reason` is not a fixed enum. It can name a
category the account invented, by the category's `slug`. Code that maps a rejection to
internal handling must treat `reason` as free text and must not switch on a closed set of
values.

| Method   | Endpoint                                              | Purpose                                    | Scope            |
| -------- | ----------------------------------------------------- | ------------------------------------------ | ---------------- |
| `GET`    | `/api/v1/me/custom-categories`                        | List the categories and the account limit  | none             |
| `POST`   | `/api/v1/me/custom-categories`                        | Create a category                          | `account:config` |
| `POST`   | `/api/v1/me/custom-categories/generate-prompt`        | Draft a system prompt from a description   | `account:config` |
| `PUT`    | `/api/v1/me/custom-categories/{id}`                   | Update a category, or enable/disable it    | `account:config` |
| `DELETE` | `/api/v1/me/custom-categories/{id}`                   | Delete a category                          | `account:config` |

`generate-prompt` runs a model call, so it has its own budget of **30 calls per account per
clock hour**, on top of the per-minute rate limit. Past that budget it returns
`429 RATE_LIMITED` with `retry-after` (the seconds until the next hour) and
`x-ratelimit-scope: custom-category-generation`. Do not retry it on a short backoff: the
budget does not come back until the next hour. Do not call it in a loop or from integration
code at all; it is a drafting aid for a person writing a category.

```bash
curl https://api.omnifence.ai/api/v1/me/custom-categories \
  -H "Authorization: Bearer $OMNIFENCE_API_KEY"
```

```json
{
  "categories": [
    {
      "category_id": "9f1c2d3e-4b5a-6789-abcd-ef0123456789",
      "name": "Coffee",
      "slug": "coffee",
      "description": "References to coffee, coffee beans, drinking coffee",
      "system_prompt": "Set is_prohibited to true if the content shows coffee, coffee beans, or a person drinking coffee.",
      "enabled": true,
      "created_at": "2026-08-01T09:12:00.000Z",
      "updated_at": "2026-08-01T09:12:00.000Z"
    }
  ],
  "count": 1,
  "limit": 10
}
```

A job rejected by that category carries the slug in the `reason`:

```json
{ "is_prohibited": true, "reason": "The image contains references to coffee and coffee beans (coffee)." }
```

The `slug` is derived from the `name`, is immutable, and is the stable identifier. Match on
the slug, not on the sentence around it, if the integration needs to route a rejection by
category. Audio is judged on its transcript, so a custom category fires there only when the
speech matches it.

## Per-account check toggles

`GET /api/v1/me/moderation-config` returns the toggles and a catalogue of the built-in
toggles (`nsfw` and `text`) with display metadata.

```json
{
  "enabled_categories": { "nsfw": false, "default_<id>": false },
  "catalogue": { "nsfw": { "label": "…", "description": "…", "icon": "…" }, "text": { "…": "…" } }
}
```

`enabled_categories` holds only the checks switched off. A key that is absent, or `true`, is
enabled.

| Check                     | Toggleable | Effect on the integration                                                   |
| ------------------------- | ---------- | --------------------------------------------------------------------------- |
| AI Adult General          | No         | Runs on image and video while any default or custom category is enabled.    |
| Underage                  | No         | Always runs on image and video. Child-safety checks cannot be switched off. |
| NSFW label                | Yes        | Off: the check does not run and `nsfw` is absent from the result.           |
| Text moderation           | Yes        | Off: text jobs pass unchecked.                                              |
| Default policy categories | Yes, each  | Off: that category no longer rejects on the workflows it covers.            |

Check these before you promise the user a behaviour:

- **`nsfw: false`** — do not write code that reads `result.nsfw` as a required field. It is
  absent, not `false`.
- **`text: false`** — every layer 1 text check becomes a **silent pass**. Enabled custom
  categories do **not** override the toggle; they are skipped with the rest of the text
  check. Image, video and audio are unaffected. If the plan includes a text layer and the
  account has text moderation off, say so at the step 4 checkpoint. The integration is not
  fail-closed in any useful sense until the user turns it on.

## Default policy categories

The built-in policy is split into default categories, and the account can switch each one
off. `GET /api/v1/me/default-categories` lists the ones that can be switched, with their
state and the workflows each applies to. It never returns the policy prompts, and it never
lists child-safety categories — those always run.

```json
{
  "categories": [
    { "id": "default_<id>", "name": "…", "enabled": false, "workflows": ["text", "image", "video", "video-frame", "audio"] }
  ]
}
```

With every default category off and no enabled custom category, image and video jobs do
not run AI Adult General at all: only Underage (and NSFW, when on) can act on them, and
the account is not charged for AI Adult General. Text and audio still run the text check,
which keeps child-safety categories that cannot be switched off.

Read the IDs from the endpoint; do not hard-code them. A switched-off default category is
content the account has chosen to allow. If the user expects the integration to block
something a disabled category covers, say so at the step 4 checkpoint rather than working
around it in code.

`PUT /api/v1/me/moderation-config` writes the toggles (`account:config` scope). Allowed keys
are `nsfw`, `text`, and the `default_*` IDs; values are booleans. The body is the complete
new state, so an omitted key is treated as enabled — a partial PUT silently re-enables
anything it leaves out.

## Risk scores per category

A completed text or audio job, and each completed text batch item, can carry two
informational objects next to the decision:

- `scores` — one number per built-in policy category, keyed by the category ID without the
  `default_` prefix that `enabled_categories` and `GET /api/v1/me/default-categories` use (for
  example `violence` for `default_violence`). Strip the prefix to match a score to its setting.
- `custom_scores` — one number per custom category, keyed by the category `slug`.

Each value is from `0` (clearly does not match) to `1` (clearly matches), with two decimals.
They appear on `GET /api/v1/job/{id}`, the job webhook, and each item of a text batch read
and the batch webhook. Image and video jobs do not return risk scores.

```json
{
  "is_prohibited": false,
  "scores": { "violence": 0.71 },
  "custom_scores": { "coffee": 0.05 }
}
```

Rules for an integration:

- **`is_prohibited` is the decision. The scores never are.** A score can be high on a pass
  and low on a rejection. Never release, hold or reject content on a score. Use the scores
  only on top of the verdict: a review queue for passed content above a threshold the user
  picks, a dashboard, an operator view.
- **Both objects are optional.** They are absent on an image or video job, on a
  `queued`, `processing` or `failed` job, and on a completed job that produced no score. Any single key can be missing. Read
  them with a fallback (`job.scores ?? {}`) and never require a key.
- **Disabled categories are not scored**, and child-safety categories never appear.
- **Read the keys from the data; do not hard-code a list.** The set of default categories
  and the account's custom categories can change.
- Audio uses the same keys as text, scored on the transcript.

## API key attribution

A job records the API key it was submitted with. `GET /api/v1/job/{id}` and
`GET /api/v1/jobs` return `api_key_id` and `api_key_name` (both `null` for a job submitted
from a dashboard session, and for jobs created before attribution shipped).

**Recommend one API key per approved call site**, named after the site. It costs nothing,
and it turns the job list and the CSV export into a per-site audit trail: which call site
produced which decisions, and which one started failing. A single shared key throws that
away permanently — attribution is stamped at submission time and cannot be reconstructed
afterwards. It also means a leaked or rotated key takes down one call site, not all of
them.

## Exporting decisions for operators

`GET /api/v1/jobs/export?from=<ISO 8601>&to=<ISO 8601>` streams a CSV of the jobs created in
the window. Both bounds are required; `from` is inclusive and `to` is exclusive, so use the
start of the day after the last day wanted.

Columns include `job_id`, `type`, `status`, `is_prohibited`, `created_at`, `completed_at`,
`api_key_id`, `api_key_name`, `prompt`, `reason`, and one column per moderation category.

This is the operator surface for the rejection reasons the integration logs but never shows
to end users. Name it when the user asks where rejections can be reviewed.
