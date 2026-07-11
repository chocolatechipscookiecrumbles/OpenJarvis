# Email Digest Structured Triage Usability Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace the Email Digest page's opaque generation state and raw-Markdown primary view with a versioned JSON-first digest, honest phase progress, an action-first responsive workspace, explicit previous-digest comparison, and read-only links to referenced Gmail messages.

**Architecture:** Python deterministically assigns collected messages to triage lanes and compares stable IDs with the prior digest. The model returns only validated analysis fields; Python composes the versioned artifact and derives Markdown for CLI and legacy compatibility. Existing REST endpoints expose safe structured records and live run phases, while React renders the artifact directly and constructs Gmail deep links from opaque message IDs.

**Tech Stack:** Python 3.10+, Pydantic 2, FastAPI, pytest, React 19, TypeScript 5.7, Tailwind CSS 4, Lucide React, Vitest, Vite.

## Global Constraints

- The structured JSON artifact is the source of truth; Markdown is derived from it.
- Preserve `jarvis email-digest`, scheduling behavior, and all existing `/api/email-digest` route paths.
- Never persist or return full email bodies, recipients, prompt input, or collector-provided Gmail URLs.
- `Open in Gmail` is read-only and uses `https://mail.google.com/mail/#all/<encoded-message-id>` constructed in the frontend.
- Do not mark read, archive, dismiss, snooze, draft, reply, or otherwise mutate Gmail.
- Use `Newly surfaced` and `Ongoing` as user-facing comparison labels; do not expose thread counts as headline metrics.
- Progress percentages represent completed phases only: `0`, `15`, `40`, `55`, `75`, `95`, and `100`.
- New records use schema version `1` and prompt version `email_digest_triage_v1`.
- Existing Markdown-only history records remain readable without migration.
- Add no new runtime or frontend dependencies.

---

## File Structure

- Create `src/openjarvis/email_digest_contract.py`: strict Pydantic artifact/analysis models, stable ID handling, deterministic lane assignment, category summaries, and artifact composition.
- Create `src/openjarvis/email_digest_renderer.py`: pure Markdown rendering from `EmailDigestArtifactV1`.
- Create `configs/openjarvis/prompts/email_digest_triage_v1.md`: checked-in model-output contract and evidence rules.
- Modify `src/openjarvis/agents/email_digest.py`: orchestrate collection, comparison, validated analysis, artifact persistence, Markdown rendering, and progress callbacks.
- Modify `src/openjarvis/tools/email_digest_history.py`: rename comparison output around priorities and add compact safe history summaries.
- Modify `src/openjarvis/email_digest_service.py`: own thread-safe run phases and pass a progress reporter into generation.
- Modify `src/openjarvis/server/email_digest_routes.py`: return safe structured records, compact history, and expanded run state through existing endpoints.
- Modify `frontend/src/lib/api.ts`: add exact structured digest and run-progress types.
- Create `frontend/src/lib/email-digest-view.ts`: pure view state, category summary, comparison copy, and Gmail URL helpers.
- Create `frontend/src/components/EmailDigest/DigestRunProgress.tsx`: accessible phase progress.
- Create `frontend/src/components/EmailDigest/TriageLane.tsx`: dense labeled lanes, inline detail, and read-only Gmail navigation.
- Create `frontend/src/components/EmailDigest/DigestWorkspace.tsx`: metrics and responsive three-column landscape layout.
- Modify `frontend/src/pages/EmailDigestPage.tsx`: retain fetching/settings orchestration and select structured versus legacy presentation.
- Modify `docs/user-guide/email-digest.md`: document the delivered JSON-first experience and comparison semantics.

### Task 1: Strict Artifact Contract and Deterministic Markdown

**Files:**
- Create: `src/openjarvis/email_digest_contract.py`
- Create: `src/openjarvis/email_digest_renderer.py`
- Create: `tests/test_email_digest_contract.py`
- Create: `tests/test_email_digest_renderer.py`

**Interfaces:**
- Consumes: normalized collector dictionaries with `window`, `counts`, `warnings`, `emails`, and `groups`.
- Produces: `EmailDigestArtifactV1`, `DigestAnalysis`, `DigestComparison`, `assign_triage_lane(categories)`, `compose_email_digest_artifact(collected, *, analysis, comparison, new_priority_ids, ongoing_priority_ids)`, and `render_email_digest_markdown(artifact)`.

- [ ] **Step 1: Write failing contract tests**

```python
from __future__ import annotations

import pytest
from pydantic import ValidationError

from openjarvis.email_digest_contract import (
    DigestAnalysis,
    DigestComparison,
    assign_triage_lane,
    compose_email_digest_artifact,
)


def _collected() -> dict:
    return {
        "window": {
            "start": "2026-07-10T08:00:00+08:00",
            "end": "2026-07-11T08:00:00+08:00",
            "hours_back": 24,
        },
        "counts": {"after_time_filter": 3, "included": 3},
        "warnings": [],
        "emails": [
            {
                "message_id": "m-action",
                "thread_id": "t-action",
                "date": "2026-07-11T07:30:00+08:00",
                "sender": "Recruiter <r@example.com>",
                "subject": "Interview availability",
                "categories": ["direct_human", "deadline"],
                "priority_score": 90,
            },
            {
                "message_id": "m-read",
                "thread_id": "t-read",
                "date": "2026-07-11T06:30:00+08:00",
                "sender": "Professor <p@example.edu>",
                "subject": "Office hours update",
                "categories": ["direct_human", "school_admin"],
                "priority_score": 60,
            },
            {
                "message_id": "m-low",
                "thread_id": "t-low",
                "date": "2026-07-11T05:30:00+08:00",
                "sender": "Jobs <jobs@example.com>",
                "subject": "Recommended jobs",
                "categories": ["generic_job_alert"],
                "priority_score": 10,
            },
        ],
        "groups": {"generic_job_alert": ["m-low"]},
    }


def test_assign_triage_lane_uses_first_matching_priority_lane():
    assert assign_triage_lane(["direct_human", "deadline"]) == "act_now"
    assert assign_triage_lane(["direct_human", "school_admin"]) == "time_sensitive"
    assert assign_triage_lane(["important_fyi"]) == "read"
    assert assign_triage_lane(["promotion"]) == "low_value"


def test_compose_artifact_preserves_safe_identity_and_comparison_status():
    analysis = DigestAnalysis.model_validate(
        {
            "summary_bullets": ["One item needs action today."],
            "items": [
                {
                    "stable_id": "thread:t-action",
                    "why_it_matters": "The recruiter requested availability.",
                    "key_details": ["Reply before 4 PM."],
                    "suggested_next_action": "Send two available time windows.",
                    "deadline": "2026-07-11T16:00:00+08:00",
                    "deadline_confidence": "explicit",
                }
            ],
            "suggested_plan": ["Reply to the recruiter first."],
        }
    )
    comparison = DigestComparison(
        enabled=True,
        previous_digest_date="2026-07-10",
        previous_important_item_count=2,
        new_priority_count=1,
        ongoing_priority_count=1,
        matching_basis="gmail_thread_id_or_sender_subject",
        used_prior_email_bodies=False,
    )

    artifact = compose_email_digest_artifact(
        _collected(),
        analysis=analysis,
        comparison=comparison,
        new_priority_ids={"thread:t-action"},
        ongoing_priority_ids={"thread:t-read"},
    )

    assert artifact.schema_version == 1
    assert artifact.summary.action_count == 1
    assert artifact.lanes.act_now[0].message_id == "m-action"
    assert artifact.lanes.act_now[0].comparison_status == "newly_surfaced"
    assert artifact.lanes.time_sensitive[0].comparison_status == "ongoing"
    assert artifact.low_value_groups[0].category == "generic_job_alert"


def test_contract_rejects_private_or_unknown_fields():
    with pytest.raises(ValidationError):
        DigestAnalysis.model_validate(
            {
                "summary_bullets": [],
                "items": [],
                "suggested_plan": [],
                "gmail_url": "https://mail.google.com/private",
            }
        )
```

