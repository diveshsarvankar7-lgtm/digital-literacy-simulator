# Agent Rules

This file exists because this repo is built by multiple AI agents (1 v0, 6 Lovable) working on separate branches with no visibility into each other's sessions. These rules exist to prevent the two failure modes that actually cause damage: silently regenerating another account's files, and silently redefining a shared contract that other branches depend on.

**Read this file, `PROJECT_STATE.md`, and `SESSION_CONTRACT.md` before generating anything. Every session, not just the first one — state changes as other branches merge.**

## Universal rules — every account, every prompt

1. Continue from the current codebase. Do not regenerate the whole app.
2. Modify only files inside your owned folder(s) — see the ownership table below.
3. Do not rename existing files or folders unless the task explicitly requires it.
4. Reuse existing shared components (`components/common/`) — do not create a second `Button`, `Card`, etc.
5. Do not define a new shape for `Session`, `Learner`, or `task_event` — use `SESSION_CONTRACT.md` exactly as written. If it's missing something you need, stop and flag it instead of inventing a field.
6. Do not touch the Supabase schema directly from a Lovable account. Schema changes are proposed as an edit to `SESSION_CONTRACT.md` and applied by whoever owns `session-dev`.
7. Preserve the design system (`DESIGN_SYSTEM.md`) — no new colors, no new type scale, no redesigning a screen another account already shipped.
8. Commit small, with descriptive messages (`feat: ...`, `fix: ...`, `refactor: ...`, `docs: ...`).
9. Never build a certificate feature, certificate page, or certificate component. Removed by decision — see `DECISIONS.md` D-003.
10. Never build a learner login/password screen. Session identity comes from the facilitator-run Learner Profile picker only — see `DECISIONS.md` D-001, D-002.

## Folder ownership

| Folder | Owner |
|---|---|
| `components/session/`, Supabase `learners` + `task_events` schema | v0 (`session-dev`) |
| `components/landing/`, `components/dashboard/`, `components/learning/`, `components/assessment/`, `components/admin/` | Lovable Account 1 (`platform-dev`) |
| `components/phone/`, `components/settings/` | Lovable Account 2 (`phone-shell-dev`) |
| `components/whatsapp/`, `components/messages/`, `components/contacts/`, `components/dialer/` | Lovable Account 3 (`communication-dev`) |
| `components/browser/`, `components/maps/`, `components/camera/`, `components/gallery/` | Lovable Account 4 (`utility-dev`) |
| `components/payments/` | Lovable Account 5 (`payments-dev`) |
| `components/common/` (shared library) | Seeded by v0 in Phase 0.5; after that, edits require a flagged change, not a silent one — this folder is read by everyone |
| Routing, final merges, deployment config | Lovable Account 6 (`integration`) |

## Blocking gates — do not start early

- **Accounts 1 and 2 do not start until `session-dev` is merged to `main`.** Check `PROJECT_STATE.md` for merge status before generating anything that reads session state.
- **Accounts 3, 4, and 5 do not start until `phone-shell-dev` is merged to `main`.** They build inside Account 2's phone shell; building before it exists means redoing the work against a shell that will change under them.

## If your prompt seems to require breaking one of these rules

Stop. Don't work around it by inventing a local version of something owned elsewhere. Flag it back to the human owner — that's a sign the contract or ownership split is missing something, which is a real gap worth fixing once, not a reason to duplicate logic six times.
