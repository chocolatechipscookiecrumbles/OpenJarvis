# Structured Email Digest Triage Design

## Goal

Make the Email Digest page explain what it is doing, show exactly how the current digest relates to the prior digest, and present inbox triage as readable, consistent work lanes instead of one undifferentiated Markdown document.

The structured JSON artifact is the source of truth. Markdown remains a deterministic, backward-compatible rendering for `jarvis email-digest`, existing history files, and copy/export workflows.

## Existing Constraints

- `EmailDigestPage` currently polls a run every two seconds, but a run exposes only lifecycle status and timestamps.
- `EmailDigestService` receives one opaque `str` from `Jarvis.ask()`, so it cannot distinguish collection, comparison, analysis, and persistence.
- `EmailDigestAgent` already has normalized email records, categories, stable thread IDs, important items, and computed deltas. It currently sends the whole prior history record to the model and saves only raw Markdown plus partial metadata.
- Existing history and API privacy behavior remains mandatory: never save or return full bodies or collector-provided Gmail URLs. The UI may construct a direct Gmail link from the already stored opaque Gmail message ID.
- Existing Markdown history must remain readable; no migration or re-generation of old digests is required.

## Scope

This is an extension of the delivered email-digest automation/UI design, not a replacement for its scheduler, CLI, or route structure.

In scope:

- versioned structured digest history;
- deterministic triage lanes and Markdown rendering;
- phase-based live generation status;
- explicit prior-digest comparison metadata;
- a checked-in prompt/output template;
- a structured React digest view with legacy Markdown fallback;
- read-only `Open in Gmail` actions that direct the user to the referenced message without mutating Gmail.

Out of scope:

- manual action completion tracking;
- raw email bodies, collector-provided Gmail URLs, reply drafts, or inbox mutation;
- a second model call solely to compare history;
- automatic migration of existing history records;
- changing schedule policy or the CLI command surface.

## Architecture

### 1. Versioned Artifact

Create `src/openjarvis/email_digest_contract.py` with Pydantic models for `EmailDigestArtifactV1`, `DigestSummary`, `DigestComparison`, `TriageItem`, `LowValueGroup`, and `DigestAnalysis`.

`EmailDigestArtifactV1` is composed by Python, validated before persistence, and stored as `structured_digest` inside the existing per-day history JSON record. The record also stores `schema_version: 1` and `prompt_version: "email_digest_triage_v1"`.

```json
{
  "schema_version": 1,
  "prompt_version": "email_digest_triage_v1",
  "window": { "start": "...", "end": "...", "hours_back": 24 },
  "summary": {
    "matched_email_count": 42,
    "included_email_count": 42,
    "action_count": 3,
    "warning_count": 0,
    "bullets": ["..."]
  },
  "comparison": {
    "enabled": true,
    "previous_digest_date": "2026-07-10",
    "previous_important_item_count": 6,
    "new_priority_count": 5,
    "ongoing_priority_count": 2,
    "matching_basis": "gmail_thread_id_or_sender_subject",
    "used_prior_email_bodies": false
  },
  "lanes": {
    "act_now": [],
    "time_sensitive": [],
    "read": [],
    "low_value": []
  },
  "low_value_groups": [],
  "suggested_plan": []
}
```

Every `TriageItem` retains only safe existing identity and classification fields: `stable_id`, opaque Gmail `message_id`, sender, subject/title, received time, categories, priority score, and the model-written `why_it_matters`, `key_details`, `suggested_next_action`, `deadline`, and `deadline_confidence`. It must not contain a body, collector-provided Gmail URL, recipients, or prompt input.

### 2. Deterministic Triage and Model Analysis

Add pure functions in `email_digest_contract.py` that build candidate items from the collector output and assign each one lane from the existing categories and priority order:

| Lane | Deterministic categories |
| --- | --- |
| `act_now` | `security_alert`, `deadline` |
| `time_sensitive` | `routine_security_notice`, `job_specific`, `event_signup`, `finance_travel`, `order_problem`, `school_admin` |
| `read` | `direct_human`, `priority_sender`, `important_fyi`, `unknown` |
| `low_value` | `generic_job_alert`, `promotion`, `newsletter`, `receipt_order`, `low_value_notification` |

When an email has several categories, it enters the earliest applicable lane in the table. The item still displays every category. This preserves the current classification policy while making the page's highlighting explainable.

The model receives the current safe candidate items plus a compact comparison summary. It returns one `DigestAnalysis` JSON object containing only summary bullets, enrichment keyed by existing `stable_id`, and suggested plan items. It cannot create new email identities, change their lane, or use a past email body. Unknown IDs, missing required fields, and malformed JSON are validation failures.