- [ ] **Step 2: Run the contract tests to verify failure**

Run: `uv run pytest tests/test_email_digest_contract.py -q`

Expected: FAIL with `ModuleNotFoundError: No module named 'openjarvis.email_digest_contract'`.

- [ ] **Step 3: Implement the strict models and lane assignment**

```python
from __future__ import annotations

from collections.abc import Iterable, Mapping
from typing import Any, Literal

from pydantic import BaseModel, ConfigDict, Field

TriageLaneName = Literal["act_now", "time_sensitive", "read", "low_value"]
ComparisonStatus = Literal["newly_surfaced", "ongoing", "not_compared"]
DeadlineConfidence = Literal["explicit", "inferred", "none"]

LANE_CATEGORY_ORDER: tuple[tuple[TriageLaneName, frozenset[str]], ...] = (
    ("act_now", frozenset({"security_alert", "deadline"})),
    (
        "time_sensitive",
        frozenset(
            {
                "routine_security_notice",
                "job_specific",
                "event_signup",
                "finance_travel",
                "order_problem",
                "school_admin",
            }
        ),
    ),
    ("read", frozenset({"direct_human", "priority_sender", "important_fyi", "unknown"})),
    (
        "low_value",
        frozenset(
            {
                "generic_job_alert",
                "promotion",
                "newsletter",
                "receipt_order",
                "low_value_notification",
            }
        ),
    ),
)


class StrictModel(BaseModel):
    model_config = ConfigDict(extra="forbid")


class DigestWindow(StrictModel):
    start: str
    end: str
    hours_back: int


class DigestAnalysisItem(StrictModel):
    stable_id: str
    why_it_matters: str = ""
    key_details: list[str] = Field(default_factory=list)
    suggested_next_action: str = ""
    deadline: str = ""
    deadline_confidence: DeadlineConfidence = "none"


class DigestAnalysis(StrictModel):
    summary_bullets: list[str] = Field(default_factory=list)
    items: list[DigestAnalysisItem] = Field(default_factory=list)
    suggested_plan: list[str] = Field(default_factory=list)


class DigestComparison(StrictModel):
    enabled: bool
    previous_digest_date: str = ""
    previous_important_item_count: int = 0
    new_priority_count: int = 0
    ongoing_priority_count: int = 0
    matching_basis: Literal["gmail_thread_id_or_sender_subject"] = (
        "gmail_thread_id_or_sender_subject"
    )
    used_prior_email_bodies: Literal[False] = False


class TriageItem(StrictModel):
    stable_id: str
    message_id: str
    sender: str
    subject: str
    received_at: str
    categories: list[str]
    priority_score: int = 0
    comparison_status: ComparisonStatus = "not_compared"
    why_it_matters: str = ""
    key_details: list[str] = Field(default_factory=list)
    suggested_next_action: str = ""
    deadline: str = ""
    deadline_confidence: DeadlineConfidence = "none"


class DigestLanes(StrictModel):
    act_now: list[TriageItem] = Field(default_factory=list)
    time_sensitive: list[TriageItem] = Field(default_factory=list)
    read: list[TriageItem] = Field(default_factory=list)
    low_value: list[TriageItem] = Field(default_factory=list)


class LowValueGroup(StrictModel):
    category: str
    count: int


class DigestSummary(StrictModel):
    matched_email_count: int
    included_email_count: int
    action_count: int
    warning_count: int
    warnings: list[str] = Field(default_factory=list)
    bullets: list[str] = Field(default_factory=list)


class EmailDigestArtifactV1(StrictModel):
    schema_version: Literal[1] = 1
    prompt_version: Literal["email_digest_triage_v1"] = "email_digest_triage_v1"
    window: DigestWindow
    summary: DigestSummary
    comparison: DigestComparison
    lanes: DigestLanes
    low_value_groups: list[LowValueGroup] = Field(default_factory=list)
    suggested_plan: list[str] = Field(default_factory=list)


def assign_triage_lane(categories: Iterable[str]) -> TriageLaneName:
    values = set(categories)
    for lane, lane_categories in LANE_CATEGORY_ORDER:
        if values & lane_categories:
            return lane
    return "read"


def stable_id_for_email(email: Mapping[str, Any]) -> str:
    thread_id = str(email.get("thread_id", "")).strip()
    if thread_id:
        return f"thread:{thread_id}"
    sender = str(email.get("sender", "")).lower().strip()
    subject = str(email.get("subject", "")).lower().strip()
    return f"subject:{sender}:{subject}"
```

In the same file, implement artifact composition:

```python
def compose_email_digest_artifact(
    collected: Mapping[str, Any],
    *,
    analysis: DigestAnalysis,
    comparison: DigestComparison,
    new_priority_ids: set[str],
    ongoing_priority_ids: set[str],
) -> EmailDigestArtifactV1:
    emails = [dict(email) for email in collected.get("emails", [])]
    current_ids = {stable_id_for_email(email) for email in emails}
    analysis_by_id = {item.stable_id: item for item in analysis.items}
    unknown_ids = set(analysis_by_id) - current_ids
    if unknown_ids:
        raise ValueError(f"Analysis referenced unknown stable IDs: {sorted(unknown_ids)}")

    lanes = DigestLanes()
    for email in emails:
        stable_id = stable_id_for_email(email)
        enrichment = analysis_by_id.get(stable_id)
        if stable_id in new_priority_ids:
            comparison_status: ComparisonStatus = "newly_surfaced"
        elif stable_id in ongoing_priority_ids:
            comparison_status = "ongoing"
        else:
            comparison_status = "not_compared"
        item = TriageItem(
            stable_id=stable_id,
            message_id=str(email.get("message_id", "")),
            sender=str(email.get("sender", "")),
            subject=str(email.get("subject", "")),
            received_at=str(email.get("date", "")),
            categories=[str(value) for value in email.get("categories", [])],
            priority_score=int(email.get("priority_score", 0)),
            comparison_status=comparison_status,
            why_it_matters=enrichment.why_it_matters if enrichment else "",
            key_details=list(enrichment.key_details) if enrichment else [],
            suggested_next_action=enrichment.suggested_next_action if enrichment else "",
            deadline=enrichment.deadline if enrichment else "",
            deadline_confidence=enrichment.deadline_confidence if enrichment else "none",
        )
        getattr(lanes, assign_triage_lane(item.categories)).append(item)

    for lane_name in ("act_now", "time_sensitive", "read", "low_value"):
        getattr(lanes, lane_name).sort(
            key=lambda item: (item.priority_score, item.received_at),
            reverse=True,
        )

    low_value_categories = LANE_CATEGORY_ORDER[-1][1]
    groups = collected.get("groups", {})
    low_value_groups = [
        LowValueGroup(category=str(category), count=len(message_ids))
        for category, message_ids in groups.items()
        if category in low_value_categories and isinstance(message_ids, list)
    ]
    low_value_groups.sort(key=lambda group: (-group.count, group.category))
    counts = collected.get("counts", {})
    warnings = [str(value) for value in collected.get("warnings", [])]
    return EmailDigestArtifactV1(
        window=DigestWindow.model_validate(collected["window"]),
        summary=DigestSummary(
            matched_email_count=int(counts.get("after_time_filter", len(emails))),
            included_email_count=int(counts.get("included", len(emails))),
            action_count=len(lanes.act_now),
            warning_count=len(warnings),
            warnings=warnings,
            bullets=list(analysis.summary_bullets),
        ),
        comparison=comparison,
        lanes=lanes,
        low_value_groups=low_value_groups,
        suggested_plan=list(analysis.suggested_plan),
    )
```

