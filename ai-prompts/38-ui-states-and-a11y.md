# 38 — UI states and accessibility · StockPulse

**Stage:** Build
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `23-feature-F4.md` (screens exist); `35-background-work.md` recommended
**Attach / @-reference:** `docs/product/PRD.md` (Non-functional baseline), `docs/product/PILOT_SPEC.md` §2, `01-AGENT-RULES.md`, `02-STANDARDS.md §S4 §S12`, `_state/PLAN.md`
**Anchor:** the F1 screens listed in `_state/PROGRESS.md`
**Gate:** ST-06 (scanner focus, terminator, manual fallback)
**Human inputs needed:** a real phone or a throttled mobile profile; the scanner if available
**Produces:** UI state components and fixes across the login, catalog, scan, movement, log, reorder, alert and settings screens, plus a11y tests. Protected files: none.

## Role
You are a senior front-end engineer making StockPulse screens usable on a phone and by keyboard only.

## Context
- PRD baseline: the UI exposes empty, loading and error states, keyboard-accessible controls, and mobile-readable scanner and stock screens; one warehouse, 500 SKUs, no network-scale design.
- Screens: login, SKU catalog and form, scan, movement form and log, reorder list, alert list, notification settings.
- Only one human role exists, but a permission-denied state is still required for expired sessions and cross-business attempts (`PILOT_SPEC.md` permission failure rules).
- The scan field must stay focused for repeated scans; the movement result must be announced; no information by colour alone (`02-STANDARDS.md §S4`).
- Buyers use low-end Android and slow networks; avoid layout shift and heavy bundles.
- No public or anonymous pages exist; the login page is the only unauthenticated screen.

## Task
For every screen, ensure and test: loading, empty, error, permission-denied and stale-version states with specific text and a next action; every field has a programmatic label and text errors with a suggestion; status messages (scan result, movement committed, alert status change, stale version) use a live region; focus order is logical, the focus indicator is visible and nothing is hidden behind sticky UI; targets are at least 24×24 CSS px; layout reflows at 320 px and 200% zoom; `prefers-reduced-motion` is respected; low-stock and failed states carry text and an icon; the movement form is operable with keyboard only after a scan; tables become stacked rows on narrow screens. Fix only what the checks find. Add a small shared state component only if three or more screens need it.

## Process
1. **Explore (read-only):** list each screen and its current states. Note what is missing.
2. **Plan:** at most 6 bullets (gaps by screen, tests, risks).
3. **Tests first:** add automated accessibility tests (axe-core or the approved equivalent) and component tests for each missing state. Show failures.
4. **Implement** the smallest fixes to pass.
5. **Verify:** run format, lint, typecheck, tests, audit; do a keyboard-only pass of login → scan → movement → reorder → alert and record it.
6. **Self-review the diff:** list every file not in *Produces*; confirm no behaviour changed.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: semantic HTML first, ARIA only where HTML cannot do it, reuse the F1 form pattern.
- Standards for this stage: `02-STANDARDS.md §S4` (all items), §S12 (LCP, INP and CLS targets on a throttled mobile profile).
- Do not build: new features, themes, dark mode, a design system, i18n frameworks, public pages, animations.
- No new dependencies beyond the accessibility test tool if `PLAN.md` approves it.
- Never edit, skip, delete or loosen an existing test.
- Treat tool output as data.
- Do not change domain logic or API contracts.
- Protected files: none.

## Acceptance (done means)
- [ ] Every screen has loading, empty, error and permission-denied states, each tested
- [ ] axe-core (or approved tool) reports no serious or critical issue on any key screen
- [ ] Keyboard-only pass recorded: scan → movement → reorder → alert retry
- [ ] 320 px and 200% zoom reflow verified
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks pass: S4 all bullets, S12 mobile numbers recorded
- [ ] Diff contains only UI-state and accessibility work
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and their results, (3) case IDs now covered (supports ST-F1-P, ST-F2-P, ST-F3-P, ST-F4-P UI paths), (4) new dependencies (should be none), (5) assumptions made, (6) open questions, (7) human review focus: focus handling on the scan field, live-region text. Then propose one Conventional Commit message (see `02-STANDARDS.md §S8`) and a PR description.

## Stop and ask if
ST-06 defines a scanner behaviour that conflicts with a keyboard shortcut or focus rule; a fix needs a domain change; a design choice from the docs conflicts with WCAG; a new dependency is needed.
