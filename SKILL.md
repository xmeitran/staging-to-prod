---
name: staging-to-prod
description: Turns a vibe-coded, demo-grade web app (treated as staging) into a production-ready one, phase by phase, by running the installed engineering skills in order (audit, quality bar, safety-net tests, security, data and config, reliability, observability, CI/CD, performance, cleanup, launch) and tracking progress in PRODUCTION_READINESS.md so the work resumes across sessions. Use when the user says "đưa app lên production", "biến app staging/demo thành production", "app này đã lên prod được chưa", "production-ready", "harden my vibe-coded app", "vibe code to production", "is this app ready to ship", or types /staging-to-prod. Not for a single targeted fix (use the specific skill) or for throwaway prototypes.
---

# Staging to Production

## Overview

An orchestrator. It owns the order, the tracker and the gates; the detail lives in the skills it calls. Invoke them instead of restating their checklists.

Vibe-coded apps usually work on the happy path and break at the edges: secrets in the client, authorization only in the UI, no tests, no error tracking, schema edited by hand, one shared environment. Order matters: you can't refactor safely without tests, and you can't ship safely without monitoring and a rollback.

## Ground rules

- Talk to the user in their language (Vietnamese if they write Vietnamese). Keep skill and file names as they are.
- Phase 1 is read-only. Understand before fixing.
- One phase at a time. Each phase ends with: tracker updated, a short report (fixed / left / risks), and a question whether to continue. Never chain phases silently.
- Work on a branch (`prod-hardening` unless the user picks another). One commit per logical fix. The user decides when to push.
- No behavior change without a test pinning it first (that is what Phase 3 is for).
- Ask before anything irreversible or outward-facing: deploying, migrating a real database, deleting data, DNS, paid services. Secret rotation is done by the user; you list what to rotate and where.
- Never weaken a check to get green: no new skips, `@ts-ignore`, `eslint-disable`, or lowered thresholds. If `CONSTRAINTS.md` exists, it wins.
- An open P0 means not ready. If the user wants to ship anyway, say what it exposes, and record it under Accepted risks with their words.
- A skill or plugin below is missing? Do that phase from this file and note it in the tracker. Don't stall.

## Severity

- **P0, blocks launch**: data loss or leak, auth bypass, exposed secret, money or payment bug, app down with no way to find out.
- **P1, fix before or right after launch**: no tests on a core flow, no error tracking, no backups, no CI gate, weak server-side validation.
- **P2, backlog**: performance polish, code smells, docs.

## Phase 0: Recon and resume

1. If `PRODUCTION_READINESS.md` exists at the repo root, read it and resume at the first unfinished phase. Tell the user where you are picking up.
2. Otherwise map the app: stack, package manager, how it runs locally, where it is deployed (Vercel, Netlify, VPS, Docker, Supabase, Firebase…), database and ORM, auth provider, payments, third-party and LLM APIs, env files, existing tests and CI.
3. Trace the 3–5 flows the business depends on (signup/login, the core action, payment…). Ask the user to confirm them, plus the launch date and expected users: that sets how deep each phase goes.
4. Create the tracker from the template at the end. Propose the branch.

## Phase 1: Baseline audit (read-only)

Score each area 0–3 (0 missing, 1 partial, 2 ok, 3 solid) with evidence (`file:line`, command output). Record findings with severity. On a large codebase, fan out the sweep to subagents. If `/security-review`, a production-check skill (`/production check`, viberaven, production-ready) or the Security Audit Loop plugin is installed, run it and merge its findings rather than redoing them.

Check these vibe-code hotspots in every audit:

- **Secrets**: keys in the repo or git history, in `NEXT_PUBLIC_` / `VITE_` / other client-bundled vars, committed `.env`, service-role or admin keys used client-side.
- **Authorization**: checks only in the UI; API routes, server actions or edge functions that skip session and ownership checks (IDOR).
- **Data rules**: Supabase RLS off or `using (true)`, open Firebase rules, public storage buckets.
- **Input**: no server-side validation, SQL built by string concatenation, `dangerouslySetInnerHTML` / `v-html` with user data.
- **Webhooks**: Stripe and others accepted without signature verification or idempotency.
- **Abuse and cost**: no rate limit on auth, email, SMS or AI endpoints; LLM key in the client; no spend cap; untrusted text flowing into LLM tool calls.
- **Leftovers**: swallowed errors (`catch {}`), mock data, hardcoded IDs or users, `TODO` in live paths, `console.log` of personal data.
- **Environments**: staging and prod share a database or keys, no migrations, no backups.
- **Dependencies**: critical CVEs (`npm audit`, `pip-audit`…), abandoned or duplicate packages.