- [ ] **Step 4: Write the failing Markdown renderer test**

```python
from openjarvis.email_digest_contract import (
    DigestAnalysis,
    DigestComparison,
    compose_email_digest_artifact,
)
from openjarvis.email_digest_renderer import render_email_digest_markdown


def _renderer_collected() -> dict:
    return {
        "window": {
            "start": "2026-07-10T08:00:00+08:00",
            "end": "2026-07-11T08:00:00+08:00",
            "hours_back": 24,
        },
        "counts": {"after_time_filter": 0, "included": 0},
        "warnings": [],
        "emails": [],
        "groups": {},
    }


def test_renderer_uses_fixed_sections_and_omits_private_fields():
    artifact = compose_email_digest_artifact(
        _renderer_collected(),
        analysis=DigestAnalysis(
            summary_bullets=["One action needs attention."],
            items=[],
            suggested_plan=["Handle the deadline first."],
        ),
        comparison=DigestComparison(enabled=False),
        new_priority_ids=set(),
        ongoing_priority_ids=set(),
    )

    markdown = render_email_digest_markdown(artifact)

    assert markdown.startswith("# Email Digest")
    assert "## Act Now" in markdown
    assert "## Time-Sensitive" in markdown
    assert "## Read" in markdown
    assert "## Low Value" in markdown
    assert "## Comparison With Previous Digest" in markdown
    assert "## Suggested Plan" in markdown
    assert "gmail_url" not in markdown
    assert "recipients" not in markdown
```

- [ ] **Step 5: Implement deterministic Markdown rendering**

```python
from __future__ import annotations

from openjarvis.email_digest_contract import EmailDigestArtifactV1, TriageItem


def _render_item(item: TriageItem) -> list[str]:
    deadline = item.deadline or "No deadline identified"
    action = item.suggested_next_action or "No action needed unless you want to follow up."
    why = item.why_it_matters or "Categorized from the current email metadata."
    return [
        f"### {item.subject}",
        f"- From: {item.sender}",
        f"- Received: {item.received_at}",
        f"- Categories: {', '.join(item.categories)}",
        f"- Why it matters: {why}",
        f"- Deadline: {deadline} ({item.deadline_confidence})",
        f"- Suggested next action: {action}",
        "",
    ]


def render_email_digest_markdown(artifact: EmailDigestArtifactV1) -> str:
    lines = [
        "# Email Digest",
        "",
        "## Summary",
        f"- Scanned: {artifact.summary.matched_email_count} emails",
        f"- Act now: {artifact.summary.action_count} items",
        f"- Newly surfaced: {artifact.comparison.new_priority_count} priorities",
        f"- Ongoing: {artifact.comparison.ongoing_priority_count} priorities",
    ]
    lines.extend(f"- {bullet}" for bullet in artifact.summary.bullets)
    lines.append("")
    for heading, items in (
        ("Act Now", artifact.lanes.act_now),
        ("Time-Sensitive", artifact.lanes.time_sensitive),
        ("Read", artifact.lanes.read),
        ("Low Value", artifact.lanes.low_value),
    ):
        lines.extend([f"## {heading}", ""])
        if not items:
            lines.extend(["No items.", ""])
        for item in items:
            lines.extend(_render_item(item))
    lines.extend(["## Comparison With Previous Digest", ""])
    if artifact.comparison.enabled and artifact.comparison.previous_digest_date:
        lines.extend(
            [
                f"Compared with {artifact.comparison.previous_digest_date}.",
                f"- Newly surfaced priorities: {artifact.comparison.new_priority_count}",
                f"- Ongoing priorities: {artifact.comparison.ongoing_priority_count}",
                "- Previous email bodies used: no",
                "",
            ]
        )
    else:
        lines.extend(["No previous digest comparison was available.", ""])
    lines.extend(["## Suggested Plan", ""])
    lines.extend(
        f"{index}. {item}"
        for index, item in enumerate(artifact.suggested_plan, start=1)
    )
    return "\n".join(lines).strip() + "\n"
```

- [ ] **Step 6: Run and commit Task 1**

Run: `uv run pytest tests/test_email_digest_contract.py tests/test_email_digest_renderer.py -q`

Expected: PASS.

```bash
git add src/openjarvis/email_digest_contract.py src/openjarvis/email_digest_renderer.py tests/test_email_digest_contract.py tests/test_email_digest_renderer.py
git commit -m "feat: add structured email digest contract"
```

### Task 2: Versioned Prompt and Agent Composition

**Files:**
- Create: `configs/openjarvis/prompts/email_digest_triage_v1.md`
- Modify: `src/openjarvis/agents/email_digest.py:19-255`
- Modify: `src/openjarvis/tools/email_digest_history.py:101-125`
- Modify: `tests/agents/test_email_digest.py:18-134`
- Modify: `tests/tools/test_email_digest_history.py:67-81`

**Interfaces:**
- Consumes: Task 1 models/renderer, `email_digest_collect` JSON, prior safe history, and optional `_progress_reporter(phase, percent, message, comparison_preview)`.
- Produces: one validated saved `structured_digest`, derived Markdown, renamed priority deltas, and ordered phase callbacks.

- [ ] **Step 1: Replace the agent success fixture with validated JSON and assert persisted structure**

```python
mock_engine.generate.return_value = {
    "content": json.dumps(
        {
            "summary_bullets": ["One recruiter reply needs attention."],
            "items": [
                {
                    "stable_id": "thread:t1",
                    "why_it_matters": "The recruiter requested interview availability.",
                    "key_details": ["They asked for times this week."],
                    "suggested_next_action": "Send two available time windows.",
                    "deadline": "",
                    "deadline_confidence": "none",
                }
            ],
            "suggested_plan": ["Reply to the recruiter."],
        }
    ),
    "finish_reason": "stop",
    "usage": {},
}

progress: list[tuple[str, int]] = []
agent = EmailDigestAgent(
    mock_engine,
    "test-model",
    tools=[],
    history_dir=str(tmp_path),
    compare_previous_digest=False,
    _progress_reporter=lambda phase, percent, message, preview=None: progress.append(
        (phase, percent)
    ),
)

with patch.object(agent._executor, "execute", return_value=collect_result):
    result = agent.run("Generate email digest")

saved = json.loads((tmp_path / "2026-07-09.json").read_text(encoding="utf-8"))
assert saved["schema_version"] == 1
assert saved["prompt_version"] == "email_digest_triage_v1"
assert saved["structured_digest"]["lanes"]["read"][0]["message_id"] == "m1"
assert saved["markdown_report"] == result.content
assert "body" not in json.dumps(saved["structured_digest"])
assert progress == [
    ("collecting_email", 15),
    ("classifying", 40),
    ("comparing_previous_digest", 55),
    ("comparing_previous_digest", 55),
    ("generating_analysis", 75),
    ("saving_digest", 95),
]
```

