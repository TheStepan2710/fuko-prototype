---
name: fuko-design
description: Use this skill to generate well-branded interfaces and assets for FUKO (ФУКО), either for production or throwaway prototypes/mocks/etc. Contains essential design guidelines, colors, type, fonts, assets, and UI kit components for prototyping.
user-invocable: true
---

Read the README.md file within this skill, and explore the other available files.
If creating visual artifacts (slides, mocks, throwaway prototypes, etc), copy assets out and create static HTML files for the user to view. If working on production code, you can copy assets and read the rules here to become an expert in designing with this brand.
If the user invokes this skill without any other guidance, ask them what they want to build or design, ask some questions, and act as an expert designer who outputs HTML artifacts _or_ production code, depending on the need.

## Quick start
- Link `styles.css` (the @import manifest) for all tokens + fonts. Author against the friendly aliases in `tokens/aliases.css` (`--bg`, `--primary`, `--success`, `--r-xl`, `--space-4`, `--shadow-md`, `--font-serif`…).
- Components live under `components/<group>/` as `<Name>.jsx` and compile to `window.FUKODesignSystem_23dd6b`. To use them in an HTML page: load React + Babel (pinned), `lucide.min.js`, then `_ds_bundle.js`, then read components off the namespace. See any `*.card.html` for the exact pattern.
- Icons: **Lucide** via CDN — `<i data-lucide="name"></i>` + `lucide.createIcons()`.

## The brand in short
Warm editorial calm. **Ruby `#8B3A4A`** accent on a **sand `#F5F3F0`** canvas, white cards, graphite text. **Bitter** serif headings, **Onest** sans body. 12px default radius, soft shadows, ruby-tinted glow on primary buttons. Sentence-case, verb-first Russian copy. No gradients, no emoji. Full detail in README.md (CONTENT FUNDAMENTALS, VISUAL FOUNDATIONS, ICONOGRAPHY).

## What's here
- `tokens/` — colors, type, spacing, shadows, radii (all Figma Variables incl. dark theme).
- `components/` — core, forms, display, feedback, navigation, brand, fuko (product-specific: CycleCard, AISummaryBlock, CommentItem, CycleStatusBadge).
- `ui_kits/fuko-app/` — interactive product recreation (dashboard + cycle detail).
- `guidelines/` — foundation specimen cards.
- `assets/illustrations/` — brand mascot for empty states.
