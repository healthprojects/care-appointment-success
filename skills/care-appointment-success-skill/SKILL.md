---
name: care-appointment-success-skill
description: How to read, run and use the Care Appointment Success repository, a bilingual (Welsh/English) bid to the Contracts for Innovation Cymru challenge "Reducing Missed Appointments and Improving Access to Planned Care" (Cwm Taf Morgannwg UHB), with a fictional-data SvelteKit prototype and a Rust (Loco) service skeleton. Use when someone asks what the concept is, how to find the submission answers, evidence or research, how to run the prototype or the service, or what is and is not built. Not for editing the repository (see care-appointment-success-maintainer-skill).
---

# Using Care Appointment Success

Mostly a **content and bid repository**, with a small prototype and a service skeleton. It answers a Contracts for
Innovation Cymru (SBRI) challenge led by Cwm Taf Morgannwg University Health Board: about 64,000 missed outpatient
appointments a year, an 8.6 percent average did-not-attend (DNA) rate and about 9.6 million pounds of avoidable lost value.
The bid deadline was 20 October 2026, 12:00 noon BST; Phase 1 would run November 2026 to 31 March 2027, with a draft
request of 59,400 pounds including VAT. Whether it was awarded is not recorded in the repository; `tasks.md` is a
checklist, and many boxes are still unticked. Read `tasks.md` and `README.md` before stating status.

## The concept

A bilingual-by-design attendance-support service with five parts:

1. barrier-aware, two-way Welsh/English communications (SMS, NHS Wales App, automated voice, letter, easy-read);
2. a "Can you make it?" barrier check (transport, caring, work, cost, access needs) that signposts to support;
3. equity-safe risk stratification, used **only to offer more support**, never to overbook, deprioritise or reduce slots;
4. human navigator outreach through community and third-sector partners;
5. released-slot backfill from the waiting list.

Phase 1 sends no live patient messages and uses **fictional data only**.

## Find things

| Need | Look at |
|---|---|
| Overview, key dates, challenge table | `README.md` |
| Research, brainstorm, chosen approach, KPIs, risks | `plan.md`, `spec/brainstorms/index.md` |
| Evidence base | `spec/` topic folders (why patients miss appointments, strategies to reduce no-shows, reminder templates, academic research) |
| What the funder said | `spec/official-publications/` (brief, guidance notes, 16 evaluation criteria scored 0 to 5, FAQs, contract v8.6) |
| The form questions | `spec/submission/`, one folder per section |
| The English answers (sections A to K) | `locales/en-gb/submission/`; Welsh in `locales/cy-gb/` (needs first-language review) |
| Early combined draft | `submission.md` (superseded by `locales/`) |
| Task checklist | `tasks.md` |
| Machine-readable index | `llms.txt`, `llms.json` |

## Run the prototype

Node 24 or newer is recommended (the manifests say 22 or newer), pnpm.

```sh
cd care-appointment-success.github.io        # public static prototype for GitHub Pages
# or: cd care-appointment-success-ui         # same prototype plus optional staff sign-in (Keycloak OIDC)
pnpm install && pnpm dev
pnpm run check && pnpm run check:locales && pnpm run build
```

Routes are `/locales/[locale]/<page>/` with locales `cy-001` and `en-001`. Staff sign-in appears only when
`VITE_OIDC_AUTHORITY` is set (see `care-appointment-success-ui/.env.example`); the Pages build leaves it unset. The
prototype collects, stores and sends no personal data.

## Run the service skeleton

Rust API on Loco 0.16 with SeaORM and PostgreSQL. It has users and Keycloak token checks and **no appointment data yet**.

```sh
cd care-appointment-service
podman-compose up -d          # Postgres on 127.0.0.1:5433, Keycloak on 127.0.0.1:8280
cargo loco start              # http://127.0.0.1:5150  (use 127.0.0.1: another app may hold localhost:5150)
cargo test                    # `cargo test --lib` runs the token checks against a throwaway key
```

`GET /api/me` returns the caller's id, username and roles (valid bearer token needed, otherwise 401);
`GET /api/me/navigator` also needs the `navigator` role (otherwise 403). Settings are in `config/*.yaml` under
`settings.oidc`; `OIDC_ISSUER` overrides the issuer. Never use Docker Desktop; use Podman.

## Troubleshooting

- `pnpm run check` fails after upgrading TypeScript: stay on TypeScript 6.x; 7 breaks the SvelteKit tooling.
- `check:locales` fails: a key is missing in one locale; keys must be identical in `cy-001` and `en-001`.
- 401 from the service: no valid Keycloak token, wrong issuer or client; 403: missing role.
- Numbers (money, dates, milestones) are meant to agree across sections E1, E2, F1, H1, H2; if they do not, that is a bug
  to report, not a value to pick.

## Behave like this

Do not claim a Welsh string is reviewed, that the service handles real appointments, or that evidence tagged weak in
`spec/brainstorms/index.md` is established. For editing the repository use `care-appointment-success-maintainer-skill`.