Add a malformed-response test where the engine returns `{"content": "not json"}` and assert the run still saves an artifact with deterministic lanes, empty enrichment strings, and a warning containing `Model analysis could not be validated`.

- [ ] **Step 2: Update delta tests to use priority language**

```python
deltas = compute_email_digest_deltas(current_items, previous)

assert deltas == {
    "previous_digest_date": "2026-07-08",
    "previous_important_item_count": 1,
    "new_priority_ids": ["thread:new"],
    "ongoing_priority_ids": ["thread:old"],
    "matching_basis": "gmail_thread_id_or_sender_subject",
    "used_prior_email_bodies": False,
}
```

- [ ] **Step 3: Run focused tests to verify contract failures**

Run: `uv run pytest tests/agents/test_email_digest.py tests/tools/test_email_digest_history.py -q`

Expected: FAIL because the agent still requests Markdown and the delta helper still returns `new_threads`/`continued_threads`.

- [ ] **Step 4: Add the versioned prompt template**

```markdown
# Email Digest Analysis Contract v1

Return exactly one JSON object. Do not return Markdown or code fences.

The object must contain:
- `summary_bullets`: 3-6 concise strings grounded in supplied current messages.
- `items`: one analysis object for each supplied high-context `stable_id`.
- `suggested_plan`: 1-5 ordered action strings.

Each item object must contain exactly:
- `stable_id`
- `why_it_matters`
- `key_details` as a list of strings
- `suggested_next_action`
- `deadline`
- `deadline_confidence`, one of `explicit`, `inferred`, or `none`

Use only supplied current stable IDs. Do not invent messages, senders, dates, actions, or deadlines. Generic job alerts remain low value unless the supplied categories include `deadline`. Do not include bodies, recipients, Gmail URLs, or reply drafts. Previous-digest input contains comparison metadata only; never imply that prior email bodies were reviewed.
```

- [ ] **Step 5: Implement priority deltas and the JSON-first agent flow**

Replace `compute_email_digest_deltas()` with an exact return shape matching Step 2. In `EmailDigestAgent.__init__`, consume `_progress_reporter` before calling `super()`:

```python
self._progress_reporter = kwargs.pop(
    "_progress_reporter",
    lambda phase, percent, message, preview=None: None,
)
```

Load the prompt from `configs/openjarvis/prompts/email_digest_triage_v1.md`. If it cannot be read, skip model generation, use `DigestAnalysis()`, and append `Email digest analysis prompt was unavailable; showing deterministic triage.` to the artifact warnings. Do not fall back to the old Markdown prompt. Rework `run()` in this exact order:

```python
self._progress_reporter("collecting_email", 15, "Collecting Gmail messages", None)
collect_result = self._executor.execute(collect_call)
if not collect_result.success:
    self._emit_turn_end(turns=1, success=False)
    return AgentResult(content=collect_result.content, tool_results=[collect_result], turns=1)

collected = json.loads(collect_result.content)
self._progress_reporter("classifying", 40, "Organizing messages by priority", None)
important_items = _important_items_from_emails(collected.get("emails", []))

self._progress_reporter(
    "comparing_previous_digest",
    55,
    "Comparing with the previous digest",
    None,
)
previous_digest = None
deltas = None
if self._compare_previous_digest:
    previous_digest = load_latest_email_digest_before(
        self._history_dir,
        collected["window"]["end"],
    )
    if previous_digest:
        deltas = compute_email_digest_deltas(important_items, previous_digest)

comparison = DigestComparison(
    enabled=deltas is not None,
    previous_digest_date=str((deltas or {}).get("previous_digest_date", "")),
    previous_important_item_count=int(
        (deltas or {}).get("previous_important_item_count", 0)
    ),
    new_priority_count=len((deltas or {}).get("new_priority_ids", [])),
    ongoing_priority_count=len((deltas or {}).get("ongoing_priority_ids", [])),
)
self._progress_reporter(
    "comparing_previous_digest",
    55,
    "Previous digest comparison ready" if deltas else "No previous digest available",
    comparison.model_dump(),
)

model_input = {
    "current_items": important_items,
    "counts": collected["counts"],
    "warnings": collected.get("warnings", []),
    "comparison": comparison.model_dump(),
}
self._progress_reporter("generating_analysis", 75, "Writing digest analysis", comparison.model_dump())
result = self._generate(
    [
        Message(role=Role.SYSTEM, content=self._build_system_prompt()),
        Message(role=Role.USER, content=json.dumps(model_input, ensure_ascii=False)),
    ]
)
raw_analysis = self._strip_think_tags(result.get("content", ""))
analysis_warning = ""
try:
    analysis = DigestAnalysis.model_validate_json(raw_analysis)
except (ValueError, ValidationError):
    analysis = DigestAnalysis()
    analysis_warning = "Model analysis could not be validated; showing deterministic triage."

if analysis_warning:
    collected.setdefault("warnings", []).append(analysis_warning)
artifact = compose_email_digest_artifact(
    collected,
    analysis=analysis,
    comparison=comparison,
    new_priority_ids=set((deltas or {}).get("new_priority_ids", [])),
    ongoing_priority_ids=set((deltas or {}).get("ongoing_priority_ids", [])),
)
report = render_email_digest_markdown(artifact)
self._progress_reporter("saving_digest", 95, "Saving digest", comparison.model_dump())
```

Save `schema_version`, `prompt_version`, `structured_digest`, sanitized `emails`, `important_items`, and `markdown_report`. Do not save the full `previous_digest`, model input, raw model output, email bodies, recipients, or `gmail_url`.

- [ ] **Step 6: Run and commit Task 2**

Run: `uv run pytest tests/agents/test_email_digest.py tests/tools/test_email_digest_history.py tests/test_email_digest_contract.py tests/test_email_digest_renderer.py -q`

Expected: PASS.

```bash
git add configs/openjarvis/prompts/email_digest_triage_v1.md src/openjarvis/agents/email_digest.py src/openjarvis/tools/email_digest_history.py tests/agents/test_email_digest.py tests/tools/test_email_digest_history.py
git commit -m "feat: generate validated email digest artifacts"
```

### Task 3: Honest Run Progress and Safe API Projections

**Files:**
- Modify: `src/openjarvis/email_digest_service.py:24-372`
- Modify: `src/openjarvis/server/email_digest_routes.py:40-111`
- Modify: `tests/test_email_digest_service.py:14-138`
- Modify: `tests/server/test_email_digest_routes.py:19-95`

**Interfaces:**
- Consumes: agent progress callback and saved `EmailDigestArtifactV1` records.
- Produces: `ProgressReporter`, expanded `EmailDigestRun.safe_dict()`, compact history responses, and safe date-specific structured records.

- [ ] **Step 1: Write failing service progress tests**

