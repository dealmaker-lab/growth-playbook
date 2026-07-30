# growth-playbook — Project Operating Manual

AppSamurai external, email-gated growth playbook (Next.js + Supabase). Augments the workspace CLAUDE.md at ~/Desktop/Claude Outputs/CLAUDE.md.

---

## Mobile-Native UX — HARD REQUIREMENT (added 2026-07-18)

External, email-gated lead-gen asset — most prospects open it on a phone, so mobile must be flawless. Mobile web must feel NATIVE, never a compressed desktop page. Self-executing, non-skippable.

**Skills (source of truth):** `mobile-native-web`, `platform-design-skills`, `mobile-ux-audit`. Load on ANY frontend/UI work.

**Every UI / component / page:**
- During: apply `mobile-native-web` — `dvh` not `100vh`, `viewport-fit=cover` + `env(safe-area-inset)` on the fixed bars (TopNav / SideNav / LeadBar / ProgressBar), 44-48px targets, 16px inputs + numeric keyboards (calculator + gate), responsive/legible charts, bottom sheets over modals, fluid `clamp()` type (already in use — keep it).
- Pre-commit: **`mobile-ux-audit` BLOCKS the commit** — 0 horizontal scroll at 320px, axe WCAG 2.2 AA, inputs >=16px, targets >=24px, mobile CWV (LCP<=2.5s / INP<=200ms / CLS<=0.1), reduced-motion honored. Run via e2e-lightpanda across iPhone SE / 13 / Pixel 7 + landscape. Log the score in the commit body.

**Full overhaul spec for this repo:** `./MOBILE-OVERHAUL-MASTER.md` (charts, ROI calculator, email gate, fixed-bar safe-area, long-form reading; all 6 routes).

Stored: 2026-07-18. User instruction: "apply the mobile hard-requirement wiring to the per-project CLAUDE.md."
