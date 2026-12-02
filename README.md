# DineReserve

**An online restaurant booking and table management system.**
Course project · Macau University of Science and Technology, School of Computer Science and Engineering · Group 6.

[![CI](https://github.com/ycy-ui/DineReserve/actions/workflows/ci.yml/badge.svg)](https://github.com/ycy-ui/DineReserve/actions/workflows/ci.yml)
![PHP](https://img.shields.io/badge/PHP-8.1%2B-777bb3)
![Tests](https://img.shields.io/badge/tests-PHPUnit%2010-3c9)
![Licence](https://img.shields.io/badge/licence-MIT-green)

**Project site:** https://ycy-ui.github.io/DineReserve/
**Live demo (no install, runs in the browser):** https://ycy-ui.github.io/DineReserve/demo.html
**October Task 1 site (archived verbatim):** [`docs/archive/project-site-2026-10-06.html`](docs/archive/project-site-2026-10-06.html)

> **About the demo hosting.** The demo is a static page (`demo.html` + `assets/demo/`) that lives in
> *this* repository; it is also served online from the public mirror at the URL above. GitHub Pages cannot
> be enabled on the course team repository while it is private on the free plan, so the online instance is
> hosted from the public mirror instead. Offline, just open `demo.html` from a clone — it has no external
> dependencies and runs from `file://`.

---

## What DineReserve is

Small and medium-sized restaurants still take reservations by telephone and record them in a paper
book. During service the host is also the person answering the phone, so bookings are lost; tables are
allocated from memory and occasionally double-booked; diners who never arrive leave a table empty for
the whole evening; a late cancellation cannot be refilled; and managers have no data to plan staffing.
Commercial booking platforms solve some of this, but charge commission per cover and keep the customer
relationship.

DineReserve is a **self-hosted** alternative for a single restaurant: diners see real-time
availability, book in under a minute, join a waitlist when a service is full and receive automatic
reminders; staff see the floor plan, check parties in, mark no-shows and read occupancy reports.

## Problem → solution at a glance

| Problem (Task 1 §1.2) | DineReserve response | Requirement |
|---|---|---|
| Phone overload during service | Online self-service booking | REQ-1.1, REQ-1.2 |
| Manual table allocation errors | Availability engine with conflict detection + table lock | REQ-1.1, REQ-1.2 |
| No-shows, table empty all evening | Automatic reminders, 15-minute grace period, no-show risk score | REQ-1.4, REQ-1.8 |
| Late cancellations cannot be refilled | Waitlist with a 5-minute automatic offer | REQ-1.5 |
| No operational data | Occupancy / utilisation / no-show dashboard | REQ-1.7 |
| Platform commission and lock-in | Open-source, self-hosted on TastyIgniter | URS §3.1 |

### Success metrics (proposed targets, Task 1 Table 1)

| Metric | Current practice | Target |
|---|---|---|
| No-show rate | 10–20% | **< 5%** after reminders and waitlist |
| Online booking share | none / ad hoc | **≥ 70%** of all bookings |
| Time to complete a booking | 3–5 min by phone | **< 60 s** online |
| Covers recovered from cancelled slots | 0 | **+10%** on peak slots |
| Staff time on booking calls | several hours a day | **less than half** |
| Booking page response | not measurable | **< 2 s** |

## macOS app (double-click)

`scripts/build-macos-app.sh` packages the whole product into a self-contained
`DineReserve.app`: the static front-end, the PHP engine **and** the PHP CLI binary.

```bash
scripts/build-macos-app.sh        # -> dist/DineReserve.app + dist/DineReserve-macOS.zip
open dist/DineReserve.app         # double-click equivalent
```

- The app starts its own server on `127.0.0.1:8317` (or the next free port), seeds the
  database under `~/Library/Application Support/DineReserve/` on first run, opens
  `login.html` in the default browser and keeps the server alive while the app runs
  (restarts it if it ever stops answering).
- Sign in as `manager@dinereserve.local` / `DemoPass123!` (or `admin@…`, `host@…`).
- Quit the app to stop the server. The bundle is ad-hoc signed, so on first launch
  Gatekeeper may ask for **right-click → Open**.
- The app is deliberately not committed (`dist/`); build it locally, or share
  `dist/DineReserve-macOS.zip` (~13 MB).

## Run it locally as a server (deployment)

`scripts/serve.sh` runs the whole app — static pages **and** the API — from this checkout.
It listens on `0.0.0.0:8080`, so phones and tablets on the same Wi-Fi can use the host
console during a service rehearsal.

```bash
scripts/serve.sh start      # start (seeds the SQLite demo database on first run)
scripts/serve.sh status     # PID + /api/v1/health
scripts/serve.sh logs       # tail the server log
scripts/serve.sh stop       # stop
scripts/serve.sh install    # launchd agent: start at login, restart if it crashes
scripts/serve.sh uninstall  # remove the agent
```

- URLs: `http://127.0.0.1:8080/` (project site), `/login.html` (entry), `/host.html`
  (merchant console), `/demo.html` (diner), `/api/v1/health` (API).
- The PHP binary is looked up as `PHP_BIN`, then `~/.local/dinereserve/php`, then `php`
  (PHP 8.1+ with `pdo_sqlite`).
- The launchd agent (`com.dinereserve.server`) runs the same command with `KeepAlive`
  and logs to `~/Library/Logs/DineReserve.log`.
- Admin token: `dev-admin-token` locally; set `ADMIN_TOKEN` in the deployment
  environment for anything shared.
- This is a single-machine deployment for demos/pilot rehearsal. For a real restaurant,
  run the same code behind Apache/Nginx + PHP-FPM (TastyIgniter host) with MySQL.

## Quick start (local)

```bash
# 1. dependencies (PHPUnit only; the engine itself has no runtime dependency)
composer install

# 2. create the SQLite database and seed the demo restaurant (60 tables, 3 service periods)
php bin/seed.php

# 3. run the HTTP API
php -S 127.0.0.1:8080 -t public

# 4. check it works
curl -s http://127.0.0.1:8080/api/v1/health
curl -s "http://127.0.0.1:8080/api/v1/availability?restaurant_id=1&date=2026-11-10&time=19:00&party_size=6"
```

The diner demo is plain HTML/JS — just open `demo.html` in a browser, no server needed
(it also runs on GitHub Pages). The HTTP API is optional for the demo.

## What is implemented today (weeks 1–6)

| Week | Deliverable | Where | Status |
|---|---|---|---|
| W1 | Repository scaffold, PHP 8.1 engine layout, TastyIgniter extension stub | `src/`, `extensions/` | ✅ |
| W2 | CI (3 jobs), PR template, requirement-linked issues | `.github/` | ✅ |
| W3 | Dual-dialect schema, 10 tables, demo seed, ER diagram | `database/`, `docs/diagrams/er.svg` | ✅ |
| W4 | **REQ-1.1** availability search + 30 s cache + unit tests | `src/AvailabilityService.php` | ✅ |
| W5 | **REQ-1.2** booking creation: lock, idempotency, reference, cut-off, concurrency test | `src/BookingService.php` | ✅ |
| W6 | Diner flow demo, HTTP API, context + flow diagrams, API/traceability docs | `demo.html`, `public/`, `docs/` | ✅ |
| W7 | **REQ-1.3** change / cancel: signed manage link, atomic table move, audit trail, 25 new tests | `src/BookingService.php`, `tests/BookingChangeTest.php` | ✅ |
| W8 | **REQ-1.4** confirmation, 24 h / 2 h reminders, 1/5/15 min retries, `notification_log` pipeline | `src/NotificationService.php`, `bin/notify.php` | ✅ |
| W9 | **REQ-1.5** waitlist: strict arrival order, party-size match, 5-minute offers, conversion to a booking | `src/WaitlistService.php`, `bin/waitlist.php` | ✅ |
| W10 | **REQ-1.6** floor plan and table statuses: check-in, walk-in, no-show, release, 5 s polling | `src/FloorPlanService.php` | ✅ |
| W11 | **REQ-1.7 + 1.8** occupancy / utilisation / no-show / channel reports with CSV-XLSX-PDF export, explainable no-show risk score | `src/ReportService.php`, `src/RiskScorer.php`, `bin/report.php` | ✅ |
| W12 | **REQ-1.9** users / roles / policy settings + the 27 non-functional requirements (latency budgets, security baseline, backup & restore, capacity) | `src/AdminService.php`, `bin/admin.php`, `bin/bench.php`, `bin/security-check.php`, `docs/08-nfr-validation.md` | ✅ |
| W13 | **Pilot** one dinner service rehearsed end-to-end (bookings, waitlist offers, seating, walk-in, no-show, notifications, report, backup) + **code freeze** and v1.0-rc checklist | `src/PilotService.php`, `bin/pilot.php`, `tests/PilotTest.php`, `docs/09-pilot-runbook.md`, `docs/10-code-freeze.md` | ✅ |

**Quick booking (`booking.html`)** — a Meituan-style, mobile-first 3-step flow for the diner side:
pick a date (今天 / 明天 / 后天 or a calendar), pick a 30-minute time chip, set the party with a stepper,
choose an area, then tap a table row and **立即预订**. A bottom sheet takes name + e-mail and the success
card shows the 8-character reference, cut-off time and reminder promise. Two one-tap presets (今晚 19:00 /
明天中午 12:00) skip the form for the common cases. It reuses the same demo engine as `demo.html`, so all
rules (15-minute grid, 90-day window, turnover buffer, half-open conflicts) still apply.

**Merchant login.** `POST /api/v1/admin/login` (demo accounts `manager@dinereserve.local` /
`host@dinereserve.local` / `admin@dinereserve.local`, password `DemoPass123!`) returns an 8-hour
bearer session; the merchant API accepts `Authorization: Bearer …` and derives capabilities from the
user's strongest role. `GET /api/v1/admin/me` returns the caller, `POST /api/v1/admin/logout` signs out.
The deployment token (`X-Admin-Token`) still works for scripts and CI.

**Entry page** (`login.html`): choose the role before anything else — **diner** (no login, opens
`demo.html`) or **merchant** (enter the admin token, opens `host.html` with the token pre-filled and
validated through `GET /api/v1/admin/users`). The host console is a zero-build front-desk page:
live floor plan with 5 s polling, seat / no-show / release, phone booking, waitlist entry and the daily
occupancy / risk reports. Local demo token: `dev-admin-token`.

**Offline demo mode.** GitHub Pages has no PHP runtime, so `host.html` probes `/api/v1/health` and, when no
API answers, switches to a browser-only data layer (`assets/host/host-demo.js`) that reuses the diner demo
engine and keeps its state in `localStorage`. The console behaves the same (floor plan, seat, no-show,
release, phone booking, waitlist, occupancy and risk reports) and shows an "离线演示模式" banner with a
**重试连接 API** button. Force it with `host.html?mode=demo`; force the real API with `?mode=live`.

| W14 | **v1.0.0 release** — pilot findings triaged, docs finalised (release notes + user guide), clean-checkout verification, tag and release | `docs/11-release-notes-v1.0.md`, `docs/12-user-guide.md`, CHANGELOG 1.0.0 | ✅ |

**Status: v1.0.0 released** (2026-12-28). The live restaurant pilot is the next step; its findings will ship as a 1.0.x patch. See `CHANGELOG.md` and
`docs/05-traceability.md`.

> **Delivery note:** the W1–W14 deliverables above were produced in **one iteration on 2026-11-02**, not
> week by week; every commit carries that real date. [`docs/07-delivery-log.md`](docs/07-delivery-log.md)
> states this plainly and maps each planned week to the artefact that satisfies it.

## API

| Method | Endpoint | Purpose | Requirement |
|---|---|---|---|
| GET | `/api/v1/health` | liveness + database driver + server time | — |
| GET | `/api/v1/restaurant` | restaurant profile, service periods, table count | REQ-1.1 |
| GET | `/api/v1/availability` | `?restaurant_id=1&date=YYYY-MM-DD&time=HH:MM&party_size=N[&area=main]` | REQ-1.1 |
| POST | `/api/v1/bookings` | create a booking (JSON body) | REQ-1.2 |
| GET | `/api/v1/bookings/{reference}?email=…` | read a booking (reference + e-mail, URS SEC-1.6) | REQ-1.3 groundwork |
| POST | `/api/v1/bookings/{reference}/change` | change date / time / party size / table before the cut-off | REQ-1.3 |
| POST | `/api/v1/bookings/{reference}/cancel` | cancel before the cut-off (idempotent) | REQ-1.3 |
| POST | `/api/v1/bookings/{reference}/manage-token` | exchange reference + e-mail for a signed manage link | REQ-1.3 |
| GET | `/api/v1/bookings/{reference}/manage?token=…` | read a booking via its signed link and see the allowed actions | REQ-1.3 |
| POST | `/api/v1/notifications/dispatch` | deliver every due notification (dev/cron entry point) | REQ-1.4 |
| POST | `/api/v1/waitlist` | join the waitlist for a date / service period | REQ-1.5 |
| GET | `/api/v1/waitlist/{id}` | queue position and live offer | REQ-1.5 |
| POST | `/api/v1/waitlist/{id}/accept` | accept the 5-minute offer and create the booking | REQ-1.5 |
| POST | `/api/v1/waitlist/{id}/decline` | decline the offer (passes the slot on) | REQ-1.5 |
| POST | `/api/v1/waitlist/expire` | expire stale offers (cron utility) | REQ-1.5 |
| GET | `/api/v1/floorplan` | live floor plan (tables, statuses, current/upcoming bookings) | REQ-1.6 |
| POST | `/api/v1/floorplan/seat` | check a booking in (SEATED, table OCCUPIED) | REQ-1.6 |
| POST | `/api/v1/floorplan/walk-in` | seat a walk-in guest | REQ-1.6 |
| POST | `/api/v1/floorplan/no-show` | mark a no-show (table goes to CLEANING) | REQ-1.6 |
| POST | `/api/v1/floorplan/release` | free a table and complete the seated booking | REQ-1.6 |
| GET | `/api/v1/reports/occupancy` | daily occupancy, utilisation, no-show and channel report | REQ-1.7 |
| GET | `/api/v1/reports/risk` | no-show risk distribution and flagged bookings | REQ-1.8 |
| POST | `/api/v1/reports/export` | download the report as CSV, XLSX or PDF | REQ-1.7 |
| GET | `/api/v1/admin/users` | list users with their roles (admin token) | REQ-1.9 |
| POST | `/api/v1/admin/users` | create a user and assign a role | REQ-1.9 |
| PATCH | `/api/v1/admin/users/{id}` | change a role or deactivate an account | REQ-1.9 |
| POST | `/api/v1/admin/login` | verify credentials, return the user with roles | REQ-1.9 |
| GET/PATCH | `/api/v1/admin/settings` | read or change the policy settings | REQ-1.9 |
| GET | `/api/v1/notifications/due` | list the notifications that are due now | REQ-1.4 |

Full request/response examples and the error-code table: [`docs/03-api.md`](docs/03-api.md).
The JSON error envelope is always `{"error": {"code", "message", "details"}}`.

## How it is built

```
public/index.php        thin HTTP layer: parse → service → JSON
src/                    framework-agnostic engine (PHP 8.1+, PDO only)
  AvailabilityService   REQ-1.1  period mapping, capacity/overlap rules, 30 s cache
  BookingService        REQ-1.2  validation, lock, idempotency, reference, cut-off
  Slot                  time arithmetic (half-open intervals, turnover buffer)
  Database              connection factory, dual-dialect migration, demo seed
  Clock                 injectable clock (tests freeze time)
database/               schema.sql (SQLite, tests) + schema-mysql.sql (MySQL 8.0, deployment)
demo.html + assets/     dependency-free static diner demo (GitHub Pages)
docs/                   architecture contract, domain study, API, traceability, SVG diagrams
tests/                  PHPUnit suite (infrastructure, availability, booking, concurrency)
extensions/             TastyIgniter adapter stub (platform integration in W7)
```

Design rules:

- The engine never echoes, never calls `exit`, and expresses every rejection as a `DomainException`
  carrying a stable code and an HTTP status — the API layer stays thin.
- Same SQL for every dialect at the query level; only the DDL differs, and CI applies **both** schemas.
- No runtime Composer dependency, so the URS §3.1 licence constraint (MIT/Apache/BSD/GPL-compatible
  only) is satisfied trivially.

## Tests

```bash
vendor/bin/phpunit --do-not-cache-result        # whole suite
vendor/bin/phpunit --filter Availability        # REQ-1.1 rules
vendor/bin/phpunit --filter Booking             # REQ-1.2 rules
```

CI runs three jobs on every push and pull request:

1. **PHP 8.2 · PHPUnit · SQLite** — `php -l` on every file, full suite, then a live HTTP smoke test
   (health → availability → create booking → read it back).
2. **MySQL 8.0** — applies the MySQL schema and seeds through the application code.
3. **Static demo** — `node --check` on every demo script, HTML/SVG parse, and a guard that the demo
   loads no external resource.

## Project tracking

Progress is kept in [`docs/progress.json`](docs/progress.json) (one row per week, source of truth) and
pushed automatically into the team's Feishu **多维表格** by
[`scripts/sync_feishu.php`](scripts/sync_feishu.php) on every merge to `main`
(workflow: [`.github/workflows/feishu-sync.yml`](.github/workflows/feishu-sync.yml)).
Setup, secrets and troubleshooting: [`docs/08-feishu-sync.md`](docs/08-feishu-sync.md).

## Team and ownership

| Member | Role | Owns |
|---|---|---|
| 杨澄翼 (1240022943) | Team leader | Booking engine, availability model, table matching (REQ-1.1, REQ-1.2, REQ-1.3) |
| 王恩泽 | Team member | Waitlist escalation, scheduled notifications, occupancy statistics (REQ-1.4, REQ-1.5, REQ-1.7) |
| 谢丰毅 | Team member | Customer booking portal, merchant dashboard, test plan and documentation (REQ-1.6, UI, NFR tests) |

## References

- Task 1 Project Proposal — DineReserve, 2026-10-06.
- Task 2 User Requirements Specification — DineReserve, Group 6, 2026-10-20 (REQ-1.1 … REQ-1.9, 27 NFRs).
- TastyIgniter, open-source restaurant management software — https://github.com/tastyigniter/TastyIgniter
- G. J. Myers, *The Art of Software Testing*, John Wiley & Sons, 2004.
- Predictive Analytics for Appointment Bookings, arXiv:2204.08475, 2022.

## Licence

MIT — see [LICENSE](LICENSE).