```python
def test_run_reports_monotonic_real_phases(tmp_path):
    def generate(options: dict, report_progress) -> str:
        report_progress("collecting_email", 15, "Collecting Gmail messages", None)
        report_progress("classifying", 40, "Organizing messages by priority", None)
        report_progress(
            "comparing_previous_digest",
            55,
            "Previous digest comparison ready",
            {
                "previous_digest_date": "2026-07-10",
                "previous_important_item_count": 4,
                "new_priority_count": 2,
                "ongoing_priority_count": 1,
                "matching_basis": "gmail_thread_id_or_sender_subject",
                "used_prior_email_bodies": False,
            },
        )
        report_progress("generating_analysis", 75, "Writing digest analysis", None)
        report_progress("saving_digest", 95, "Saving digest", None)
        return "# Email Digest"

    service = _service(tmp_path, generator=generate)
    run = service.run_sync({}, source="manual")

    assert run.safe_dict()["phase"] == "complete"
    assert run.safe_dict()["progress_percent"] == 100
    assert run.safe_dict()["status_message"] == "Email digest ready"
    assert run.safe_dict()["comparison_preview"]["new_priority_count"] == 2


def test_failed_run_preserves_last_completed_phase(tmp_path):
    def generate(options: dict, report_progress) -> str:
        report_progress("collecting_email", 15, "Collecting Gmail messages", None)
        raise RuntimeError("model unavailable")

    run = _service(tmp_path, generator=generate).run_sync({}, source="manual")

    assert run.status == "failed"
    assert run.phase == "failed"
    assert run.progress_percent == 15
    assert run.error == "model unavailable"
```

- [ ] **Step 2: Write failing route privacy and summary tests**

```python
assert run.json()["phase"] in {
    "collecting_email",
    "classifying",
    "comparing_previous_digest",
    "generating_analysis",
    "saving_digest",
    "complete",
}

history_item = history.json()[0]
assert set(history_item) == {
    "digest_date",
    "window_start",
    "window_end",
    "email_count",
    "action_count",
    "lane_counts",
    "comparison",
}
assert "message_id" not in str(history_item)

detail = await client.get("/api/email-digest/history/2026-07-10")
assert detail.json()["structured_digest"]["lanes"]["act_now"][0]["message_id"] == "m1"
assert "body" not in str(detail.json())
assert "gmail_url" not in str(detail.json())
```

- [ ] **Step 3: Run service and route tests to verify failure**

Run: `uv run pytest tests/test_email_digest_service.py tests/server/test_email_digest_routes.py -q`

Expected: FAIL because generators accept one argument and run payloads do not contain phase fields.

- [ ] **Step 4: Implement thread-safe progress state**

Define these interfaces in `email_digest_service.py`:

```python
ProgressReporter = Callable[[str, int, str, dict[str, Any] | None], None]
Generator = Callable[[dict[str, Any], ProgressReporter], str]


@dataclass(slots=True)
class EmailDigestRun:
    run_id: str
    source: str
    options: dict[str, Any]
    status: str = "queued"
    phase: str = "queued"
    progress_percent: int = 0
    status_message: str = "Queued"
    comparison_preview: dict[str, Any] | None = None
    started_at: Optional[str] = None
    completed_at: Optional[str] = None
    error: str = ""
    markdown_report: str = ""
    callbacks: list[RunCallback] = field(default_factory=list, repr=False)

    def safe_dict(self) -> dict[str, Any]:
        return {
            "run_id": self.run_id,
            "source": self.source,
            "status": self.status,
            "phase": self.phase,
            "progress_percent": self.progress_percent,
            "status_message": self.status_message,
            "comparison_preview": copy.deepcopy(self.comparison_preview),
            "started_at": self.started_at,
            "completed_at": self.completed_at,
            "error": self.error,
        }
```

In `_execute()`, create a closure that acquires `self._lock`, rejects a lower percentage than the run already has, updates only the safe fields above, and copies the comparison preview. Call `self._generator(run.options, report_progress)`. On success set `status="succeeded"`, `phase="complete"`, `progress_percent=100`, and `status_message="Email digest ready"`. On failure set `status="failed"`, `phase="failed"`, preserve the last percentage, and set `status_message="Email digest generation failed"`.

Update `_generate_with_jarvis(options, report_progress)` to pass `_progress_reporter` through `agent_kwargs`:

```python
agent_kwargs = dict(options)
agent_kwargs["_progress_reporter"] = report_progress
with Jarvis() as jarvis:
    return str(
        jarvis.ask(
            "Generate my detailed email digest",
            agent="email_digest",
            agent_kwargs=agent_kwargs,
        )
    )
```

Update all injected test generators to accept the second callback parameter.

- [ ] **Step 5: Implement allowlisted API/history projections**

Make `_history_summary()` construct a new dictionary rather than copying the record:

```python
def _history_summary(record: dict[str, Any]) -> dict[str, Any]:
    artifact = record.get("structured_digest") or {}
    lanes = artifact.get("lanes") or {}
    comparison = artifact.get("comparison") or {}
    return {
        "digest_date": record.get("digest_date", ""),
        "window_start": record.get("window_start", ""),
        "window_end": record.get("window_end", ""),
        "email_count": record.get("email_count", 0),
        "action_count": len(lanes.get("act_now", [])),
        "lane_counts": {
            "act_now": len(lanes.get("act_now", [])),
            "time_sensitive": len(lanes.get("time_sensitive", [])),
            "read": len(lanes.get("read", [])),
            "low_value": len(lanes.get("low_value", [])),
        },
        "comparison": {
            "enabled": bool(comparison.get("enabled", False)),
            "new_priority_count": int(comparison.get("new_priority_count", 0)),
            "ongoing_priority_count": int(comparison.get("ongoing_priority_count", 0)),
        },
    }
```

In `EmailDigestService._safe_record()`, use an allowlist and schema validation:

```python
@staticmethod
def _safe_record(record: Mapping[str, Any]) -> dict[str, Any]:
    allowed_record_keys = {
        "digest_date",
        "window_start",
        "window_end",
        "email_count",
        "thread_count",
        "schema_version",
        "prompt_version",
        "markdown_report",
    }
    safe = {
        key: copy.deepcopy(value)
        for key, value in record.items()
        if key in allowed_record_keys
    }
    safe["emails"] = [
        {
            key: copy.deepcopy(value)
            for key, value in email.items()
            if key
            in {
                "message_id",
                "thread_id",
                "date",
                "sender",
                "subject",
                "categories",
                "priority_score",
                "body_truncated",
                "reply_draft_eligible",
            }
        }
        for email in record.get("emails", [])
        if isinstance(email, Mapping)
    ]
    structured = record.get("structured_digest")
    if structured is not None:
        try:
            safe["structured_digest"] = EmailDigestArtifactV1.model_validate(
                structured
            ).model_dump()
        except ValidationError:
            pass
    return safe
```

The date-specific endpoint may return safe `emails` metadata and `structured_digest`; the compact history endpoint must use only `_history_summary()`.

- [ ] **Step 6: Run and commit Task 3**

Run: `uv run pytest tests/test_email_digest_service.py tests/server/test_email_digest_routes.py tests/server/test_email_digest_scheduler.py tests/cli/test_email_digest_cmd.py -q`

Expected: PASS.

```bash
git add src/openjarvis/email_digest_service.py src/openjarvis/server/email_digest_routes.py tests/test_email_digest_service.py tests/server/test_email_digest_routes.py
git commit -m "feat: expose email digest generation progress"
```

### Task 4: Frontend Types and Pure Usability Helpers

