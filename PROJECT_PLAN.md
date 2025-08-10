# Project Plan

Updated for a single-location gym management MVP supporting memberships, classes (attendance only), and personal training with QR-based check-in and offline payment recording.

## Objectives
- Manage members and memberships (6- and 12-month plans).
- Enable QR check-in with access control (deny expired/unpaid) and logs.
- Record payments (GCASH, MAYA, CASH, BANK DEPOSIT) without a gateway.
- Track PT packages and class attendance (no member bookings yet).
- Provide actionable reports (active members, expirations, payments, attendance).

## Scope & Deliverables (MVP)
- Members: profiles, emergency contacts, per-member QR code, home location.
- Memberships: 6/12-month plans, start/end dates, status automation, renewals.
- Check-In: QR scan validates status; logs with timestamp and staff/device.
- Payments: record-only payments with method enum; simple printable receipt (date/time, member, method, amount) and CSV export.
- Personal Training: trainer assignment, session packages (e.g., 5/10), redemption tracking.
- Classes: catalog + schedules; staff-marked attendance (no bookings/waitlists).
- Reporting: active vs. expired, upcoming expirations, payments by method, attendance.
- Admin: roles Owner and FrontDesk; FrontDesk may record payments, apply discounts, and delete payments (no owner approval in MVP); Owner can restore deletions; refunds deferred.

Out of Scope (for MVP): online bookings, freezes/holds/proration, payment gateway, SMS, mobile app.

## Milestones (acceptance criteria) — Locked
1) Foundation
- `.env` set, app key generated; `composer dev` runs all services.

2) Members & Memberships
- CRUD for members; assign 6/12-month plans with start/end.
- Automatic active/expired status; renewal flow creates new term.

3) QR Check-In
- Per-member QR generation; scan endpoint validates membership and location.
- Logs persisted; expired members denied; dashboard shows today’s check-ins.

4) Payment Recording
- Payment entity with method: GCASH/MAYA/CASH/BANK_DEPOSIT.
- Record against member with amount, optional discount (amount/% + reason required when discount > 0), and reference.
- Simple printable receipt showing date/time, member, method, and amount.
- List + CSV export; allow payment deletion (soft delete with audit). Retain soft-deleted payments for 6 months. Only Owner may restore.

5) PT & Class Attendance
- Define trainers; create PT packages; redeem sessions and view balance.
- Class catalog/schedule; staff mark attendance per session (no booking UI).

6) Reporting & Release
- Reports for members, expirations, payments by method, attendance.
- `composer test`, `npm run build` pass; minimal docs and deploy checklist.

## Risks & Mitigations
- Manual payments: reconciliation risk → require reference numbers and cashier fields; add CSV export.
- Discounts: ensure reason is captured; enforce ceiling of ≤100%; log actor/time.
- Deletions: data loss risk → soft delete with 6-month retention and audit; Owner-only restore.
- Hardware/scanning: device variability → support desktop webcams and tablets; fall back to manual member search.

## Metrics & Quality Bar
- Test coverage ≥60% for `app/`; zero critical ESLint/TS errors.
- Data integrity checks on membership state transitions and check-ins.

## Dev Commands
- Dev: `composer dev`, SSR: `composer dev:ssr`.
- Frontend: `npm run dev`, build: `npm run build`.
- Tests: `composer test` or `php artisan test`.
- Quality: `npm run lint`, `npm run format`, `npm run types`.

## Assumptions
- No non-discountable categories in MVP; all items may be discounted (reason required and audited).
- Currency: PHP; simple printable receipt (no sequential numbering).
- Refunds/adjustments deferred to post-MVP.

## Authorization (MVP)
- Owner: full access, including restoring soft-deleted payments.
- FrontDesk: manage members, memberships, check-ins, class attendance; record payments, apply discounts up to 100%, and soft-delete payments. Cannot restore deletions.

## Data Model (initial)
- users: id, name, email, password, role [owner|frontdesk], active, last_login_at, timestamps.
- members: id, first_name, last_name, phone, email, emergency_contact_name/phone, qr_token (unique), notes, timestamps, soft deletes (optional).
- memberships: id, member_id, term_months [6|12], start_date, end_date, notes, timestamps.
- check_ins: id, member_id, scanned_by_user_id, device_type [desktop|tablet], allowed (bool), deny_reason (nullable), created_at.
- payments: id, member_id, cashier_user_id, amount (decimal 10,2), method [GCASH|MAYA|CASH|BANK_DEPOSIT], reference (nullable), discount_amount (decimal, nullable), discount_percent (decimal, nullable), discount_reason (text, nullable), deleted_at, timestamps.
- trainers: id, name, phone, email (nullable), notes, active, timestamps.
- pt_packages: id, member_id, trainer_id (nullable), sessions_total, sessions_used, purchased_at, expires_at (nullable), timestamps.
- pt_redemptions: id, pt_package_id, redeemed_at, redeemed_by_user_id, notes, timestamps.
- class_types: id, name, description (nullable), default_capacity, timestamps.
- class_sessions: id, class_type_id, trainer_id (nullable), starts_at, capacity, notes, timestamps.
- class_attendance: id, class_session_id, member_id, marked_by_user_id, status [present|late|excused], timestamps.
- audit_logs: id, entity_type, entity_id, action, actor_user_id, metadata (JSON), created_at.

Indexes & constraints
- Foreign keys on all *_id fields; unique index on members.qr_token; indexes on payments(member_id, created_at), check_ins(member_id, created_at).
- Use SoftDeletes on payments to support 6-month retention and Owner-only restore.
