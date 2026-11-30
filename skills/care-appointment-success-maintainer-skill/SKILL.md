---
name: care-appointment-success-maintainer-skill
description: Expert maintainer workflow for the Care Appointment Success repository (a Contracts for Innovation Cymru bid in spec/ and locales/, two SvelteKit 3 prototypes, a Rust Loco service skeleton). Use when editing the bid answers, the spec, translations, the prototype or the service, checking word limits and number consistency, or running the build, test and coverage commands. For reading or running the project see care-appointment-success-skill.
---

# Maintaining Care Appointment Success

Read `AGENTS.md` (keep it under 40,000 bytes) and `CLAUDE.md` (`@AGENTS.md`; read `spec/index.md` before changing anything in
`spec/` or `locales/en-gb/submission/`; do not commit or push unless asked). Subfolders have their own `AGENTS.md` and the
closest wins. **`spec/` is the source of truth**: where a file disagrees, fix the file, or change the spec on purpose and
bring the others into line in the same commit. Do not improvise structure, style or citation practice.

## Layout and single sources of truth

| Path | Source of truth for |
|---|---|
| `spec/` | requirements, word limits, research, form questions (`spec/index.md`) |
| `spec/official-publications/` | anything the funder said. **Never edit** |
| `spec/submission/` | the question text per section, not the answer |
| `locales/en-gb/submission/` | the English text we submit, sections A to K (folder names carry the word limit, e.g. `-750-words`) |
| `locales/cy-gb/` | Welsh versions; need first-language review |
| `submission.md` | early draft, superseded by `locales/` (see its banner) |
| `plan.md`, `tasks.md` | research and approach; checklist |
| `care-appointment-success.github.io/` | public static SvelteKit prototype (GitHub Pages) |
| `care-appointment-success-ui/` | same prototype plus optional Keycloak/OIDC staff sign-in |
| `care-appointment-service/` | Rust Loco skeleton: `src/controllers/` (`auth`, `me`), `src/auth/oidc.rs`, `migration/`, `config/`, `tests/` |
| `bin/`, `Makefile` | `make ci-minimum-supported-rust-version`, `make test-benchmarks`, `make test-coverage` |

## Rules

- **Bilingual by design**: every patient-facing string exists in Welsh (`cy`) and English (`en`); never ship one without
  the other; never claim a Welsh string is reviewed.
- **Fictional data only**; the prototypes collect, store and send no personal data.
- **Numbers must match** across sections E1, E2, F1, H1, H2 and `submission.md`; re-check the arithmetic after any
  change. Respect word limits (text over the limit is not read). Define acronyms on first use in every section.
- **No overclaiming**: evidence tagged weak in `spec/brainstorms/index.md` stays a hypothesis. Phase 1 sends no live
  patient messages.
- **Safety rule**: a risk score can only trigger more support; it never reduces slots or contact, drives overbooking
  or penalises. Never edit generated `build/` or `target/`.
- Prefer links to duplicating text. Stage named files; do not commit or push unless asked.

## Commands

```sh
# either web folder (Node 24+, pnpm 11; SvelteKit 3, Svelte 5, Vite 8, TypeScript 6 only)
pnpm install && pnpm run check && pnpm run check:locales && pnpm run build   # zero errors in both folders before committing
# service
cd care-appointment-service && podman-compose up -d && cargo check && cargo test
cargo fmt --all -- --check && cargo clippy
make test-coverage        # cargo-llvm-cov; HTML and cobertura reports in target/coverage/ (cargo install cargo-llvm-cov --locked)
```

Web conventions (`care-appointment-success-ui/AGENTS.md`): no user-facing strings in `.svelte` files (all in
`locales/<code>/messages.json`, identical keys across `cy-001` and `en-001`); internal links via `localePath()` and assets
via `asset()` so the `BASE_PATH` works; Lily headless components with themes from `static/themes/`; static output only
(`adapter-static`, `prerender = true`, `trailingSlash = 'always'`); new pages are added to `PAGES` in `src/lib/search.ts`
and `LINK_PAGES` in `+layout.svelte`; staff sign-in only when `VITE_OIDC_AUTHORITY` is set.

## CI, release and governance

There is **no `.github/workflows/` in this checkout**, although the service README mentions `.github/workflows/ci.yaml`;
treat CI as absent and say which commands you ran locally. There are no releases or tags: the deliverable is the
submission text and the prototypes. Licensing follows the Health Projects offer (several SPDX options; see `LICENSE.md`,
`spec/licenses/`). There is no `MAINTAINERS.md` or `SECURITY.md` here; the lead applicant is the sole copyright holder per
`tasks.md`.

## Pitfalls

- `tasks.md` is stale against the calendar (the bid deadline of 20 October 2026 has passed, boxes remain unticked); ask the
  maintainer before ticking or rewriting status.
- Open items worth knowing: the Schedule B/C background-IP clause question, WPAS write-back questions for DHCW, hazard log
  start (DCB0129) in Phase 1 milestone M1.
- Port 5150 may be taken by another local app; use `127.0.0.1:5150`. Use Podman, never Docker Desktop.
- Before saying "done", state which of check, check:locales, build, cargo test you ran, and what you could not verify.