**Files:**
- Modify: `frontend/src/lib/api.ts:123-201`
- Create: `frontend/src/lib/email-digest-view.ts`
- Modify: `frontend/src/lib/email-digest-view.test.ts:1-26`

**Interfaces:**
- Consumes: Task 3 REST payloads.
- Produces: exact TypeScript artifact/run types, `getEmailDigestViewState()`, `buildGmailMessageUrl()`, `summarizeLaneCategories()`, and `describeComparison()`.

- [ ] **Step 1: Write failing pure helper tests**

```typescript
import { describe, expect, it } from 'vitest';
import {
  buildGmailMessageUrl,
  describeComparison,
  getEmailDigestViewState,
  summarizeLaneCategories,
} from './email-digest-view';

describe('email digest view helpers', () => {
  it('keeps a prior report visible while a new run is generating', () => {
    expect(
      getEmailDigestViewState({
        report: { markdown_report: '# Yesterday' },
        activeRun: { status: 'running' },
      }),
    ).toBe('generating');
  });

  it('constructs a read-only Gmail deep link from the opaque message id', () => {
    expect(buildGmailMessageUrl('msg/with space')).toBe(
      'https://mail.google.com/mail/#all/msg%2Fwith%20space',
    );
  });

  it('summarizes all category labels with counts', () => {
    expect(
      summarizeLaneCategories([
        { categories: ['direct_human', 'school_admin'] },
        { categories: ['direct_human'] },
      ]),
    ).toEqual([
      { category: 'direct_human', label: 'Direct replies', count: 2 },
      { category: 'school_admin', label: 'School & admin', count: 1 },
    ]);
  });

  it('explains comparison without using thread jargon', () => {
    expect(
      describeComparison({
        enabled: true,
        previous_digest_date: '2026-07-10',
        previous_important_item_count: 6,
        new_priority_count: 5,
        ongoing_priority_count: 2,
        matching_basis: 'gmail_thread_id_or_sender_subject',
        used_prior_email_bodies: false,
      }),
    ).toBe('Compared with Jul 10: 5 newly surfaced, 2 ongoing.');
  });
});
```

- [ ] **Step 2: Run frontend tests to verify failure**

Run: `cd frontend && npm test -- email-digest-view.test.ts`

Expected: FAIL because `email-digest-view.ts` does not exist.

- [ ] **Step 3: Add exact API types**

```typescript
export type EmailDigestLaneName = 'act_now' | 'time_sensitive' | 'read' | 'low_value';
export type EmailDigestComparisonStatus = 'newly_surfaced' | 'ongoing' | 'not_compared';
export type EmailDigestDeadlineConfidence = 'explicit' | 'inferred' | 'none';

export interface EmailDigestTriageItem {
  stable_id: string;
  message_id: string;
  sender: string;
  subject: string;
  received_at: string;
  categories: string[];
  priority_score: number;
  comparison_status: EmailDigestComparisonStatus;
  why_it_matters: string;
  key_details: string[];
  suggested_next_action: string;
  deadline: string;
  deadline_confidence: EmailDigestDeadlineConfidence;
}

export interface EmailDigestComparison {
  enabled: boolean;
  previous_digest_date: string;
  previous_important_item_count: number;
  new_priority_count: number;
  ongoing_priority_count: number;
  matching_basis: 'gmail_thread_id_or_sender_subject';
  used_prior_email_bodies: false;
}

export interface EmailDigestArtifact {
  schema_version: 1;
  prompt_version: 'email_digest_triage_v1';
  window: { start: string; end: string; hours_back: number };
  summary: {
    matched_email_count: number;
    included_email_count: number;
    action_count: number;
    warning_count: number;
    warnings: string[];
    bullets: string[];
  };
  comparison: EmailDigestComparison;
  lanes: Record<EmailDigestLaneName, EmailDigestTriageItem[]>;
  low_value_groups: Array<{ category: string; count: number }>;
  suggested_plan: string[];
}

export interface EmailDigestRun {
  run_id: string;
  source: 'manual' | 'scheduled' | 'catch_up';
  status: 'queued' | 'running' | 'succeeded' | 'failed';
  phase: 'queued' | 'collecting_email' | 'classifying' | 'comparing_previous_digest' | 'generating_analysis' | 'saving_digest' | 'complete' | 'failed';
  progress_percent: 0 | 15 | 40 | 55 | 75 | 95 | 100;
  status_message: string;
  comparison_preview: EmailDigestComparison | null;
  started_at: string | null;
  completed_at: string | null;
  error: string;
}
```

Add `structured_digest?: EmailDigestArtifact` to `EmailDigestRecord` and add compact history fields as optional properties so legacy records remain assignable.

- [ ] **Step 4: Implement pure view helpers**

```typescript
import type { EmailDigestComparison, EmailDigestRecord, EmailDigestRun } from './api';

const CATEGORY_LABELS: Record<string, string> = {
  security_alert: 'Security',
  deadline: 'Deadlines',
  direct_human: 'Direct replies',
  job_specific: 'Recruiting',
  school_admin: 'School & admin',
  event_signup: 'Events',
  finance_travel: 'Finance & travel',
  important_fyi: 'Important FYIs',
  generic_job_alert: 'Job alerts',
  promotion: 'Promotions',
  newsletter: 'Newsletters',
  receipt_order: 'Receipts & orders',
  low_value_notification: 'Notifications',
};

export function getEmailDigestViewState({
  report,
  activeRun,
}: {
  report: Pick<EmailDigestRecord, 'markdown_report'> | null;
  activeRun: Pick<EmailDigestRun, 'status'> | null;
}): 'empty' | 'generating' | 'ready' {
  if (activeRun && (activeRun.status === 'queued' || activeRun.status === 'running')) return 'generating';
  return report ? 'ready' : 'empty';
}

export function buildGmailMessageUrl(messageId: string): string {
  return `https://mail.google.com/mail/#all/${encodeURIComponent(messageId)}`;
}

export function summarizeLaneCategories(
  items: Array<{ categories: string[] }>,
): Array<{ category: string; label: string; count: number }> {
  const counts = new Map<string, number>();
  for (const item of items) {
    for (const category of item.categories) counts.set(category, (counts.get(category) ?? 0) + 1);
  }
  return [...counts.entries()]
    .map(([category, count]) => ({ category, label: CATEGORY_LABELS[category] ?? category, count }))
    .sort((left, right) => right.count - left.count || left.label.localeCompare(right.label));
}

export function describeComparison(comparison: EmailDigestComparison): string {
  if (!comparison.enabled || !comparison.previous_digest_date) return 'No previous digest comparison available.';
  const date = new Date(`${comparison.previous_digest_date}T00:00:00`).toLocaleDateString(undefined, {
    month: 'short',
    day: 'numeric',
  });
  return `Compared with ${date}: ${comparison.new_priority_count} newly surfaced, ${comparison.ongoing_priority_count} ongoing.`;
}
```

- [ ] **Step 5: Run and commit Task 4**

Run: `cd frontend && npm test -- email-digest-view.test.ts && npm run build`

Expected: PASS.

```bash
git add frontend/src/lib/api.ts frontend/src/lib/email-digest-view.ts frontend/src/lib/email-digest-view.test.ts
git commit -m "feat: add email digest frontend contracts"
```

### Task 5: Action-First Responsive Workspace

**Files:**
- Create: `frontend/src/components/EmailDigest/DigestRunProgress.tsx`
- Create: `frontend/src/components/EmailDigest/TriageLane.tsx`
- Create: `frontend/src/components/EmailDigest/DigestWorkspace.tsx`
- Modify: `frontend/src/pages/EmailDigestPage.tsx:1-180`

**Interfaces:**
- Consumes: `EmailDigestArtifact`, `EmailDigestRun`, compact history records, and Task 4 helpers.
- Produces: accessible progress, inline read-only triage, landscape three-column layout, and legacy Markdown fallback.

- [ ] **Step 1: Implement accessible phase progress**

```tsx
import type { EmailDigestRun } from '../../lib/api';

