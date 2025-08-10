# Roadmap & Backlog

This roadmap formalizes the MVP from `PROJECT_PLAN.md` into actionable checklists. Use it to create issues, track progress, and align on scope.

## How To Use
- Create one issue per task below, copy the checklist line as the title, and apply the suggested labels.
- Keep acceptance criteria tight and link PRs to issues.
- Update status via labels (`status:*`) rather than editing titles.

## Label Taxonomy
- `priority:P0` — critical blocker for release; must ship.
- `priority:P1` — important for MVP; aim to ship.
- `priority:P2` — nice-to-have; OK to defer.
- `type:feature` — new functionality; `type:bug`, `type:chore`, `type:docs`, `type:test`.
- `area:backend` — Laravel/PHP; `area:frontend` — React/TS; `area:data` — migrations/seeders; `area:devops` — scripts/config.
- `milestone:M1`..`M6` — tie to milestones below.
- `status:ready` | `status:in-progress` | `status:blocked` | `status:review` | `status:done`.

Tip: If using GitHub, create these labels once. Otherwise, include them in issue titles or descriptions.

---

## M1 — Foundation
Acceptance criteria: `.env` configured, app key generated, `composer dev` runs all services without errors.

- [ ] Bootstrap dev env: `.env` from example + `php artisan key:generate`
  - Labels: priority:P0, type:chore, area:devops, milestone:M1
- [ ] Verify `composer dev` runs Laravel, queue, log viewer, and Vite
  - Labels: priority:P0, type:test, area:devops, milestone:M1
- [ ] Minimal README section for dev commands and troubleshooting
  - Labels: priority:P1, type:docs, area:devops, milestone:M1

## M2 — Members & Memberships
Acceptance criteria: CRUD for members; assign 6/12-month plans; automatic active/expired status; renewal creates new term.

- [ ] Migrations: `members`, `memberships` with FKs, indexes, unique `qr_token`
  - Labels: priority:P0, type:feature, area:data, milestone:M2
- [ ] Models/relations: `Member`, `Membership`; helper for start/end; scope for active/expired
  - Labels: priority:P0, type:feature, area:backend, milestone:M2
- [ ] Status automation: compute active vs. expired; guard transitions
  - Labels: priority:P0, type:feature, area:backend, milestone:M2
- [ ] Policies/gates: Owner vs. FrontDesk permissions
  - Labels: priority:P1, type:feature, area:backend, milestone:M2
- [ ] Factories/seeders: sample members + memberships
  - Labels: priority:P1, type:test, area:data, milestone:M2
- [ ] HTTP: requests, controllers, routes for CRUD + renew
  - Labels: priority:P0, type:feature, area:backend, milestone:M2
- [ ] UI: Member list/detail/create/edit; assign/renew membership; show status
  - Labels: priority:P0, type:feature, area:frontend, milestone:M2
- [ ] Tests: CRUD, renewal, status transitions (Feature + Unit as needed)
  - Labels: priority:P0, type:test, area:backend, milestone:M2

## M3 — QR Check-In
Acceptance criteria: per-member QR codes; scan endpoint validates membership and location; logs persisted; expired denied; dashboard shows today’s check-ins.

- [ ] QR token generation & code rendering on member profile
  - Labels: priority:P1, type:feature, area:backend, milestone:M3
- [ ] Scan endpoint: validate membership, location, and allow/deny with reason
  - Labels: priority:P0, type:feature, area:backend, milestone:M3
- [ ] Check-in logs: model + migration; list + filters (today, member)
  - Labels: priority:P0, type:feature, area:data, milestone:M3
- [ ] UI: scanning view (webcam/tablet) with fallback manual search
  - Labels: priority:P1, type:feature, area:frontend, milestone:M3
- [ ] Dashboard widget: today’s check-ins
  - Labels: priority:P2, type:feature, area:frontend, milestone:M3
- [ ] Tests: allow/deny scenarios; audit fields (scanned_by, device)
  - Labels: priority:P0, type:test, area:backend, milestone:M3

## M4 — Payment Recording
Acceptance criteria: record payments with method enum; printable receipt; list + CSV export; deletion is soft-delete with audit; Owner-only restore.

- [ ] Migration/models: `payments` with method enum, amounts, discount fields, soft deletes
  - Labels: priority:P0, type:feature, area:data, milestone:M4
- [ ] Policies: FrontDesk may record/delete; Owner can restore
  - Labels: priority:P0, type:feature, area:backend, milestone:M4
- [ ] HTTP/UI: create payment, optional discount (requires reason), delete, restore (Owner)
  - Labels: priority:P0, type:feature, area:frontend, milestone:M4
- [ ] Receipt: simple printable view (date/time, member, method, amount)
  - Labels: priority:P1, type:feature, area:frontend, milestone:M4
- [ ] CSV export for payments list
  - Labels: priority:P1, type:feature, area:backend, milestone:M4
- [ ] Tests: discount validation, soft-delete retention, audit logging
  - Labels: priority:P0, type:test, area:backend, milestone:M4

## M5 — PT & Class Attendance
Acceptance criteria: define trainers; create PT packages; redeem sessions; class catalog/schedule; staff-marked attendance.

- [ ] Migrations/models: `trainers`, `pt_packages`, `pt_redemptions`
  - Labels: priority:P1, type:feature, area:data, milestone:M5
- [ ] UI: manage trainers, purchase PT packages, redeem sessions, view balance
  - Labels: priority:P1, type:feature, area:frontend, milestone:M5
- [ ] Migrations/models: `class_types`, `class_sessions`, `class_attendance`
  - Labels: priority:P1, type:feature, area:data, milestone:M5
- [ ] UI: session list and attendance marking (no booking)
  - Labels: priority:P1, type:feature, area:frontend, milestone:M5
- [ ] Tests: redemption flow; attendance statuses
  - Labels: priority:P1, type:test, area:backend, milestone:M5

## M6 — Reporting & Release
Acceptance criteria: reports for members, expirations, payments by method, attendance; tests/builds pass; minimal docs and deploy checklist.

- [ ] Reports: active vs. expired; upcoming expirations
  - Labels: priority:P1, type:feature, area:backend, milestone:M6
- [ ] Reports: payments by method with date range; CSV export
  - Labels: priority:P1, type:feature, area:backend, milestone:M6
- [ ] Reports: attendance summaries (check-ins, classes, PT redemptions)
  - Labels: priority:P2, type:feature, area:backend, milestone:M6
- [ ] Build green: `composer test`, `npm run build` and zero critical ESLint/TS errors
  - Labels: priority:P0, type:test, area:devops, milestone:M6
- [ ] Docs: release notes, deploy checklist, minimal user guide
  - Labels: priority:P1, type:docs, area:devops, milestone:M6

---

## Backlog Hygiene
- Break down tasks that are multi-day into sub-issues and link them.
- Keep issues small and vertically slice where possible (DB → API → UI → tests).
- Use `status:*` labels to reflect current state instead of editing titles.
- Note blockers explicitly and tag dependencies between issues.