If analysis validation fails, persist and render a deterministic artifact with empty model enrichments and an explicit safe warning. Do not make a second unbounded generation request; the user still receives a usable categorized digest and a precise failure signal.

### 3. Standard Prompt and Renderer

Create `configs/openjarvis/prompts/email_digest_triage_v1.md`. It is the source-controlled output/skill template and must state:

- the `DigestAnalysis` JSON shape and no-Markdown requirement;
- lane meanings, category ordering, and the prohibition on promoting generic job alerts without an explicit deadline;
- required evidence boundaries for `why_it_matters`, deadlines, and suggested actions;
- fixed confidence values: `explicit`, `inferred`, and `none`;
- the requirement to reference only supplied current item IDs;
- the privacy rule: no email bodies, Gmail URLs, or invented facts.

Replace the hard-coded prose prompt in `EmailDigestAgent._build_system_prompt()` with loading this template and serializing the supported input. Store `prompt_version` with every new artifact so future templates can coexist with old saved records.

Create `src/openjarvis/email_digest_renderer.py`. Its pure `render_email_digest_markdown(artifact)` function generates the existing report sections from the artifact. The CLI continues to print `run.markdown_report`, and old history records keep their existing `markdown_report` without modification.

### 4. Honest Run Progress

Extend `EmailDigestRun.safe_dict()` and the TypeScript `EmailDigestRun` interface with:

```text
phase: queued | collecting_email | classifying | comparing_previous_digest |
       generating_analysis | saving_digest | complete | failed
progress_percent: 0 | 15 | 40 | 55 | 75 | 95 | 100
status_message: string
comparison_preview: null | { previous_digest_date, previous_important_item_count,
                               new_priority_count, ongoing_priority_count,
                               used_prior_email_bodies: false }
```

The percentages mark completed phases, not fabricated token-level model progress. `EmailDigestService` owns thread-safe run updates. Its generator interface gains a service-owned progress reporter, and `_generate_with_jarvis()` passes that reporter only as an internal `agent_kwargs` callback. `EmailDigestAgent` reports immediately before and after collection, deterministic triage, comparison, model analysis, and history persistence. User-supplied HTTP options cannot set progress fields.

The comparison preview makes the prior batch explicit: its date, the count of prior important items compared, newly surfaced and ongoing priority counts, and the constant `used_prior_email_bodies: false`. A newly surfaced priority has a current stable ID that was absent from the previous digest; an ongoing priority has a stable ID in both. Stable IDs use Gmail thread ID when available and normalized sender plus subject as the fallback. The UI uses the labels `Newly surfaced` and `Ongoing`; it does not expose `thread` as a headline metric. When comparison is disabled or history is absent, the phase reports that fact rather than implying a comparison occurred.

### 5. API, History, and Privacy

Modify the existing endpoints rather than adding a parallel API:

- `GET /api/email-digest` and `GET /history/{digest_date}` return the safe `structured_digest` when present, as well as derived `markdown_report` for compatibility.
- `GET /history` returns compact safe summaries: dates, window counts, action count, lane counts, and comparison counts. It omits the full artifact and Markdown.
- `GET /runs/{run_id}` returns phase/progress/comparison preview until completion; a completed run remains compatible with current status handling.

`EmailDigestService._safe_record()` gains an explicit structured-digest sanitizer rather than relying only on removing two known keys. Its tests must prove that nested bodies, URLs, recipient lists, and prompt input cannot escape through API or history summaries.

### 6. React Experience

Refactor `frontend/src/pages/EmailDigestPage.tsx` into small sibling components with one responsibility each. The default experience is a fast summary with detail available through inline expansion. The page remains read-only: it does not dismiss, snooze, mark read, archive, or otherwise mutate Gmail.

- `DigestRunProgress`: a phase label, fixed-width progress bar, safe comparison preview, and failure/retry state. A stale prior digest stays visible during generation.
- `DigestOverview`: a compact metrics row for `Scanned`, `Act now`, `Newly surfaced`, and `Ongoing`, plus the window and warnings.
- `TriageLane`: dense accessible item lists for `Act now`, `Time-sensitive`, `Read`, and `Low value`. Each item shows sender, subject, category chips, why it matters, deadline confidence, and next action when present. Selecting an item expands its detail inline without replacing the summary.
- `DigestComparison`: newly surfaced and ongoing priority counts with a plain statement of exactly what prior context was used and how matching works.
- `OpenInGmailButton`: an external-link icon command that calls `buildGmailMessageUrl(messageId)` and opens the referenced message in a new browser tab. The URL is constructed in the frontend as `https://mail.google.com/mail/#all/<encoded-message-id>`; the original collected URL is never persisted or returned.
- `LegacyDigest`: the existing `react-markdown` rendering path for records with no `structured_digest`.