export function DigestRunProgress({ run }: { run: EmailDigestRun }) {
  if (!['queued', 'running', 'failed'].includes(run.status)) return null;
  return (
    <section aria-live="polite" className="border-y py-3" style={{ borderColor: 'var(--color-border)' }}>
      <div className="flex items-center justify-between gap-4 text-sm">
        <span style={{ color: 'var(--color-text)' }}>{run.status_message}</span>
        <span style={{ color: 'var(--color-text-secondary)' }}>{run.progress_percent}%</span>
      </div>
      <div
        aria-label="Email digest generation progress"
        aria-valuemax={100}
        aria-valuemin={0}
        aria-valuenow={run.progress_percent}
        className="mt-2 h-1.5 overflow-hidden rounded"
        role="progressbar"
        style={{ background: 'var(--color-border)' }}
      >
        <div
          className="h-full transition-[width] duration-300"
          style={{ background: 'var(--color-accent)', width: `${run.progress_percent}%` }}
        />
      </div>
      {run.comparison_preview && (
        <p className="mt-2 text-xs" style={{ color: 'var(--color-text-secondary)' }}>
          Compared with {run.comparison_preview.previous_digest_date}: {run.comparison_preview.new_priority_count} newly surfaced, {run.comparison_preview.ongoing_priority_count} ongoing. Previous bodies used: no.
        </p>
      )}
      {run.status === 'failed' && <p className="mt-2 text-sm" style={{ color: 'var(--color-error)' }}>{run.error}</p>}
    </section>
  );
}
```

- [ ] **Step 2: Implement labeled lanes and inline detail**

```tsx
import { ExternalLink } from 'lucide-react';
import type { EmailDigestTriageItem } from '../../lib/api';
import { buildGmailMessageUrl, summarizeLaneCategories } from '../../lib/email-digest-view';

function TriageItemRow({ item }: { item: EmailDigestTriageItem }) {
  return (
    <details className="border-t py-2" style={{ borderColor: 'var(--color-border)' }}>
      <summary className="cursor-pointer list-none">
        <div className="flex items-start justify-between gap-3">
          <div className="min-w-0">
            <div className="truncate text-sm font-medium" style={{ color: 'var(--color-text)' }}>{item.subject}</div>
            <div className="truncate text-xs" style={{ color: 'var(--color-text-secondary)' }}>{item.sender}</div>
          </div>
          {item.deadline && <span className="shrink-0 text-xs" style={{ color: 'var(--color-warning)' }}>{item.deadline}</span>}
        </div>
      </summary>
      <div className="mt-2 space-y-2 pl-1 text-sm" style={{ color: 'var(--color-text-secondary)' }}>
        {item.why_it_matters && <p>{item.why_it_matters}</p>}
        {item.key_details.length > 0 && <ul className="list-disc space-y-1 pl-5">{item.key_details.map((detail) => <li key={detail}>{detail}</li>)}</ul>}
        {item.suggested_next_action && <p><strong style={{ color: 'var(--color-text)' }}>Next:</strong> {item.suggested_next_action}</p>}
        <a
          aria-label={`Open ${item.subject} in Gmail`}
          className="inline-flex items-center gap-1.5 text-sm font-medium"
          href={buildGmailMessageUrl(item.message_id)}
          rel="noreferrer"
          target="_blank"
          title="Open in Gmail"
        >
          <ExternalLink size={14} /> Open in Gmail
        </a>
      </div>
    </details>
  );
}

export function TriageLane({
  heading,
  items,
  grouped = false,
}: {
  heading: string;
  items: EmailDigestTriageItem[];
  grouped?: boolean;
}) {
  const categories = summarizeLaneCategories(items);
  return (
    <section aria-labelledby={`lane-${heading.toLowerCase().replaceAll(' ', '-')}`}>
      <div className="mb-2 flex items-center justify-between gap-3">
        <h2 id={`lane-${heading.toLowerCase().replaceAll(' ', '-')}`} className="text-xs font-semibold uppercase tracking-wide">
          {heading}
        </h2>
        <span className="text-xs" style={{ color: 'var(--color-text-secondary)' }}>{items.length} items</span>
      </div>
      <div className="mb-2 flex flex-wrap gap-1.5">
        {categories.map((category) => (
          <span key={category.category} className="rounded px-1.5 py-0.5 text-xs" style={{ background: 'var(--color-bg-secondary)', color: 'var(--color-text-secondary)' }}>
            {category.label} · {category.count}
          </span>
        ))}
      </div>
      {(grouped ? items.slice(0, 2) : items).map((item) => (
        <TriageItemRow key={item.stable_id} item={item} />
      ))}
      {grouped && items.length > 2 && (
        <details className="border-t py-2" style={{ borderColor: 'var(--color-border)' }}>
          <summary className="cursor-pointer text-xs font-medium" style={{ color: 'var(--color-accent)' }}>
            Show {items.length - 2} more
          </summary>
          <div className="mt-2">
            {items.slice(2).map((item) => (
              <TriageItemRow key={item.stable_id} item={item} />
            ))}
          </div>
        </details>
      )}
    </section>
  );
}
```

- [ ] **Step 3: Implement the landscape workspace**

```tsx
import type { EmailDigestArtifact, EmailDigestRecord } from '../../lib/api';
import { describeComparison } from '../../lib/email-digest-view';
import { TriageLane } from './TriageLane';

