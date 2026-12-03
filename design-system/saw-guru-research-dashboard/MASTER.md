# SAW Guru Research Dashboard

## Product direction

An Indonesian research instrument for exploring teacher evaluation results with SAW. The interface should feel like a careful analytical workspace: calm, data-first, transparent about assumptions, and quick to scan. It is not a marketing site, an HR decision engine, or a claim of objective teacher quality.

## Visual system

- Keep the existing deep navy and restrained blue identity; reserve green for available/healthy data and amber for missing-data cautions.
- Use a cool, light canvas with white data surfaces, fine borders, modest radii, and almost imperceptible shadows. Avoid gradients, decorative blobs, glass effects, oversized empty hero areas, and hover-lift cards.
- Use the platform font stack (`Inter`, `Segoe UI`, `Arial`, sans-serif). Do not load remote fonts or other external visual assets; the app should remain fast and usable offline.
- Use tabular numerals for scores and counts. Keep labels compact but readable, and provide more breathing room around page headings than within dense tables.
- Use consistent inline SVG line icons for navigation. Do not use emoji or mixed Unicode glyphs as icons.
- Motion is limited to brief state transitions. Respect `prefers-reduced-motion`.

## Layout and components

- The persistent sidebar groups the 11 destinations by purpose: summary, data and criteria, SAW analysis, and research outputs. At tablet/mobile widths it becomes an accessible drawer with a dismissible backdrop.
- Each page starts with a clear title and a one-sentence explanation. Keep the active scenario visible where results depend on it.
- KPI cards emphasize actual values and their meaning; never populate unavailable data with fabricated values.
- Tables prioritize comparison: clear column labels, subtle row hover, visible sorting/filtering state, horizontal scrolling on narrow screens, and obvious empty/error states.
- Charts use the existing chart implementation and restrained blue/neutral series. Label the measured quantity and score axis, derive totals and ticks from actual values, and show empty data honestly. Do not add a charting dependency for cosmetic changes.
- Inputs and buttons have persistent labels, visible keyboard focus, and clear disabled states. All existing actions must continue to work.
- Use responsive layouts at 1440px, 1024px, 768px, and 375px. Avoid page-level horizontal overflow.

## Research language

- Prefer “Peringkat 1”, “Skor SAW”, “prioritas evaluasi”, and “hasil berbasis kriteria”.
- Explain the active criteria, weights, criterion types, and missing-data strategy where relevant.
- Do not call a teacher “the best” or present rankings as a definitive measure of quality.
- Preserve the source data and keep data processing, SAW calculations, and rendering separate.

## Tokens

The current implementation uses these values in `public/assets/styles.css`:

| Role | Value |
|---|---|
| Ink | `#172b3b` |
| Canvas | `#f2f5f7` |
| Surface | `#ffffff` |
| Sidebar | `#132d42` |
| Primary blue | `#356b8f` |
| Success | `#28735d` |
| Caution | `#946318` |
| Border | `#dce5eb` |

## Verification

Before delivery, verify every one of the 11 pages and its existing interactions, check 1440px/1024px/768px/375px layouts, keyboard focus and reduced motion, and run the project's focused tests. Do not report a visual/browser check as complete unless it was actually performed.
