# Email Digest Automation and UI Design

## Goal

Make the detailed Gmail digest a daily, low-friction workflow: generate it automatically at a chosen local time, catch up once when OpenJarvis next starts after a missed time, let the user generate or tune it from the existing Vite application, and notify the desktop when it is ready. The CLI remains fully supported.

## Scope

This design extends the existing `email_digest` agent, history format, and `jarvis email-digest` command. It does not change the spoken `morning_digest` feature.

V1's workflow destination is the new in-app Email Digest page. A desktop notification contains a concise preview and opens that page. External delivery (Notion, Apple Notes, Google Docs, Slack, email-to-self, or webhooks) is intentionally deferred until a destination is selected; each requires distinct authentication, document ownership, and failure behavior.

## Architecture

Add a small email-digest application service as the single owner of generation and scheduling policy. The CLI, HTTP routes, and scheduled runner call this service instead of each constructing a separate `Jarvis` request. It will:

- merge configured defaults with one-run overrides;
- ensure only one generation runs at once;
- invoke `Jarvis.ask(..., agent="email_digest", agent_kwargs=...)` off the HTTP event loop;
- expose the current run state and the latest saved history record;
- persist scheduled-run state separately from report history;
- emit a completion event suitable for the browser and desktop notification layers.

The service is intentionally separate from `TaskScheduler`. The existing morning-digest helpers persist `TaskScheduler` rows but `jarvis serve` does not start that scheduler, while the server's `AgentScheduler` schedules managed agents, not the existing `email_digest` agent. Reusing either would make a daily schedule appear configured without reliably running. The server will own one lightweight email-digest scheduler instead.

## Configuration and Schedule State

Extend `[email_digest]` with:

```toml
schedule_enabled = false
schedule_time = "06:00"
timezone = "America/Los_Angeles"
catch_up_on_start = true
notify_on_complete = true
```

The page edits these values and the existing digest defaults. The CLI continues to use its flags for a one-off run, overriding defaults without rewriting the configuration.

Store scheduler state in a private JSON file alongside email-digest history. It records the last attempted scheduled date, last successful scheduled date, current/last run status, error text, and completion timestamp. It contains no email content.

Every server startup, and then once per minute while the server is running, the scheduler evaluates the configured local time:

- before the time, it waits;
- at or after the time, it starts one scheduled run for that local date when no successful or manually generated digest exists after that day's scheduled time;
- if the app was off at the configured time, the first evaluation after startup starts that same run immediately when catch-up is enabled;
- a failed automatic run is recorded as failed and is not retried automatically until the following scheduled day. The page offers an explicit retry;
- a manual run never changes the selected schedule, and a successful manual run after the scheduled time satisfies that day's need so the scheduler does not duplicate it.

The timezone is explicit rather than inferred from the browser. A valid IANA timezone is required; the existing configured timezone is used as the initial value.

## HTTP API

Add an `APIRouter` under `/api/email-digest` and include it from the application factory.

| Endpoint | Behavior |
| --- | --- |
| `GET /api/email-digest` | Return the latest report's safe metadata and Markdown, plus current run and schedule status. Return `404` only when no report exists, with status still available through the schedule endpoint. |
| `POST /api/email-digest/generate` | Start an asynchronous manual generation using optional, validated one-run overrides. Return `202` with a run identifier; return `409` if one is already running. |
| `GET /api/email-digest/runs/{run_id}` | Return `queued`, `running`, `succeeded`, or `failed`, including safe error text and completion metadata. |
| `GET /api/email-digest/history` | Return a bounded list of safe history metadata; `GET /api/email-digest/history/{digest_date}` returns that date's Markdown and metadata. |
| `GET /api/email-digest/schedule` | Return configured schedule/defaults and the persisted scheduler state. |
| `PUT /api/email-digest/schedule` | Validate and persist schedule/default changes, then re-evaluate the schedule. |

Responses never expose collected email bodies or Gmail URLs. The report Markdown remains the same user-visible artifact already saved by the agent.

## Frontend Experience

Add `/email-digest` to the existing React router and sidebar. It is a practical work surface, not a landing page:

- a compact header shows whether a digest is ready, generating, failed, or overdue, along with the generated time and email/window counts;
- `Generate now` begins a manual run and polls its run endpoint while rendering an in-place progress state; it is disabled during an existing run;
- the main panel renders the latest report Markdown with the current privacy policy unchanged;
- a history control lets the user inspect recent reports;
- a compact settings drawer edits the daily time, timezone, catch-up and notification toggles, and the existing generation defaults (`hours`, `max_emails`, unread-only, sent/promotions/social inclusion, and compare-previous-digest).

The frontend gets typed request helpers in its existing `lib/api.ts`. It uses the existing proxy/auth path and Sonner for in-app errors and confirmations.

When a run succeeds in Tauri, request notification permission when needed and send a native notification containing the title, total email count, and up to two action-item snippets. Clicking the notification/deep link should open the Email Digest route when platform support permits; otherwise it simply opens OpenJarvis. In a browser, the page shows the same in-app completion state without requiring browser-notification permission.

## Error Handling

- Missing Gmail credentials, model failures, bad Gmail queries, malformed timezones, and invalid numeric options are returned as clear `4xx` or `5xx` API details and stored as safe run errors.
- Concurrent manual or scheduled starts return a single shared in-progress status instead of starting duplicate local-model work.
- A missing report is an empty state with a `Generate now` control, not a failed page.
- History load errors leave the prior report visible when possible and show a non-blocking error.
- Notification failures never change an otherwise successful digest run.

## Testing

Add focused pytest coverage for the service, scheduling policy, routes, and config persistence:

- defaults and one-run override merging;
- the single-flight generation guard and success/failure state transitions;
- regular scheduled execution, missed-time startup catch-up, manual-run suppression of a duplicate scheduled run, and no repeated automatic retry after a failure;
- API validation, `202`/`409` behavior, report/history privacy fields, and route registration;
- scheduler startup and shutdown from `jarvis serve`.

Add Vitest coverage for typed API helpers and the Email Digest page's empty, loading, ready, failure, and settings-save states. Add a targeted Tauri-facing test or manual verification checklist for permission denial and notification failure, because native notification delivery is platform-owned.

## Acceptance Criteria

- `jarvis email-digest --fresh` and `jarvis email-digest` preserve current behavior.
- A configured daily schedule runs while the OpenJarvis server/desktop app is alive.
- Starting OpenJarvis after a missed daily time generates exactly one catch-up digest when enabled.
- Users can generate a digest and alter its parameters from the Vite application without using the CLI.
- The finished digest is readable inside OpenJarvis and a successful desktop run can notify the user without writing a desktop text file.
- No endpoint or scheduler state stores or returns full email bodies or Gmail URLs.
