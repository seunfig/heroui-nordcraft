# hero-ui-nordcraft registry — New Rubies starter assets

Distributable Nordcraft assets derived from **HeroUI v3.2.9** (Apache-2.0, pin `af303cb6fdc7ac1f4a29d5a9ba2daa0e7685af93`), built in the `newrubies` project (branch `start`, export commit `7cad473c`). Methodology/skills live in the separate `seunfig/nordcraft-skills` repo — this repo holds only verified assets, manifests, and records.

> **Honest status:** HeroUI-*inspired* with documented adaptations — not a verified upstream port. Per-component API mapping records are pending (see Gaps).

## Contents

- `components/<name>/component.json` — editor-saved component record (source of truth; paste envelopes are regenerated from these + the `nordcraft` skill)
- `components/<name>/manifest.json` — dependencies, licence, install order, verification level
- `components/<name>/upstream/` — pinned HeroUI v3.2.9 source for that component: React implementation (`react/`), Tailwind-Variants recipe (`styles-src/`), and component CSS (`styles-css/`), downloaded verbatim from `heroui-inc/heroui` @ tag `v3.2.9` (commit `af303cb…`). Apache-2.0 — see `LICENSE-HEROUI.txt`; these files are reference/adaptation sources, not Nordcraft code.
- `LICENSE-HEROUI.txt` — upstream Apache-2.0 licence text (notices preserved)
- `foundations/tokens.json` — the 125-token `--hui-*` Light/Dark theme definitions as exported

## Assets

**L3 — editor-saved in New Rubies (19):** hero-avatar · hero-avatar-group · hero-badge · hero-button · hero-button-group · hero-card · hero-chip · hero-close-button · hero-kbd · hero-link · hero-scroll-shadow · hero-separator · hero-skeleton · hero-spinner · hero-surface · hero-toggle-button · hero-toggle-button-group · hero-toolbar · hero-typography

**Source-only / Discovered (54):** upstream TSX/CSS present under `upstream/`, manifests marked verification `none` — not yet extracted or built in Nordcraft:
hero-accordion · hero-alert · hero-alert-dialog · hero-autocomplete · hero-breadcrumbs · hero-calendar · hero-checkbox · hero-checkbox-group · hero-color-area · hero-color-field · hero-color-picker · hero-color-slider · hero-color-swatch · hero-color-swatch-picker · hero-combo-box · hero-date-field · hero-date-picker · hero-date-range-picker · hero-description · hero-disclosure · hero-disclosure-group · hero-drawer · hero-dropdown · hero-error-message · hero-field-error · hero-fieldset · hero-form · hero-input · hero-input-group · hero-input-otp · hero-label · hero-list-box · hero-meter · hero-modal · hero-number-field · hero-pagination · hero-popover · hero-progress-bar · hero-progress-circle · hero-radio-group · hero-range-calendar · hero-search-field · hero-select · hero-sheet · hero-slider · hero-switch · hero-table · hero-tabs · hero-tag-group · hero-textarea · hero-textfield · hero-time-field · hero-toast · hero-tooltip

(Together these are the complete free HeroUI v3 web set at the pin: 73 components.)

Plus in-project (not yet registry assets): `app-provider` (sc-provider root + toast provider + Rubies Display `@font-face` ×5 weights via jsDelivr @93c6ab7, OFL-1.1), `HomePage` showcase, action `observeScrollShadow`.

## Measured contrast (from exported token values, Light/Dark)

| Pair | Light | Dark | AA normal (4.5:1) |
|---|---|---|---|
| foreground/background | 16.25:1 | 19.79:1 | pass |
| muted/background | 4.43:1 | 7.72:1 | Light fail (marginal — 4.83:1 on white surface) |
| accent-foreground/accent | 3.59:1 | 3.59:1 | fail normal text — documented deviation or darker text token required |
| danger-foreground/danger | 3.48:1 | 4.35:1 | fail normal text — documented deviation |
| focus/background | 3.38:1 | 5.51:1 | Light fail 3:1 non-text floor is met (3.38 > 3) |
| border/background | 1.24:1 | 1.39:1 | decorative hairlines only |

Known token issue: `--hui-link-hover` currently aliases `--hui-foreground` in both themes (no visible hover distinction) — decide a distinct hover value in the next token pass.

## Gaps (before any "production-verified" claim)

1. **API fidelity records** — per-component HeroUI prop → Nordcraft attribute mapping with adaptations labelled (e.g. Button `is-pending`/`is-icon-only` kebab attributes vs upstream `isPending`/`isIconOnly`; wrapper conveniences on Avatar/Chip).
2. **Spark toggle decision** — `hero-toggle-button(-group)` are native (element root, `aria-pressed`, `onPress`); Spark `sc-toggle`/`sc-toggle-group` emit object payloads and group value semantics. Decide + test live before any migration; preserve public `onPress` contract either way.
3. **Scroll Shadow QA** — horizontal scroll, no-overflow, disabled/manual visibility, resize/content-change, observer cleanup on unmount (action `observeScrollShadow`).
4. **Runtime/a11y verification** — keyboard, focus-visible, pending semantics (native Button supports `aria-busy`; Spark `sc-button` prop schema does not expose it), reduced motion, label↔control wiring — per component, live.
5. **Spark baseline** — installed package displays 1.4.4 (`sc-version`) yet contains `sc-dropdown-scroll-area` (1.5.0 content). Treat as content-verified per behaviour tested, not version-label-verified.

## Licence

HeroUI core is Apache-2.0 (NextUI Inc.). Adapted assets must preserve licence/attribution notices and mark modifications. Rubies Display font is OFL-1.1 (seunfig/rubies-display-font). Pro/commercial HeroUI resources are excluded.
