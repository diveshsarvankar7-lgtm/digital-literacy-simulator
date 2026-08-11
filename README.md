# Digital Literacy Simulator (DLS)

A web-based virtual smartphone that lets senior citizens and first-time smartphone users safely practice real digital tasks — WhatsApp, UPI payments, browsing, cyber safety — before they try them on their own phone.

**Read this first if you are an AI agent (v0 or Lovable) starting work on this repo.** Then read, in order:

1. `AGENTS.md` — what you own, what you must not touch, universal prompt rules.
2. `PROJECT_STATE.md` — what's actually built as of the most recent merge. Always current — read it fresh every session, don't rely on memory of a previous pull.
3. `SESSION_CONTRACT.md` — the Learner/Session/task_event data shape. Every account builds against this. Nobody redefines it.
4. `DESIGN_SYSTEM.md` — colors, type, spacing, component list. Don't invent outside it.
5. `DECISIONS.md` — the record of every product/architecture decision and why. If something in your prompt seems to contradict a decision here, stop and flag it rather than guessing.

## Stack

Next.js + TypeScript + Tailwind CSS + Framer Motion. Backend: Supabase (Postgres). Deployed on Vercel.

## Who's building what

| Branch | Owner | Scope |
|---|---|---|
| `session-dev` | v0 | Learner Profile picker, session state, Supabase schema |
| `platform-dev` | Lovable — Account 1 | Landing, dashboard, learning modules, assessment, admin |
| `phone-shell-dev` | Lovable — Account 2 | Phone shell, lock/home screen, app grid, Settings |
| `communication-dev` | Lovable — Account 3 | WhatsApp, Messages, Contacts, Dialer |
| `utility-dev` | Lovable — Account 4 | Browser, Maps, Camera, Gallery |
| `payments-dev` | Lovable — Account 5 | UPI |
| `integration` | Lovable — Account 6 | Merge, test, deploy |

Full detail: `PROJECT_STATE.md` has the current phase and merge status. `AGENTS.md` has the rules. This README is orientation only — don't treat it as the source of truth for status.

## Operating model (read before building anything session-related)

Devices are shared/kiosk-style — one device is reused by many different learners across a visit. There is no learner login. A facilitator selects or creates a Learner Profile before each session; every subsequent action is attributed to that learner until "End Session." See `SESSION_CONTRACT.md`.

No certificates anywhere in this project. See `DECISIONS.md` D-003.