export function DigestWorkspace({
  artifact,
  history,
  onSelectHistory,
}: {
  artifact: EmailDigestArtifact;
  history: EmailDigestRecord[];
  onSelectHistory: (digestDate: string) => void;
}) {
  const metrics = [
    ['Scanned', artifact.summary.matched_email_count],
    ['Act now', artifact.summary.action_count],
    ['Newly surfaced', artifact.comparison.new_priority_count],
    ['Ongoing', artifact.comparison.ongoing_priority_count],
  ] as const;
  return (
    <div className="space-y-5">
      <section className="grid grid-cols-2 gap-2 md:grid-cols-4" aria-label="Digest summary metrics">
        {metrics.map(([label, value]) => (
          <div key={label} className="border-l-2 px-3 py-2" style={{ borderColor: 'var(--color-border)', background: 'var(--color-bg-secondary)' }}>
            <div className="text-xs uppercase tracking-wide" style={{ color: 'var(--color-text-secondary)' }}>{label}</div>
            <div className="mt-1 text-xl font-semibold" style={{ color: 'var(--color-text)' }}>{value}</div>
          </div>
        ))}
      </section>
      <div className="grid grid-cols-1 gap-5 xl:grid-cols-[minmax(420px,1.45fr)_minmax(300px,1fr)_220px]">
        <main className="min-w-0 space-y-6">
          <TriageLane heading="Act now" items={artifact.lanes.act_now} />
          <TriageLane heading="Time-sensitive" items={artifact.lanes.time_sensitive} />
        </main>
        <div className="min-w-0 space-y-6">
          <TriageLane heading="Read" items={artifact.lanes.read} grouped />
          <TriageLane heading="Low value" items={artifact.lanes.low_value} grouped />
        </div>
        <aside className="min-w-0 border-t pt-4 xl:border-l xl:border-t-0 xl:pl-4 xl:pt-0" style={{ borderColor: 'var(--color-border)' }}>
          <h2 className="text-xs font-semibold uppercase tracking-wide">Comparison</h2>
          <p className="mt-2 text-sm" style={{ color: 'var(--color-text-secondary)' }}>{describeComparison(artifact.comparison)}</p>
          <p className="mt-2 text-xs" style={{ color: 'var(--color-text-tertiary)' }}>Matched by Gmail conversation ID, with sender and subject as fallback. Previous bodies used: no.</p>
          <h2 className="mt-6 text-xs font-semibold uppercase tracking-wide">History</h2>
          <div className="mt-2 space-y-1">
            {history.map((record) => (
              <button key={record.digest_date} className="block w-full px-1 py-1 text-left text-sm" onClick={() => onSelectHistory(record.digest_date)}>
                {record.digest_date} · {record.email_count ?? 0} scanned
              </button>
            ))}
          </div>
        </aside>
      </div>
    </div>
  );
}
```

- [ ] **Step 4: Refactor the page around structured and legacy views**

Move `getEmailDigestViewState` out of `EmailDigestPage.tsx` and import it from `email-digest-view.ts`. Keep the existing load, polling, generation, history selection, schedule save, and toast behavior. Change the outer width from `max-w-5xl` to `max-w-[1500px]`. Render in this order:

```tsx
{activeRun && <DigestRunProgress run={activeRun} />}
{loading ? (
  <div className="py-16 text-sm">Loading email digest…</div>
) : !digest.report ? (
  <div className="py-16 text-sm">
    {viewState === 'generating' ? 'Collecting your first email digest…' : 'Generate a digest to see your email triage here.'}
  </div>
) : digest.report?.structured_digest ? (
  <DigestWorkspace
    artifact={digest.report.structured_digest}
    history={history}
    onSelectHistory={selectHistory}
  />
) : (
  <article className="prose prose-sm max-w-none dark:prose-invert">
    <ReactMarkdown remarkPlugins={[remarkGfm]}>{reportMarkdown}</ReactMarkdown>
  </article>
)}
```

Keep settings available from the compact header, but do not duplicate history beside `DigestWorkspace`. During generation, keep the previously loaded artifact visible below `DigestRunProgress`.

- [ ] **Step 5: Verify responsive behavior and frontend build**

Run: `cd frontend && npm test -- email-digest-view.test.ts && npm run build`

Expected: PASS with no TypeScript errors.

Manual verification at widths `1440`, `1024`, `768`, and `390` pixels:

- `1440`: three columns are visible, the action column is widest, and all four metrics fit one row.
- `1024`: content remains readable with no horizontal overflow; the right rail may stack below the first two columns.
- `768`: metrics use two columns and lanes stack in action-first order.
- `390`: one column, no clipped sender/subject text, and `Open in Gmail` remains reachable by keyboard/touch.
- Expanding an item does not replace the summary or resize unrelated columns.
- Clicking `Open in Gmail` opens a new tab and does not call any mutation endpoint.

- [ ] **Step 6: Commit Task 5**

```bash
git add frontend/src/components/EmailDigest/DigestRunProgress.tsx frontend/src/components/EmailDigest/TriageLane.tsx frontend/src/components/EmailDigest/DigestWorkspace.tsx frontend/src/pages/EmailDigestPage.tsx
git commit -m "feat: build action-first email digest workspace"
```

### Task 6: Documentation and Whole-Feature Verification

**Files:**
- Modify: `docs/user-guide/email-digest.md:80-105`
- Modify: `docs/user-guide/email-digest.md:149-184`
- Modify: only files from Tasks 1-5 if verification reveals a regression.

**Interfaces:**
- Consumes: all completed backend/frontend contracts.
- Produces: accurate user guidance and verified compatibility.

- [ ] **Step 1: Update the user guide with exact delivered behavior**

Replace the report-format explanation with:

```markdown
## Digest Workspace

New digests are saved as versioned structured JSON and rendered as Markdown for the CLI. The application uses the structured data directly.

The first screen is action-first:

- **Scanned** is the number of matching emails in the rolling window.
- **Act now** counts messages placed in the highest-priority lane by deterministic category rules.
- **Newly surfaced** counts current high-priority items absent from the previous digest.
- **Ongoing** counts high-priority items present in both digests.

Comparison uses the Gmail conversation ID when available and normalized sender plus subject as a fallback. It uses saved safe metadata, never previous email bodies.

Select an item to expand its explanation, deadline confidence, key details, and suggested next action. **Open in Gmail** opens the referenced message in a new tab. The digest page is read-only and never marks messages read, archives them, or sends replies.

Older history records without structured JSON continue to display their saved Markdown report.
```

Update privacy text to distinguish collector-provided URLs from frontend-constructed deep links. State that history stores opaque message/thread IDs for comparison and navigation but not email bodies, recipients, prompt input, or source Gmail URLs.

- [ ] **Step 2: Run the focused backend suite**

Run: `uv run pytest tests/test_email_digest_contract.py tests/test_email_digest_renderer.py tests/agents/test_email_digest.py tests/tools/test_email_digest_collect.py tests/tools/test_email_digest_history.py tests/test_email_digest_service.py tests/server/test_email_digest_routes.py tests/server/test_email_digest_scheduler.py tests/cli/test_email_digest_cmd.py -q`

Expected: PASS.

- [ ] **Step 3: Run static and frontend verification**

Run: `uv run ruff check src/openjarvis/email_digest_contract.py src/openjarvis/email_digest_renderer.py src/openjarvis/agents/email_digest.py src/openjarvis/tools/email_digest_history.py src/openjarvis/email_digest_service.py src/openjarvis/server/email_digest_routes.py tests/test_email_digest_contract.py tests/test_email_digest_renderer.py tests/agents/test_email_digest.py tests/tools/test_email_digest_history.py tests/test_email_digest_service.py tests/server/test_email_digest_routes.py`

Expected: PASS.

Run: `cd frontend && npm test -- email-digest-view.test.ts && npm run build`

Expected: PASS.

- [ ] **Step 4: Run a local end-to-end smoke test**

Run backend: `uv run jarvis serve --port 8000`

Run frontend in a second terminal: `cd frontend && npm run dev`

Expected: the app is available at `http://localhost:5173/email-digest`; generation progresses through real phases, a successful run reloads the structured artifact, legacy history still renders Markdown, and failed generation leaves the last digest visible.

- [ ] **Step 5: Inspect final scope and privacy boundaries**

Run: `git diff --check`

Expected: no whitespace errors.

Run: `git status --short`

Expected: only the declared feature files are changed beyond the user's pre-existing workspace changes.

Search the API-facing fixture output for forbidden fields and confirm none appear: `body`, `recipients`, `gmail_url`, `prompt_input`, or raw model output. Confirm that structured items retain only the opaque `message_id` needed by the frontend deep-link helper.

- [ ] **Step 6: Commit documentation and verification fixes**

```bash
git add docs/user-guide/email-digest.md
git commit -m "docs: explain structured email digest workspace"
```
