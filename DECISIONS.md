# Digital Literacy Simulator — Decision Log

This log tracks every finalized product/technical decision across the project's lifetime. Append new entries chronologically. Never edit or delete a Superseded decision — mark it Superseded and add a new entry with a reference back.

---

```
Decision ID: D-001

Topic:
Operating Model / Device Usage

Decision:
Shared, kiosk-style device model. One device is reused across many different learners in a day. A facilitator selects an existing Learner Profile or creates a new one before each session begins.

Reason:
Team members hand devices to learners to perform tasks; the organization needs per-person performance statistics, not per-device continuity.

Alternatives Considered:
1. One device assigned to one learner for the whole program.
2. Mixed model, decided per center.

Status:
Approved

Affected Documents:
Document 1, Document 3, Document 4, Document 6, Document 9, Master Lovable Plan

Date:
2026-08-08
```

---

```
Decision ID: D-002

Topic:
Authentication Model

Decision:
No individual learner login or password. The facilitator (Persona B) operates the device and selects/creates a lightweight Learner Profile (name, age band, optional notes — no password) before each session. The Administrator (Persona C) retains a separate authenticated login for the reporting dashboard.

Reason:
Learners are not expected to manage credentials on a shared, facilitator-operated device.

Alternatives Considered:
1. Individual learner login with credentials.
2. Fully anonymous sessions with no per-learner attribution.

Status:
Approved

Affected Documents:
Document 1, Document 3, Document 9

Date:
2026-08-08
```

---

```
Decision ID: D-003

Topic:
Certificates

Decision:
Remove certificate generation entirely from the project. Not deferred to a future version.

Reason:
Explicit scope decision — not required for the facilitator-recorded performance/statistics model.

Alternatives Considered:
1. Defer to V2 (keep documented, exclude from MVP build).
2. Keep in MVP as originally scoped.

Status:
Approved

Affected Documents:
Document 1, Document 3, Document 4, Document 6, Document 9, Master Lovable Plan

Date:
2026-08-08
```

---

```
Decision ID: D-004

Topic:
Backend / Database Timing

Decision:
Stand up a minimal Supabase backend from the start of the build, in parallel with UI work, rather than deferring it. Initial schema limited to two tables: `learners` (Learner Profile records) and `task_events` (per-task performance/completion records, each attributed to a learner).

Reason:
The shared-device, many-learners-per-day model cannot be supported by local/browser-only storage — data would be scoped to one browser on one device and could be overwritten between sessions. Admin reporting (FR7) requires centrally aggregated data from day one.

Alternatives Considered:
1. Local storage stub for the MVP demo, real backend added after the UI build phase.

Status:
Approved

Affected Documents:
Document 1, Document 6, Document 9, Master Lovable Plan

Date:
2026-08-08
```

---

```
Decision ID: D-005

Topic:
Branch / Account Sequencing

Decision:
Introduce a blocking Phase 0.5, owned by Account 1, that must be complete and merged before Account 2 begins any work: the shared component library (Document 4 §3) plus a defined Session/Learner Profile data contract (TypeScript types, `learners` and `task_events` Supabase schema).

Reason:
Mitigates the risk that two Lovable AI agents working on separate branches independently build incompatible versions of the same shared components — Lovable syncs and merges branches manually, with no cross-branch awareness between agents, so collisions surface at merge time rather than build time.

Alternatives Considered:
1. Keep all three accounts fully parallel starting Sprint 1 (original plan).
2. Consolidate to a single Lovable account working sequentially (rejected — loses parallel velocity that was the reason for three accounts).

Status:
Approved

Affected Documents:
Document 6, Document 9, Master Lovable Plan

Date:
2026-08-08
```

---

```
Decision ID: D-006

Topic:
Tool & Account Split (Lovable + v0)

Decision:
v0 tested and confirmed capable of a working Supabase-backed session flow (real PostgREST network calls verified via browser DevTools). Final build split: 1 v0 project owns the Session/Learner Profile layer and its Supabase schema (Phase 0.5, blocking gate). 6 Lovable projects split as: Account 1 — Platform (landing, dashboard, learning modules, assessment, admin); Account 2 — Phone Shell + lock/home screen + app grid + Settings app (a second blocking gate, for Accounts 3-5); Account 3 — Communication cluster (WhatsApp, Messages, Contacts, Dialer); Account 4 — Utility cluster (Browser, Maps, Camera, Gallery); Account 5 — Payments cluster (UPI); Account 6 — Integration, QA, deployment.

Reason:
Account/tool count should follow task independence, not be split evenly. The session/backend layer has one data contract and doesn't benefit from more accounts. The phone-simulator app screens are genuinely independent once they share Account 2's phone shell, so that is where extra Lovable accounts (3-5) actually buy parallel speed.

Alternatives Considered:
1. Lovable-only, 2-3 accounts (original plan).
2. v0 for everything.
3. Split accounts evenly across both platforms regardless of task shape.

Status:
Approved

Affected Documents:
Document 1, Document 4, Document 6, Document 9, Master Lovable Plan

Date:
2026-08-09
```

---

```
Decision ID: D-007

Topic:
Multi-Venue Schema Fields

Decision:
Add `venue` (text) and `visit_date` (date) columns directly to the `learners` table. No separate `visits` table.

Reason:
The two 6-person teams run separate old-age-home visits, both writing to the same Supabase `learners`/`task_events` tables (D-004). Without a venue/date field, admin reporting (FR7) cannot break down results per visit — cheap to add now, expensive to retrofit once real learner data exists.

Alternatives Considered:
1. Leave schema as-is, infer venue from created_at timestamp ranges (rejected — fragile, breaks if visits overlap in time or dates are unclear later).
2. Separate `visits` table with a foreign key (rejected — more structure than a two-venue pilot needs right now).

Status:
Approved

Affected Documents:
Document 1, Document 4

Date:
2026-08-09
```
