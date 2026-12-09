# Office Attendance System

QR-code attendance and payroll for a single office: staff check in on their phones at the entrance, and admins get shifts, leave and a monthly payroll sheet without spreadsheets.

**Live:** [attendance-app-six-fawn.vercel.app](https://attendance-app-six-fawn.vercel.app) (staff-only login)

## The problem

Paper registers and shared sign-in devices are easy to fake: anyone can sign in for a colleague, from anywhere. This app makes a check-in prove the person is at the office, by combining a short-lived signed QR code, an admin-approved phone, a geofence and the phone's own fingerprint sensor. Those check-ins then become present, late, half-day and absent records and a payroll sheet automatically.

## Features

- Check in/out by scanning a rotating QR code (or a printed fixed code) from the employee's phone (installable PWA) or a shared kiosk
- Anti-buddy-punching: single-use signed QR tokens (~45s), approved devices, office geofence and an optional WebAuthn fingerprint check
- Shifts (including overnight shifts), holidays, weekly offs, and leave with balances and approvals
- Daily status engine for present / late / half-day / absent, backfilled by a nightly cron
- Monthly payroll sheet with configurable deduction rules, CSV export and month closing
- Append-only audit log, enforced at the database level by a least-privilege user
- Pure, tested domain engine (status rules, biometric policy, password hashing)

## Stack

- Next.js 16 (App Router, React 19) + HeroUI + Tailwind v4
- MongoDB via the typed singleton in `src/lib/mongo.ts` (no ORM)
- better-auth (email + password; employees self-register at `/register` with an active employee email, or an admin creates/resets a login)
- Deployable to Vercel; `vercel.json` schedules the daily cron

The domain engine (`src/attend/`) is pure TypeScript with no framework imports so it can run under plain Node type-stripping for tests. All business logic runs in **Asia/Dhaka** time (no DST); every date key is a `YYYY-MM-DD` string.

## Setup

```bash
cp .env.example .env.local   # fill in real values; see the file for what each key does
npm install
node scripts/init-db.mjs     # indexes + seed shifts/employees/leave types/deduction rules
node scripts/seed-demo.mjs   # demo users only (optional, dev only)
DEMO_PASSWORD=<secret> node scripts/seed-passwords.mjs   # login users (better-auth scrypt)
```

Connection strings:

- `MONGODB_URI` in `.env.local` should be the **app user** (least privilege, see below).
- `MONGODB_ADMIN_URI` (only for `scripts/setup-app-user.mjs`) should be an owner-level Atlas user.

```bash
MONGODB_ADMIN_URI=... node scripts/setup-app-user.mjs
```

This creates a custom role: full find/insert/update/remove on every app collection, but **find + insert only** on `audit_log` (append-only enforced at the DB level, not just in code). If your Atlas tier does not allow driver-created custom roles, the script prints the manual Atlas UI equivalent.

## Scripts

| Script | Purpose |
| --- | --- |
| `scripts/init-db.mjs` | Create indexes (incl. unique `daily_status {employee_id, date}`, TTL `used_tokens`) + seed deduction rules / leave types |
| `scripts/seed-demo.mjs` | Dev-only demo employees |
| `scripts/seed-passwords.mjs` | Login credentials for the seeded emails (requires `DEMO_PASSWORD`) |
| `scripts/setup-app-user.mjs` | Least-privilege app DB user + append-only audit lock |
| `scripts/test-status.ts` | Pure-engine boundary tests (`node scripts/test-status.ts`; no npm wiring) |
| `scripts/test-webauthn.ts` | Biometric-factor rules (`node scripts/test-webauthn.ts`) |
| `scripts/test-password.ts` | Credential hashing used by better-auth (`node scripts/test-password.ts`) |

## How attendance works

- **Statuses** (`src/attend/status.ts`): manual > holiday > weekly off > approved leave > future day (undecided, never absent) > absent > present/late/half-day. Shifts may cross midnight; the working date of a scan is anchored by an overnight cutoff (`workingDateForScan` in `src/lib/time.ts`).
- **Materialization** (`src/attend/service.ts`): a `daily_status` row is upserted per employee/day (with scans, leave metadata, `late_min`). Cron materializes the previous day; admin actions re-materialize days they change. Manual rows are never overwritten by automated runs, and days that have not happened yet are never written.
- **Check-in** (`src/app/api/check-in/route.ts`): single-use HMAC-signed QR tokens (~45s) minted by the kiosk; geofence + rate limits enforced; replay is deduped via `used_tokens`.
- **Factors** (`src/attend/biometric.ts`): session → QR → approved device → geofence → phone fingerprint. The last one is a WebAuthn platform credential (the phone's own sensor) verified server-side with `@simplewebauthn/server`; the credential is bound to the approved device, and the assertion must answer a challenge issued for that employee, that device and that QR token.
- **Leave** (`src/attend/leave.ts`): balances per leave type; requests validated for overlap + same-year range; admin approve/cancel/reject updates balances atomically; earned accrual is idempotent and recomputed year-to-date.
- **Payroll** (`src/attend/payroll.ts`): monthly sheet (`/admin/sheet`, CSV export) with deduction days from configurable rules; `/admin/close` freezes a month — closed months can't be edited.
- **Trends** (`/admin/trends`): late/absent/half-day counts per employee over a rolling three-month window, aggregated from materialized `daily_status` rows.
- **Cron**: `POST/GET /api/cron/daily-status` (Vercel cron at 00:00 Dhaka, `0 18 * * *` UTC) requires `CRON_SECRET` and backfills up to 31 missing days per employee.

## Check-in modes

| Mode | Env | What it means |
| --- | --- | --- |
| Rotating QR | `QR_MODE=dynamic` (default) | The kiosk mints a fresh 45s code every 30s. Proves presence at the entrance, but needs a device left switched on at the door. |
| Fixed code | `QR_MODE=static` | One signed site code, printed from `/admin/qr` and posted at the door. Needs no always-on device — but it proves nothing about presence, so the device, geofence and fingerprint factors carry that weight. Bump `STATIC_QR_VERSION` to kill every printed copy. |

The fingerprint factor is switched on with `BIOMETRIC_POLICY=off|optional|required` (see `.env.example`). Individual employees can be exempted on the employee form. Enrolment happens on the employee's own phone, on `/scan`, once an admin has approved that device.

## Notes

- Lint: `npm run lint`; typecheck: `npx tsc --noEmit`.
- Demo login options are hidden when `NODE_ENV=production`.
- Treat any Mongo credentials that appear in git history (old `.env.example`) as compromised and rotate them.
