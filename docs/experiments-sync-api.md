# Experiment Sync API — backend contract

What the Header **skill** sends so a user's experiments show up on their dashboard.
This is the contract for the receiving endpoint. **The endpoint is live** — `POST
/api/v2/experiments` upserts on `client_key`, assigns a server id (`exp_srv_…`), and
renders the experiment in the web UI. The client side shipped in skill v0.14.0 and
calls it on every experiment lifecycle change.

> Nothing executes server-side. This is a **record/display** sync: store it, show it
> in the UI. No experiments run on Header infra.

---

## Endpoint

```
POST /api/v2/experiments
Authorization: Bearer hdr_sk_...        # the user's API key → resolves the account
Content-Type: application/json
```

- **Auth required.** Resolve the owning account from the API key. No key → the client
  never calls this (so a missing-auth path is just a normal `401`).
- **Idempotent UPSERT keyed by `client_key`** (`<installation_id>:<experiment_id>`).
  The same experiment is sent repeatedly as it progresses (`defined → run → analyzed →
  merged`) and on every edit — each call **updates the same record**, never creates a
  duplicate. Expect **many small writes per experiment**; make the write cheap and
  idempotent. The incoming `status` is **not** last-write-wins: the server adopts it
  only when it is a legal lifecycle transition from the stored one — see
  [Conflict semantics](#conflict-semantics-server-side) below.
- **Frequency:** one call per lifecycle command per experiment (`new`, `define`,
  `validate`, `run`, `analyze`, `merge`). Low volume per user, but bursty.

## Conflict semantics (server-side)

Since backend Phase 1C the server validates the incoming `status` against the stored
row before adopting it. One transaction, under a row lock, four outcomes:

| Situation | What the server does | Audit event |
|---|---|---|
| no row for `client_key` | inserts it (`201`) | — (the row is the record) |
| incoming `status` absent or equal to stored | refreshes descriptive fields only — stored `status` **and `result`** stand | — (nothing moved) |
| a **legal** lifecycle transition from the stored status | refreshes, adopts `status` + `result` | `state_transition` (`trigger: agent-sync`) |
| anything else | refreshes descriptive fields; stored `status`/`result` stand | `sync_status_ignored` |

"Descriptive fields" = kind, description, repo/machine identity, join keys, and the
raw `payload` — those always refresh. `status` and the projected `result` move only
together, on a legal transition. Server-side scheduling and user preferences
(horizon, reminder cadence, mute) are **never** written by sync, so a re-sync cannot
clobber what the user configured in the app.

Incoming legacy words are mapped to the unified lifecycle before the check
(`run → running`, `analyzed → verdict_pending`, `merged → concluded`; `defined` is the
same in both). The legal transitions between states this client can name:

- `defined → running` (start) · `running → verdict_pending` · `running → concluded`
- `verdict_pending → concluded` (confirm) · `verdict_pending → running` (reject)
- `concluded → running` (**reopen** — see below)
- `archived` accepts nothing — a stale re-sync can no longer resurrect a dismissed row

What this means for a client:

- **The response does not tell you which outcome you got.** `200 {"status": "stored"}`
  comes back either way (the v1 contract is unchanged), so a client that assumes its
  sync always wins can be silently wrong about server state. If you need the server's
  view, read it back: `GET /api/v2/experiments/{id}`.
- **You cannot overwrite what the user did in the Header UI** — with one deliberate
  exception: `concluded → running` is a *legal* transition (reopen), so re-syncing
  `run` after the user concluded genuinely reopens the experiment. It now leaves a
  `state_transition` event (`trigger: agent-sync`) rather than happening silently.
- **A re-analysis that doesn't change `status` doesn't replace the stored `result`.**
  Same-status re-syncs refresh the raw `payload` only; the projected result the
  dashboard displays updates when a legal status move carries it.
- **Skipping states can strand the server copy.** Sync is best-effort; if the `run`
  sync never landed, a later `analyzed` arrives as `defined → verdict_pending` — not a
  legal edge, so it is ignored. (A `merged` arriving over a stored `run` IS legal:
  `running → concluded`.) The descriptive fields still refresh; only the lifecycle
  state stays behind.

---

## Request body

Top level:

| Field | Type | Notes |
|---|---|---|
| `v` | int | Payload schema version (currently `1`). Version your parser on this. |
| `client_key` | string | **Idempotency key.** `<installation_id>:<experiment_id>`. Stable across re-syncs of the same experiment from the same machine. |
| `skill_version` | string | Header skill version that produced the payload (e.g. `0.14.0`). |
| `submitted_at` | string (ISO-8601 UTC) | When the client sent it. Display as "last synced". **Not a conflict-resolution key** — the server resolves status conflicts by transition legality, not recency. |
| `experiment` | object | See below. Always present. |
| `hypothesis` | object \| null | The claim this experiment tests (`statement`) plus audit-finding provenance. `null` only when the spec has no statement and no finding. |
| `audit_basis` | object | Which topic/goal/briefing the hypothesis came from. Fields may be empty strings. |
| `repo` | object | The repository the experiment targets. |
| `machine` | object | The machine that ran it. |
| `result` | object \| null | The analysis output. `null` until the experiment has been `analyze`d. See "result object". |

### `experiment`

| Field | Type | Notes |
|---|---|---|
| `id` | string | Client-local experiment id (unique per machine; globally unique with `installation_id`). |
| `kind` | string enum | `harness-change` \| `model-swap` \| `engine-swap` \| `generic`. (`engine-swap` = a model and/or reasoning-effort change, e.g. `adopt`. May carry other values if a future client sets a precise kind — treat as a label.) |
| `description` | string | Human title of the experiment. Safe to display. |
| `status` | string enum | `defined` \| `run` \| `analyzed` \| `merged`. **This is the "last status" the UI tracks.** Monotonic in normal use but don't assume it — the server adopts it only when it is a legal transition from the stored status (see [Conflict semantics](#conflict-semantics-server-side)). |
| `replicates` | int \| null | Replicates per (task, arm). |
| `non_inferiority_margin` | float \| null | δ for the success-rate non-inferiority gate. |
| `commit_ref` | string | The pinned git ref (e.g. `HEAD`). |
| `arms` | array<object> | The A/B (or A/A) arms. |
| `tasks` | array<object> | The tasks the agent runs. |

**`experiment.arms[]`**

| Field | Type | Notes |
|---|---|---|
| `label` | string | `A`, `B`, … |
| `model` | string | Model id; may be empty string (e.g. prompt-debt experiments don't change the model). |
| `effort` | string | Reasoning effort for the arm (`low`\|`medium`\|`high`\|`xhigh`\|`max`), or empty string when the arm inherits the harness default. Set on `engine-swap`. |
| `role` | string enum | `control` (label `A`) \| `treatment`. |
| `overrides` | string \| null | Relative **path** to the arm's override dir (e.g. `arms/B`), or `null`. **Path only — never file contents.** |

**`experiment.tasks[]`**

| Field | Type | Notes |
|---|---|---|
| `id` | string | Task id (`t1`, …). |
| `title` | string | Human label for the task. Safe to display. |
| `title_source` | string enum | `authored` (user wrote it; trustworthy) \| `derived` (summarized from the prompt's first heading — descriptive, treat as approximate) \| `id` (fallback = the task id). |
| `verify` | string | The verifier command (e.g. `pytest -x -q`). |
| `prompt_ref` | string | Path/reference to the prompt file on the user's machine. **For identity only — do not expect to fetch it.** |
| `prompt_sha256` | string (hex) \| "" | Content hash of the prompt, for dedupe. Empty if unavailable. |
| `prompt_bytes` | int | Size of the prompt file. |

> **The prompt BODY is never sent.** Only title + sha256 + byte count. Same for override
> files (paths only) and agent logs (never sent). Don't design fields expecting them.

### `hypothesis` (object | null)

`null` only when the spec has neither a `hypothesis:`/`description` nor a `ledger_key` — in practice it is almost always present.

| Field | Type | Notes |
|---|---|---|
| `statement` | string | **The full claim being tested, in words — the dashboard headline.** From the spec's `hypothesis:` field, falling back to `description`. Always sent from the spec, never reconstructed from the ledger. |
| `ledger_key` | string | Client-local stable key for the finding (e.g. `slim-claude-md`). **Not a server id** — treat as a per-user/per-repo label; good for grouping experiments that test the same finding. May be empty. |
| `title` | string | The finding's title. May be empty if the ledger had no record. |
| `source_url` | string | The briefing source article that motivated it. May be empty. |
| `disposition` | string | Latest ledger action: `surfaced` \| `applied` \| `dismissed` \| `snoozed` \| `wanted` \| "". |

### `audit_basis`

| Field | Type | Notes |
|---|---|---|
| `topic_id` | string | Header topic UUID the audit was enriched from. May be empty. |
| `goal_id` | string | Goal UUID. **Often empty** — resolve it server-side from `briefing_id` (a briefing belongs to a goal), or accept the client-supplied value when present. |
| `briefing_id` | string | The briefing UUID that enriched the audit. May be empty. |

These are your **join keys** to existing topic/goal/briefing tables.

### `repo`

| Field | Type | Notes |
|---|---|---|
| `key` | string | **Stable repo identity** = normalized git remote (e.g. `github.com/org/repo`), clone-agnostic. Falls back to a local path if no remote. Group experiments by this. |
| `name` | string | Repo basename. |
| `branch` | string | Current branch. May be empty. |
| `commit` | string | Short SHA of `commit_ref`. May be empty. |

### `machine`

| Field | Type | Notes |
|---|---|---|
| `installation_id` | string (UUID) | Stable per-machine id. Group experiments by machine; also the left half of `client_key`. |
| `hostname` | string | Machine hostname. |
| `os` | string | `linux` / `darwin` / … |
| `arch` | string | `x86_64` / `arm64` / … |

### `result` object (when `status` ≥ `analyzed`; else `null`)

Emitted verbatim from the client's analysis. **`cost` is the billed/"win" metric;
`success` is the non-inferiority guardrail.**

| Field | Type | Notes |
|---|---|---|
| `mode` | string | `ab` (A vs B) \| `aa` (noise-floor self-check). |
| `arms` | [string, string] | The two arm labels compared. |
| `tasks_paired` | int | Number of paired tasks in the analysis. |
| `n_per_arm` | [int, int] | Clean runs per arm. |
| `excluded_runs` | int | Runs dropped (agent error/timeout). May be absent → treat as 0. |
| `analysis_method` | string | `paired-by-task` \| `replicate-level`. |
| `bootstrap_iters` | int | Bootstrap resamples. |
| `non_inferiority_margin` | float | δ used. |
| `cost` | object | `{A_mean, B_mean, diff_mean_BA, ci95:[lo,hi], favorable:bool}` — USD per task, paired means; `favorable` = cost CI upper bound < 0. |
| `success` | object | `{A_rate, B_rate, diff_BA, ci95:[lo,hi], non_inferior:bool}` — success rates. |
| `per_task` | array | `[{task, A_cost, B_cost, diff_cost, A_succ, B_succ}]`. |
| `verdict` | string | Free-text verdict, e.g. `B wins`, `A wins`, `no proven win`, `underpowered`, `data degenerate`, `A/A OK …`, `A/A BIASED …`. Display as-is; key off the `cost.favorable` + `success.non_inferior` booleans for logic. |
| `reason` | string | Optional caveat (e.g. "only 1 task pair(s)…"). May be absent. |

---

## Response

**Success — `200` (updated) or `201` (created):**

```json
{
  "id": "exp_srv_abc123",
  "client_key": "5ce8a25c-...:slim-claude-md-20260527-141627",
  "url": "https://joinheader.com/experiments/exp_srv_abc123",
  "status": "stored"
}
```

The client surfaces `url` to the user ("view it at …"). `id` is your server-side record id.

`status: "stored"` means the **record** was persisted — not that the incoming
`experiment.status` was adopted. An illegal lifecycle move gets this same response
while the server keeps its own state (see
[Conflict semantics](#conflict-semantics-server-side)).

**Errors** (follow the existing skill error conventions):

| HTTP | Body `error.code` | When | Client behavior |
|---|---|---|---|
| `401` | — | Missing/invalid key | Reports "key rejected"; suggests `experiment_sync off`. |
| `403` | `EXPERIMENT_SYNC_FREE` | Dashboard sync is Pro-only and caller is on free tier. Include `can_start_trial: bool`. | Runs the trial/upgrade flow. |
| `429` | `EXPERIMENT_SYNC_QUOTA` | Paid tier at a cap. | Surfaces and backs off. |
| `400`/`422` | — | Malformed body | Surfaces; does not retry blindly. |
| `5xx` | — | Server error | Best-effort; retries on the next lifecycle edit. |

Sync is **best-effort on the client** — any non-2xx is logged locally (`.last-sync`
marker) and retried on the next edit. It never blocks the user's experiment. So a
brief outage or partial deploy is safe.

---

## Suggested data model

- **`experiments`** table: PK = server id; unique index on `(account_id, client_key)`
  for the upsert. Columns mirror the payload (or store `experiment` + `result` as JSONB
  and project the hot fields: `status`, `kind`, `repo_key`, `installation_id`,
  `topic_id`, `briefing_id`, `submitted_at`).
- **Joins:** `audit_basis.topic_id` / `goal_id` / `briefing_id` → existing tables.
  `repo.key` and `machine.installation_id` are good secondary group-bys for the UI
  ("experiments in this repo", "on this machine").
- `hypothesis.ledger_key` is a **client-local label**, not an FK — index it for grouping
  but don't assume it resolves to a server row.

## Beyond sync: the v2 lifecycle surface

The sync endpoint above is the v1 record/display door. Since backend Phase 1C the
**entire v2 experiment lifecycle** is reachable with the same `hdr_sk_` key — an agent
can capture, define, conclude and archive without the user opening the app:

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/api/v2/experiments` | v1 sync (this document) |
| `POST` | `/api/v2/experiments/capture` | capture an insight from a briefing (free) |
| `POST` | `/api/v2/experiments/{id}/upgrade` | attach hypothesis/criterion/horizon (the Pro gate) |
| `POST` | `/api/v2/experiments/{id}/start` | begin; consumes the per-account running cap |
| `POST` | `/api/v2/experiments/{id}/conclude` | record a verdict; attributed (see below) |
| `POST` | `/api/v2/experiments/{id}/reject` | "not yet" — extend instead of concluding |
| `POST` | `/api/v2/experiments/{id}/archive` | terminal dismiss |
| `PATCH` | `/api/v2/experiments/{id}/routing` | email/reminder/mute preferences |
| `GET` | `/api/v2/experiments?repo=<key>&status=<s>&since=<iso>` | list for the account |
| `GET` | `/api/v2/experiments/{id}` | one experiment + its result |

Responses carry `lifecycle_status` with the unified vocabulary
(`captured | defined | running | verdict_pending | concluded | archived`) alongside
the legacy `status` word this document uses.

### `POST /api/v2/experiments/{id}/reject`

The "not yet" answer to a drafted verdict: moves `verdict_pending → running` with an
extended horizon and clears the drafted verdict from `result` (it survives in the
audit trail).

```
POST /api/v2/experiments/{id}/reject
Authorization: Bearer hdr_sk_...
Content-Type: application/json

{
  "horizon": "30d",                 // optional: 7d | 15d | 30d | 90d
                                    // omitted → the experiment's original horizon
  "note": "needs another cycle"     // optional
}
```

- `409` unless the experiment is exactly in `verdict_pending`.
- `422` if no horizon can be resolved (none in the body, none stored), or the token is
  outside `7d | 15d | 30d | 90d`.
- `429` if the account is at its running cap — re-entering `running` consumes it.

Returns the updated experiment.

### Verdicts are attributed (`confirmed_by`)

A conclude through an `hdr_sk_` key records `"confirmed_by": "agent"` (and
`"source": "agent"`) in the stored result; a conclude by the user in the app records
`"user"`. Header weights these as a signal-quality tier —
`user_override > user_confirm > agent_confirm > auto_confirmed` — so an
agent-confirmed verdict is deliberately weaker evidence than a human-confirmed one.
The value derives from the credential; it **cannot** be set from the request body.

### Keys that require owner approval to start

API keys are trusted by default — an agent can capture, upgrade, conclude, reject and
archive freely. A key whose owner switched on the approval requirement gets, on
`POST /api/v2/experiments/{id}/start` **only**:

```
403 {"detail": "This API key requires owner approval to start experiments — start it from the app."}
```

Every other endpoint stays open to that key. This is **not transient — do not
retry.** Surface it and tell the user to start the experiment in Header; the
experiment waits in `defined` and nothing is lost.

---

## Ground-truth example (a real client payload, verbatim)

`status: analyzed`, tied to a finding, with a result. Note `goal_id` is empty here
(resolve from `briefing_id`), and `result` is embedded verbatim (its own indentation —
still valid JSON).

```json
{
  "v": 1,
  "client_key": "5ce8a25c-6d6d-4ce9-940f-364b43e78944:slim-claude-md-20260527-141627",
  "skill_version": "0.14.0",
  "submitted_at": "2026-05-28T21:44:36Z",
  "experiment": {
    "id": "slim-claude-md-20260527-141627",
    "kind": "harness-change",
    "description": "Slim CLAUDE.md: compress 4 skill-redundant sections into pointer paragraphs. 644 → 484 lines, ~2,200 token reduction per turn.",
    "status": "analyzed",
    "replicates": 3,
    "non_inferiority_margin": 0.02,
    "commit_ref": "HEAD",
    "arms": [
      {"label":"A","model":"","effort":"","role":"control","overrides":null},
      {"label":"B","model":"","effort":"","role":"treatment","overrides":"arms/B"}
    ],
    "tasks": [
      {"id":"t1","title":"Add a 'briefing_count' field to the v2 Goal model and expose it on GET /api/v2/goals/{id…","title_source":"derived","verify":"pytest tests/v2/ -x -q --tb=short","prompt_ref":"tasks/t1.md","prompt_sha256":"b2938df744349024dae64f2b7696626d522353f2ea92277e5e77179b21ee768a","prompt_bytes":308}
    ]
  },
  "hypothesis": {"statement":"Slimming CLAUDE.md keeps success non-inferior at materially lower per-turn token cost","ledger_key":"slim-claude-md","title":"Slim CLAUDE.md — 644 lines / ~9,739 tokens loaded every turn","source_url":"https://www.youtube.com/watch?v=PIdETjcXNIk","disposition":"surfaced"},
  "audit_basis": {"topic_id":"1991163f-be9c-4df2-a33c-046a4d1357e1","goal_id":"","briefing_id":"3c9b6bbd-b9e8-4dac-b06d-464272bc6800"},
  "repo": {"key":"github.com/org/synthesize-engine","name":"synthesize-engine","branch":"main","commit":"5214a29"},
  "machine": {"installation_id":"5ce8a25c-6d6d-4ce9-940f-364b43e78944","hostname":"dev-box","os":"linux","arch":"x86_64"},
  "result": {
    "mode":"ab","arms":["A","B"],"tasks_paired":1,"n_per_arm":[3,3],"bootstrap_iters":2000,
    "non_inferiority_margin":0.02,
    "cost":{"A_mean":3.346213,"B_mean":4.773920,"diff_mean_BA":1.427707,"ci95":[1.427707,1.427707],"favorable":false},
    "success":{"A_rate":1.0,"B_rate":1.0,"diff_BA":0.0,"ci95":[0.0,0.0],"non_inferior":true},
    "per_task":[{"task":"t1","A_cost":3.346213,"B_cost":4.773920,"diff_cost":1.427707,"A_succ":1.0,"B_succ":1.0}],
    "verdict":"underpowered","reason":"only 1 task pair(s) — need more before a decision"
  }
}
```

A freshly-`define`d experiment looks the same minus the analysis: `status:"defined"`,
`hypothesis` possibly `null`, and `result: null`.