Present the score table, the P0 list and a proposed fix order. Get the user's agreement before Phase 2.

## Phases 2–11

For each phase: invoke the skill, apply it to that area's findings, then meet "Done when".

| # | Phase | Invoke | Done when |
|---|---|---|---|
| 2 | Quality bar | `constraint-driven-development` | `CONSTRAINTS.md` holds numbers the user chose (or its Floor, noted as such) |
| 3 | Safety net | `test-driven-development`; `playwright-e2e` or `claude-code-qa` for end-to-end | every core flow from Phase 0 has a passing test; characterization tests that pin current behavior are fine |
| 4 | Security | `security-and-hardening`, then `/security-review` on the diff | no open P0 security finding; every exposed secret listed for the user to rotate |
| 5 | Data and config | `deprecation-and-migration`; `db-migration-guard` if installed | separate staging and prod environments and secrets; schema under migrations; backups exist and one restore was tested; env vars validated at startup |
| 6 | Reliability | `debugging-and-error-recovery` | no swallowed errors on core flows; timeouts and retries on external calls; user-facing error states; a health endpoint |
| 7 | Observability | `observability-and-instrumentation`; Sentry plugin if installed | errors reach a tracker tagged with the release; structured logs without personal data; one alert on errors or downtime that reaches a human |
| 8 | CI/CD | `ci-cd-and-automation`, `git-workflow-and-versioning` | every PR runs lint, typecheck, tests, build and dependency audit; staging deploys automatically, prod is gated |
| 9 | Performance | `performance-optimization` | only measured problems fixed; core pages within the `CONSTRAINTS.md` budget |
| 10 | Cleanup | `code-simplification`, `/code-review` | dead code, mocks and debug output gone from live paths; P0/P1 review findings closed |
| 11 | Launch | `shipping-and-launch` | its pre-launch checklist passes; rollback rehearsed on staging; short runbook written; the user says go |

Skip a phase only when Phase 1 scored it 3, and say so. UI polish and accessibility are covered by `shipping-and-launch`'s checklist; use `frontend-ui-engineering` only if the user wants more.

## Ready gate

Ready for production only when all of these hold:

- No open P0; every P1 fixed or recorded as an accepted risk by the user.
- CI green on the release commit.
- Core-flow tests pass against staging.
- Error tracking and one alert verified by firing a test error.
- One backup restore and one rollback done successfully.

Give the verdict as READY, READY WITH ACCEPTED RISKS, or NOT READY, with the final scores beside the Phase 1 baseline.

## Tracker template

Keep it to findings and decisions, not a log of every command.

```markdown
# Production readiness: <app>
Branch: <branch> · Started: <date> · Target launch: <date or ?>

## Context
Stack: … · Deploy: … · DB: … · Auth: … · Payments: …
Core flows: 1. … 2. … 3. …

## Scores (0–3)
| Area | Baseline | Now |
|---|---|---|
| Security | | |
| Data & config | | |
| Reliability | | |
| Tests | | |
| Observability | | |
| CI/CD | | |
| Performance | | |
| Code health | | |

## Phases
- [ ] 0 Recon
- [ ] 1 Audit
- [ ] 2 Quality bar
- [ ] 3 Safety net
- [ ] 4 Security
- [ ] 5 Data & config
- [ ] 6 Reliability
- [ ] 7 Observability
- [ ] 8 CI/CD
- [ ] 9 Performance
- [ ] 10 Cleanup
- [ ] 11 Launch

## Findings
| ID | Sev | Area | Where | Issue | Status |
|---|---|---|---|---|---|

## Accepted risks
| ID | Risk | Accepted by, date | Why |
|---|---|---|---|

## Decisions
- <date>: …
```
