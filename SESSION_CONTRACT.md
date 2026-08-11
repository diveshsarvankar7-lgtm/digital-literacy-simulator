# Session Contract

Owned by: v0 (`session-dev`). Everyone else reads this, nobody else edits it directly — if you need a change, flag it, don't fork it.

## Supabase schema

### `learners`

| Column | Type | Notes |
|---|---|---|
| `id` | uuid, primary key | |
| `name` | text | |
| `age_band` | text | one of: `under_18`, `18_64`, `65_plus`, `prefer_not_to_say` |
| `venue` | text | which visit/location this learner was seen at — added D-007 |
| `visit_date` | date | added D-007 |
| `created_at` | timestamptz, default now() | |

### `task_events`

| Column | Type | Notes |
|---|---|---|
| `id` | uuid, primary key | |
| `learner_id` | uuid, foreign key → `learners.id` | never null — every task event must be attributed |
| `module` | text | e.g. `basic-navigation`, `communication`, `payments`, `cyber-safety`, `health` |
| `task` | text | e.g. `unlock-phone`, `increase-text-size` |
| `result` | text | `completed`, `skipped`, `failed` |
| `created_at` | timestamptz, default now() | |

## TypeScript types

```ts
type AgeBand = "under_18" | "18_64" | "65_plus" | "prefer_not_to_say";

interface Learner {
  id: string;
  name: string;
  age_band: AgeBand;
  venue: string;
  visit_date: string; // ISO date
  created_at: string;
}

type TaskResult = "completed" | "skipped" | "failed";

interface TaskEvent {
  id: string;
  learner_id: string;
  module: string;
  task: string;
  result: TaskResult;
  created_at: string;
}

interface Session {
  learner: Learner | null; // null = no active session, show the picker
  startedAt: string | null;
}
```

## SessionContext (React)

Exposed to every module via context — nobody re-implements this:

```ts
interface SessionContextValue {
  session: Session;
  selectLearner: (learner: Learner) => void;
  endSession: () => void;
  recordTaskEvent: (event: Omit<TaskEvent, "id" | "created_at">) => Promise<void>;
}
```

Every screen that needs to know "who is the active learner" reads `useSession().session.learner` — never a locally re-derived version of this. Every screen that completes a task calls `recordTaskEvent`, which writes to Supabase — never a direct insert from inside a feature component.

## Changelog

- 2026-08-09 — Initial contract (D-002, D-004).
- 2026-08-09 — Added `venue`, `visit_date` to `learners` (D-007).
