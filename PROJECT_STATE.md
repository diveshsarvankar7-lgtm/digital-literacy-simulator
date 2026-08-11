# Project State

**Last updated:** 2026-08-09, by human (Divesh), before Sprint 0.
**Update this file at the end of every merge — whoever merges to `main` updates this before ending their session, not the next account when they arrive confused.**

## Current phase

**Sprint 0 → Phase 0.5, just starting.** Building from scratch — no prior codebase to migrate.

## What's done

Nothing merged to `main` yet. This is the first commit.

## What's in progress

- v0 (`session-dev`): Phase 0.5 — Learner Profile picker, session state, Supabase schema (`learners`, `task_events` per `SESSION_CONTRACT.md`).

## What's blocked, and on what

- Lovable Account 1 (`platform-dev`) — blocked until `session-dev` merges to `main`.
- Lovable Account 2 (`phone-shell-dev`) — blocked until `session-dev` merges to `main`.
- Lovable Accounts 3, 4, 5 (`communication-dev`, `utility-dev`, `payments-dev`) — blocked until `phone-shell-dev` merges to `main`.
- Lovable Account 6 (`integration`) — nothing to integrate yet.

## Next merge gate

**Checkpoint 0.5** — `session-dev` complete and merged. Verify before merging: create a learner, then check it persists in an incognito window with dev tools open (confirm the request hits `*.supabase.co`, not just local state) — same test used to validate the v0 prototype.

## Known open items

- Free-tier ToS check for running 6 Lovable + 1 v0 accounts across a small set of emails — not yet verified. Do this before relying on all 7 accounts for the full roadmap.
- No `visits` aggregation view yet for the admin dashboard to compare venue A vs venue B — `venue`/`visit_date` columns exist (D-007) but no report screen reads them yet. Not blocking Phase 0.5; needed before Account 1 builds the admin dashboard (Sprint 4).

## How to update this file

At the end of your session, before you stop: move anything you finished from "in progress" to "done," update "blocked" if your merge just unblocked another account, and set the next gate. One paragraph, not a novel — the next account needs the current state, not the history (that's what `DECISIONS.md` and commit history are for).