On landscape desktop, use three columns: action and time-sensitive work in the widest left column; labeled `Read` and `Low value` summaries in the middle; comparison and history in a narrow right rail. `Read` and `Low value` must show category labels and counts, not only total item counts. On narrower screens, collapse to one column in the same priority order. The primary view uses structured data. Markdown is not parsed to infer UI state. History selection remains unchanged, and legacy records simply display their saved Markdown.

## File Map

| File | Change |
| --- | --- |
| `src/openjarvis/email_digest_contract.py` | New validated artifact, safe analysis schema, deterministic lane assignment, and artifact composition. |
| `src/openjarvis/email_digest_renderer.py` | New deterministic Markdown renderer. |
| `configs/openjarvis/prompts/email_digest_triage_v1.md` | New versioned output/skill template. |
| `src/openjarvis/agents/email_digest.py` | Build candidates/deltas, report phases, validate model analysis, compose/persist artifact, and return rendered Markdown. |
| `src/openjarvis/email_digest_service.py` | Add progress reporter/result types and safe run metadata. |
| `src/openjarvis/tools/email_digest_history.py` | Persist/load structured artifacts and derive compact history summaries. |
| `src/openjarvis/server/email_digest_routes.py` | Expose safe structured data and progress extensions through existing endpoints. |
| `frontend/src/lib/api.ts` | Add discriminated TypeScript types for the artifact, progress phases, and API payloads. |
| `frontend/src/pages/EmailDigestPage.tsx` | Orchestrate loading, polling, history selection, settings, and structured/legacy display. |
| `frontend/src/components/EmailDigest/DigestRunProgress.tsx` | Render honest generation phase progress and comparison preview. |
| `frontend/src/components/EmailDigest/DigestWorkspace.tsx` | Render the responsive action-first three-column workspace. |
| `frontend/src/components/EmailDigest/TriageLane.tsx` | Render labeled lanes, inline item expansion, and read-only Gmail actions. |
| `frontend/src/lib/email-digest-view.ts` | Own view-state, comparison labels, category summaries, and Gmail-link construction. |
| `docs/user-guide/email-digest.md` | Document lanes, phase status, comparison semantics, and JSON-first compatibility. |
| `tests/agents/test_email_digest.py` | Contract, prompt, comparison, fallback, and rendered Markdown behavior. |
| `tests/test_email_digest_service.py` | Thread-safe phase transitions and safe progress payloads. |
| `tests/tools/test_email_digest_history.py` | Persistence, summary projection, backward compatibility, and nested privacy. |
| `tests/server/test_email_digest_routes.py` | Run/API structured payloads and privacy. |
| `frontend/src/lib/email-digest-view.test.ts` | View state, phase display, legacy fallback, and lane rendering helpers. |

## Delivery Order

1. Establish the contract, deterministic lane assignment, renderer, and prompt template with pure unit tests.
2. Integrate the agent, history, service progress, and HTTP projections; preserve CLI output and legacy history behavior.
3. Build the structured React view and progress experience using the expanded API.
4. Update documentation and run focused backend/frontend verification.

Each stage leaves a usable system. Stage 2 alone gives the CLI standardized output plus transparent run state; Stage 3 adds the intended page experience without changing the underlying artifact.

## Acceptance Criteria

- A new history record contains a valid `structured_digest`, a schema version, a prompt version, and derived Markdown.
- The same collector input always receives the same lane assignment before model enrichment.
- A malformed model response produces a safe categorized fallback rather than losing the digest or exposing raw data.
- A running API response visibly advances through real phases and never claims token-level progress.
- The page says whether a previous digest was compared, its date, item counts, newly surfaced/ongoing counts, the matching rule, and that no prior email bodies were used.
- New records render as structured lanes; old records still render their existing Markdown.
- The landscape layout uses available width for action, labeled lower-priority summaries, and comparison/history without reducing the action queue's prominence; narrow screens preserve the same priority order in one column.
- Every structured item with a Gmail message ID has an accessible `Open in Gmail` command that opens the referenced message in a new tab without changing message state.
- CLI behavior, schedule behavior, existing route paths, and the no-body/no-collector-URL privacy boundary remain intact.
