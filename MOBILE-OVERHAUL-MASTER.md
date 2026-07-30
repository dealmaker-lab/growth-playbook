# Mobile-Native Overhaul — `growth-playbook` (AppSamurai external playbook)
### Single comprehensive execution prompt — paste this whole file into a Claude Code session opened in the growth-playbook repo.

You are performing a **complete mobile-web UX/UI overhaul** of this external, email-gated marketing playbook (Next.js App Router, Stripe-aesthetic `DESIGN.md`, Supabase lead capture). It is chart-heavy, has a 2,009-LOC ROI calculator, an email gate, long-form ebook content, and a scroll-driven reading experience with a side TOC. **This is a lead-gen asset — most prospects will open it on a phone**, so mobile must be flawless: a premium native **reading + tool** experience, not a desktop page squeezed onto a phone. Work the phases in order; ship nothing until the Verification gate is green.

---

## 0. Ground truth — measured audit (2026-07-18)
Structurally **much cleaner** than the ops app — already fairly responsive: **0** fixed-px widths, **0** `overflow-x` tables, **0** `text-xs`, **30** `clamp()` fluid-type uses. The real mobile risks are specific:
- **12+ chart components** (`ASABubbleChart`, `LTVChart`, `RetentionChart`, `MarketShareChart`, `GenreChart`, `TrendsChart`, `DoughnutChart`, `ProgrammaticChart`, `OEMFormatChart`, `AdTypesChart`, `TapNationChart`, `AnnualTrendsPanel`) → legibility + interaction on small screens.
- **`calculator/page.tsx` = 2,009 LOC** interactive ROI calculator → inputs/sliders/results on mobile.
- **`shared/EmailGate.tsx`** (+120 gate/unlock refs) → the conversion moment.
- **Fixed bars with ZERO `safe-area`:** `TopNav`, `SideNav`, `LeadBar`, `ProgressBar`.
- **2** `h-screen`, **0** `dvh`; no `viewport-fit=cover`.
- Scroll-driven hooks: `useScrollReveal`, `useAnimatedCounters`, `useProgressBar`, `useSideNav`, `useG2Chart`.

## 1. Skills / 2. Rulebook / 3. Protocol
If installed, load `mobile-native-web`, `platform-design-skills`, `mobile-ux-audit`, `impeccable /adapt`. The rules are inlined below so this works regardless. **Rulebook (non-negotiable):** `dvh/svh` not `100vh`; `viewport-fit=cover` + `env(safe-area-inset-*)` on every fixed edge; ≥44–48px targets (≥8px apart); 16px inputs + correct keyboards; thumb-first; drag-dismiss bottom sheets not centered modals; instant tap feedback + `@use-gesture`; `overscroll-behavior` + scroll-snap; skeletons + view transitions; fluid `clamp()` type; keep `DESIGN.md` tokens, **no `dark:`**, no hardcoded hex. **Protocol:** mobile-first, don't regress desktop; phase ≤5 files; re-read before edit; triple-layer review **+ `mobile-ux-audit`** before each commit; log the score.

---

## 4. PHASE 1 — Foundation
- **`src/app/layout.tsx`:** add the `viewport` export with `viewportFit:'cover'` + `themeColor` from `DESIGN.md` (Stripe bg). Don't disable zoom.
- **`globals.css`:** add the `min-h-dvh`/`h-dvh` utilities + `.pt-safe/.pb-safe/.px-safe` + `@media(max-width:640px){input,select,textarea{font-size:16px}}` + a `prefers-reduced-motion` base. Replace the **2** `h-screen`/`100vh` (likely the hero) with `min-h-dvh`.

## 5. PHASE 2 — Navigation & fixed bars (safe-area is the gap)
- **`shared/TopNav.tsx`:** mobile header with `pt-safe`, ≥44px controls, condensed logo + menu.
- **`shared/SideNav.tsx`** (desktop section TOC, driven by `useSideNav`): on `<lg`, convert to a mobile TOC — a floating "Contents" button that opens a **bottom sheet** of sections (tied to `useProgressBar`), or a slim sticky progress-linked mini-TOC. Do **not** just hide it — the long-form pages need in-page navigation on mobile.
- **`shared/LeadBar.tsx`** (sticky CTA): add `pb-safe`, give `<body>`/main bottom padding so it never covers content, CTA ≥44px in the thumb zone.
- **`shared/ProgressBar.tsx`:** respect `safe-area` top; ensure `TopNav` + `ProgressBar` + `LeadBar` don't collide or stack awkwardly on small screens (test the three together at 375px).

