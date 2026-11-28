# FocusFlow Business Rules and Domain Context

This document is the confirmed business specification for FocusFlow. Use it as the source of truth when reviewing or implementing entities, repositories, services, controllers, APIs, database constraints, tests, and client behavior. Do not invent or change business rules without asking the user.

## Project purpose and modules

FocusFlow is a productivity application with an independent Todo List, focus sessions, labels, projects, streak tracking, and dashboard aggregation. No separate Dashboard entity is required.

- **Account** owns its Tasks, Projects, Labels, FocusSessions, and Streak records.
- **Task** is an independent Todo List item. It may optionally belong to a Project.
- **Project** groups and organizes Tasks; it does not control whether a FocusSession can run.
- **Label** is user-created, belongs to one Account, and is used to categorize FocusSessions in the MVP. Task labels are outside the current MVP.
- **FocusSession** tracks focus activity and may optionally reference a Task and/or Label.
- **Streak** tracks qualifying focus days.

## Task and FocusSession boundaries

- A Task can exist without any FocusSession, and a FocusSession can exist without a Task.
- A FocusSession may reference a Task to record what the user focused on.
- Completing a FocusSession must not change Task completion state or `Task.actualMinutes`.
- Completing a Task is a separate business operation.

## FocusSession rules

- A user can have at most one `RUNNING` FocusSession at a time. Enforce this on the server; do not rely on a client UI. Protect concurrent starts with a transaction and a concurrency-safe database design. Application-memory locks alone are insufficient across multiple instances. Introduce distributed coordination only when scale and concurrency requirements justify it.
- The backend controls user identity, status, `startedAt`, `endedAt`, and actual duration. Do not trust clients to set these fields.
- Starting a session creates a `RUNNING` FocusSession and sets `startedAt` on the server.
- Ending a session changes `RUNNING` to `COMPLETED`, sets `endedAt`, and calculates `actualDurationMinutes` from `startedAt` to `endedAt`.
- `plannedDurationMinutes` and `actualDurationMinutes` are distinct. A session may be completed even if it ends before its planned duration.
- A FocusSession may optionally reference a Task and/or Label.

## Streak rules

- A calendar day qualifies when the user's total **completed** focus time for that day reaches at least 5 minutes.
- Accumulate multiple completed FocusSessions on the same day. For example, 2 + 3 minutes qualifies; 2 + 1 minutes does not.
- A qualifying date contributes exactly one streak day, regardless of how many sessions it contains or how far the total exceeds 5 minutes.
- Finishing a session must not blindly increment the streak count.
- Keep at most one Streak record per user and date, enforced with `UNIQUE(user_id, streak_date)`.
- `sessionCount` is retained as a daily statistic; it does not determine qualification.
- `totalFocusMinutes` records the day's completed focus minutes. `goalMet` indicates whether the total has reached at least 5 minutes.
- `tasksCompleted` is not part of the Streak entity or business model.
- Calculate `currentStreak` from consecutive qualifying dates. Do not store it in each Streak record.

## Streak entity fields

| Field | Decision | Meaning |
|---|---|---|
| `id` | Keep | Primary key |
| `user` | Keep | Account that owns the daily record |
| `streakDate` | Keep | Calendar date represented |
| `sessionCount` | Keep | Number of focus sessions completed that day |
| `totalFocusMinutes` | Keep | Total completed focus minutes for that day |
| `goalMet` | Keep | Whether the daily total reached at least 5 minutes |
| `tasksCompleted` | Remove | Tasks are independent from Streak and FocusSession |
| `currentStreak` | Do not add | Calculate from consecutive qualifying dates |

## Authentication and ownership

- Scope every user-owned resource to the authenticated Account.
- Derive backend identity from the authenticated security context, not a client-supplied email or user ID.
- Include the current Account in ownership-sensitive queries. A user must not access another user's resource by changing an ID.

## `finishSession()` business flow

1. Authenticate and identify the Account.
2. Load the FocusSession by session ID and owner.
3. Verify that its status is `RUNNING`.
4. Set `endedAt` to server current time.
5. Calculate actual duration from `startedAt` to `endedAt`.
6. Set status to `COMPLETED`.
7. Persist the completed FocusSession.
8. Calculate today's total completed focus minutes.
9. If today's total reaches at least 5 minutes, mark today's Streak record `goalMet`.
10. Do not update Task completion or `Task.actualMinutes`.
11. Return the FocusSession response.

## Dashboard and clients

- Dashboard aggregates and displays statistics; it does not need a separate entity.
- Web and future mobile clients use the same backend and business logic. Mobile is another client, not a separate source of business rules.
- Keep the MVP simple and avoid premature optimization.

## Learning workflow

FocusFlow is also a backend learning project. Help the developer understand and explain business logic, Java/Spring implementation, JPA behavior, transactions, security/ownership, and database constraints.

**THINK → PLAN → CODE → RUN → DEBUG → AI REVIEW → FIX → EXPLAIN → INTERVIEW**
