---
name: focusflow-business-review
description: Review FocusFlow code or feature plans against the confirmed business rules; use when the user asks for a business-rule review or design review.
---

# FocusFlow Business Review

Review the requested FocusFlow code or feature plan against the project's confirmed specification. This is a read-only review workflow: do not edit code or other project files.

## Source of truth

Read `docs/business-rules/FocusFlow_Business_Rules.md` before evaluating the request. Treat it as authoritative. Do not add, reinterpret, or change business rules. If the request or specification is ambiguous, identify the ambiguity instead of deciding a new rule.

## Review the actual project

Inspect the current project structure and the code relevant to the feature. Follow the behavior through the appropriate layers, such as entities, repositories, services, DTOs, controllers, and security/ownership checks. Do not assume the code matches documentation or a prior review. Keep inspection focused on files that can affect the requested behavior.

For a proposed plan, assess the plan against the specification and relevant current architecture. For an implementation review, trace the actual execution path and persisted effects. Distinguish verified behavior from assumptions or items that cannot be confirmed from inspected files.

## Report

Give a concise review with:

- Relevant files and the current behavior or design.
- Rules the code or plan follows.
- Conflicts with the specification, each backed by concrete file and line references when available.
- Important gaps or uncertainties.
- Focused next steps that preserve the confirmed rules.

Explain why each material conflict matters. Do not report speculative defects as confirmed findings. Do not write replacement code or make changes. Suggest implementation only at the design/step level unless the user separately asks for implementation.

Pay particular attention to the confirmed boundaries when they are relevant: Task remains independent; finishing a FocusSession does not update Task completion or `Task.actualMinutes`; streak qualification uses at least 5 completed focus minutes per calendar day; multiple sessions are accumulated; each date contributes at most one streak day; and `currentStreak` is derived from consecutive qualifying dates rather than stored per Streak record.