## 6. PHASE 3 — Charts (the biggest content risk)
- Wrap **every** `src/components/charts/*` in a responsive container that fills width and caps height; make each legible at **360px**: reduce tick density, rotate/abbreviate axis labels, move legends below the chart, and use **tap** tooltips (not hover-only).
- Configure the chart lib (via `useG2Chart` / chart options) with `responsive: true` + `maintainAspectRatio: false`, and re-render on resize.
- Wide / many-series charts (`RetentionChart` cohort, `ASABubbleChart`, `MarketShareChart`, `AnnualTrendsPanel`): either a **simplified mobile variant** or `overflow-x-auto` + `scroll-snap` + a visible "scroll →" affordance. Stack multi-chart panels vertically.

## 7. PHASE 4 — ROI Calculator (`calculator/page.tsx`, 2,009 LOC — the killer feature)
- Every numeric input: **16px**, `inputmode="decimal"`/`"numeric"`, correct keyboard; sliders get **≥44px touch thumbs** with a live value label and tappable +/− steppers.
- **Layout:** inputs stack single-column; move results to a **sticky bottom summary** (or a "See results" that scrolls/sheets) so the payoff is always one thumb-tap away; keep the primary CTA reachable.
- `calculator/KeywordInsights.tsx` and any result tables → stacked cards on mobile.
- Recalc must feel instant and the on-screen keyboard must never cover the field being edited (scroll focused field into view).

## 8. PHASE 5 — Email gate (`shared/EmailGate.tsx`)
- Email field: **16px**, `type="email" inputmode="email" autocomplete="email"`; submit CTA ≥44px in the thumb zone.
- If the gate is a modal → **bottom sheet** (`vaul`) with `pb-safe`; if inline → ensure it doesn't trap scroll and the unlock reveal animates smoothly. Keyboard must not cover the input or CTA. Preserve the 90-day cookie unlock flow.

## 9. PHASE 6 — Long-form reading (`PlaybookContent`, `ebooks/*`, `TrendingContent`, `FAQ`)
- Content routes (`/growth-playbook`, `/monetization-playbook`, `/rewarded-playtime`): comfortable reading — verify line length, paragraph spacing, **responsive images** (`max-w-full h-auto`), inline links/CTAs ≥44px, and any in-content tables → stacked. (`ebooks/MonetizationPlaybookContent` is 3,541 LOC — check it section by section.)
- **`FAQ.tsx`** accordion: 44px tap rows, smooth expand, correct `aria`.
- `useScrollReveal` / `useAnimatedCounters`: honor `prefers-reduced-motion`; **content must default visible** so nothing disappears if the animation/JS doesn't run; keep to transform/opacity for 60fps.
- `RelatedEbooks` cards → single column, tap targets.

## 10. Verification — the gate (before every commit)
Run **`mobile-ux-audit`** on each changed screen across **iPhone SE 375 · iPhone 13 390 · Pixel 7 412 + landscape**, reduced-motion, and 200% zoom. **Block** on: horizontal scroll at 320px · axe WCAG 2.2 AA violation · input <16px · tap target <24px · "poor" mobile CWV (LCP>4s/INP>500ms/CLS>0.25) · motion ignoring reduced-motion. Wire assertions through **e2e-lightpanda**. Log `mobile-ux-audit: NN/100, 0 blockers` per commit. (This is a marketing asset — also sanity-check **LCP ≤2.5s** on the hero and gate.)

## 11. Route coverage (nothing skipped)
`/` (home) · `/growth-playbook` · `/monetization-playbook` · `/rewarded-playtime` · `/calculator` · `/admin/analytics` — all covered by Phases 1–6 (foundation + nav/bars touch every route; charts/calculator/gate/reading map to their pages).

Work top-to-bottom, commit per phase (≤5 files), audit-gated, desktop preserved. The bar: a prospect on a phone should feel this was designed for them.
