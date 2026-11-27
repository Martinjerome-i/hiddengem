# Hidden Gem Cafe — Phase 4: Menu Visual Storytelling & Scroll Animation Direction

> **Phase:** 4 — Inspection & Animation Design Proposal Only  
> **Strict Gate:** No HTML, CSS, JavaScript, or existing assets were modified.  
> **Goal:** Elevate `section.s-names` from a static broadsheet into a living editorial experience matching `s-build`, `s-gallery`, `s-amigos`, `s-hours`, and `s-visit`—using **only** the site's existing GSAP 3.15 + ScrollTrigger + SplitText + Lenis stack.

---

## 1. Existing Website Animation Audit

Inspected in [`sections.js`](file:///d:/GitHub/hiddengem/site/wp-content/themes/emg-topas/assets/js/modules/sections.js), [`app.js`](file:///d:/GitHub/hiddengem/site/wp-content/themes/emg-topas/assets/js/app.js), and [`scroll.js`](file:///d:/GitHub/hiddengem/site/wp-content/themes/emg-topas/assets/js/modules/scroll.js):

| Section / Primitive | Source Lines | GSAP / ScrollTrigger Pattern | Key Config & Timing |
| --- | --- | --- | --- |
| **`[data-split-chars]`** | [`sections.js#L11-L33`](file:///d:/GitHub/hiddengem/site/wp-content/themes/emg-topas/assets/js/modules/sections.js#L11-L33) | `SplitText.create` (`lines,chars`, `mask: 'lines'`) | `yPercent: 115`, `rotation: 'random(-14, 14)'`, `duration: 1.1`, `ease: 'back.out(1.4)'`, `stagger: 0.025`, `start: 'top 85%'`, `once: true` |
| **`[data-parallax]`** | [`sections.js#L72-L79`](file:///d:/GitHub/hiddengem/site/wp-content/themes/emg-topas/assets/js/modules/sections.js#L72-L79) | `gsap.fromTo` `yPercent: -amt → amt` | `ease: 'none'`, `start: 'top bottom'`, `end: 'bottom top'`, `scrub: true` |
| **`s-build`** | [`sections.js#L195-L238`](file:///d:/GitHub/hiddengem/site/wp-content/themes/emg-topas/assets/js/modules/sections.js#L195-L238) | Pinned WebGL 3D build (`pin: true`, `400vh`) | `anticipatePin: 1`, `scrub: true` *(avoid pinning for readable menu)* |
| **`s-gallery`** | [`sections.js#L240-L285`](file:///d:/GitHub/hiddengem/site/wp-content/themes/emg-topas/assets/js/modules/sections.js#L240-L285) | Pinned horizontal track + `containerAnimation` | Cards `rotate: 6 → 0, scale: 0.86 → 1` (`scrub: true`); `.card__title` `back.out(2)` |
| **`s-amigos`** | [`sections.js#L287-L312`](file:///d:/GitHub/hiddengem/site/wp-content/themes/emg-topas/assets/js/modules/sections.js#L287-L312) | Pinned `duo` wipe + `.s-amigos__how > span` stagger | `y: 40, opacity: 0, stagger: 0.12, duration: 0.8, ease: 'back.out(2)'`, `start: 'top 90%'`, `once: true` |
| **`s-hours`** | [`sections.js#L314-L338`](file:///d:/GitHub/hiddengem/site/wp-content/themes/emg-topas/assets/js/modules/sections.js#L314-L338) | `[data-hours-row]` slide + `.s-hours__disc` scrub | Rows: `xPercent: -30, opacity: 0, stagger: 0.12, ease: 'expo.out'`; Disc: `scale: 0.5 → 1, rotate: -30 → 0` (`scrub: true`) |
| **`s-visit`** | [`sections.js#L340-L379`](file:///d:/GitHub/hiddengem/site/wp-content/themes/emg-topas/assets/js/modules/sections.js#L340-L379) | `.s-visit__pictos li` stagger + `.s-visit__illu` scrub | Pictos: `y: 30, opacity: 0, stagger: 0.06, ease: 'back.out(2)'`; Illu: `rotate: -25 → 8, scale: 0.6 → 1` (`scrub: true`) |

**Lenis & Lifecycle Integration:**
- [`scroll.js#L9-L12`](file:///d:/GitHub/hiddengem/site/wp-content/themes/emg-topas/assets/js/modules/scroll.js#L9-L12): Lenis (`lerp: 0.09`) drives `ScrollTrigger.update` via `gsap.ticker`.
- [`app.js#L73-L82`](file:///d:/GitHub/hiddengem/site/wp-content/themes/emg-topas/assets/js/app.js#L73-L82): When `prefers-reduced-motion: reduce` matches, `root.classList.add('reduced')` is set and `initSections()` is skipped entirely.
- [`app.js#L85,L114-L119`](file:///d:/GitHub/hiddengem/site/wp-content/themes/emg-topas/assets/js/app.js#L85): `ScrollTrigger.config({ ignoreMobileResize: true })` + debounced `ScrollTrigger.refresh()` on viewport width change.

---

## 2. Food Image Asset Requirements & Exact Placement

Inspection of [`assets/img/photos/`](file:///d:/GitHub/hiddengem/site/wp-content/themes/emg-topas/assets/img/photos) and [`assets/img/illu/`](file:///d:/GitHub/hiddengem/site/wp-content/themes/emg-topas/assets/img/illu) confirms **no suitable assets currently exist** in the repository (all existing photos depict French tapas/pinchos/cazuelas).

**4 Required Custom Food Visuals (plus 1 Optional) — Transparent WebP Cutouts:**
All assets should be isolated commercial food photography cutouts (`transparent` WebP, natural warm lighting matching `--rouge`/`--creme`, soft contact shadow baked or subtle `drop-shadow`, `decoding="async"`):

| # | Target File (`assets/img/menu/`) | Subject | Exact Placement in Approved Layout |
| --- | --- | --- | --- |
| 1 | `menu-snacks.webp` | Crispy French fries & golden nuggets in a kraft cone/cup | Movement I — Bottom-right corner of the `01 Snacks / 03 Buns` `--creme-fond` sheet (replacing the placeholder SVG line-art) |
| 2 | `menu-milkshake.webp` | Tall chilled chocolate/strawberry milkshake glass with straw | Movement II — Bottom-right of the `05 Milkshakes` open `--rouge` column (replacing the placeholder SVG line-art) |
| 3 | `menu-momos.webp` | Steaming bamboo basket with momos (overhead/3-quarter cutout) | Movement II — Tucked at the top-right corner of the `06 Momos (Steam / Fried)` `--creme` sheet |
| 4 | `menu-brownie.webp` | Warm chocolate brownie topped with a scoop of vanilla ice cream | Movement III — Overlapping the bottom-right corner of the tilted `09 Brownie` `--creme-fond` sheet |
| 5 *(opt)* | `menu-loaded-fries.webp` | Cheesy loaded fries tray *(only if Movement III left column needs visual counterbalance)* | Movement III — Right side of `08 Loaded Fries` open `--rouge` block |

---

## 3. Proposed Category-by-Category Animation Storyboard

Using **`gsap.matchMedia()`** inside `sections.js` (so desktop and mobile timelines are cleanly scoped and automatically reverted on resize):

### A. Menu Introduction (`.s-names__intro` + `.menu-index`)
- **Title:** Retain existing `[data-split-chars]` reveal (`Our Full Menu, Eleven Categories :`).
- **Category Index Pills (`.menu-index a`):** Restrained stagger entrance (`y: 16, opacity: 0, duration: 0.55, stagger: 0.03, ease: 'power3.out'`, `start: 'top 88%'`, `once: true`)—matching `.s-visit__pictos li`.

### B. Movement I — `01 Snacks`, `03 Buns` & `02 Pasta`, `04 Sandwich`
- **Snacks Visual (`menu-snacks.webp`):** Enters from below with a subtle rotation settle (`y: 36, rotate: 6 → -2, opacity: 0 → 1, duration: 0.9, ease: 'power3.out'`, `once: true`), followed by gentle scroll-linked `yPercent: -6 → 6` (`scrub: true`).
- **Pasta & Sandwich:** Category headings (`cat-head`) slide subtly (`y: 18, opacity: 0`), while `.menu-item` rows stagger in (`y: 12, opacity: 0, stagger: 0.035, duration: 0.5, ease: 'power2.out'`, `once: true`)—keeping prices aligned and immediately readable.

### C. Movement II — `05 Milkshakes` & `06 Momos`, `07 Soda`
- **Milkshake Hero Visual (`menu-milkshake.webp`):** Smooth upward entrance (`y: 44, opacity: 0, duration: 0.95, ease: 'power3.out'`) + gentle scroll-linked `[data-parallax="-8"]` (`scrub: true`, zero rotation/bounce).
- **Momos Visual (`menu-momos.webp`):** Reveals beside `06 Momos (Steam / Fried)` (`scale: 0.92 → 1, opacity: 0 → 1, duration: 0.85`). Optional ultra-subtle CSS/SVG rising steam wisps (`opacity: 0.18–0.35`, slow `5s` linear drift, `pointer-events: none`, disabled under `prefers-reduced-motion`).
- **Items:** Controlled `0.03s` row stagger per category.

### D. Movement III — `08 Loaded Fries` & `09 Brownie`
- **Brownie Hero Moment (`menu-brownie.webp`):** Enters with a restrained rotation settle (`rotate: -8 → -2, scale: 0.94 → 1, opacity: 0 → 1`, `scrub: true` or `once: true` triggered at `top 82%`) complementing the `-1deg` tilted `--creme-fond` sheet.

### E. Movement IV (`10 Hot Beverages`, `11 Bun Pizza`) & Closing CTA
- **Hot Beverages & Bun Pizza:** Clean `y: 20, opacity: 0` card/column reveal (`stagger: 0.1`, `once: true`).
- **Closing CTA (`.s-names__cta`):** Retain `[data-cursor-text="Visit Us"]` + add a subtle `y: 28, opacity: 0, duration: 0.85, ease: 'expo.out'` entrance (`once: true`) above the existing `.s-amigos.edge-wave::before` scalloped transition.

---

## 4. Desktop vs. Mobile Motion Behavior

| Aspect | Desktop (`>= 761px`) | Mobile (`<= 760px`) |
| --- | --- | --- |
| **Food Cutout Size** | `clamp(130px, 13vw, 210px)` | `clamp(76px, 22vw, 110px)` (tucked cleanly so item text never wraps awkwardly) |
| **Parallax (`scrub: true`)** | Gentle `yPercent: ±6` to `±8` on food cutouts | Disabled or reduced to `±3` (prevents jitter with mobile address bar) |
| **Item Row Staggers** | `y: 12, stagger: 0.035, duration: 0.5` (`once: true`) | Simplified to whole-category `y: 16, duration: 0.45` (`once: true`) so fast thumb scrolling never catches half-faded rows |
| **Scroll Pinning** | None (`0` pinned elements) | None (`0` pinned elements) |

---

## 5. Performance & Reduced-Motion Guarantees

- **GPU-Only Properties:** Animate exclusively `transform` (`translate3d`, `scale`, `rotate`) and `opacity`—zero `top`/`margin`/`height` animations, zero layout shifts (`width`/`height` attributes set on all `<img>` tags).
- **No Duplicate ScrollTriggers:** Each `.menu-band` / `.menu-cat` registers a single `once: true` reveal; `gsap.matchMedia()` automatically kills and recreates triggers cleanly on breakpoint crossings.
- **Reduced Motion (`prefers-reduced-motion: reduce`):** [`app.js#L73-L82`](file:///d:/GitHub/hiddengem/site/wp-content/themes/emg-topas/assets/js/app.js#L73-L82) bypasses `initSections()` entirely and adds `.reduced` to `<html>`. Because all menu elements default to `opacity: 1` in CSS (and `.from()` tweens only run inside `initSections()`), every category, item, price, and food visual renders immediately at full opacity with zero motion.

---

## 6. Files Requiring Modification in Phase 5 (Implementation)

1. **New Assets:** `site/wp-content/themes/emg-topas/assets/img/menu/` (+ root mirror `wp-content/...`): `menu-snacks.webp`, `menu-milkshake.webp`, `menu-momos.webp`, `menu-brownie.webp` (and optional `menu-loaded-fries.webp`).
2. **HTML:** [`site/index.html`](file:///d:/GitHub/hiddengem/site/index.html) & [`index.html`](file:///d:/GitHub/hiddengem/index.html) — swap the 2 placeholder SVGs inside `section.s-names` for the responsive `<img>` food cutouts (`[data-menu-visual]`).
3. **CSS:** [`site/wp-content/themes/emg-topas/assets/css/main.css`](file:///d:/GitHub/hiddengem/site/wp-content/themes/emg-topas/assets/css/main.css) & [`wp-content/.../main.css`](file:///d:/GitHub/hiddengem/wp-content/themes/emg-topas/assets/css/main.css) — add `.menu-visual` positioning, responsive sizing, subtle `drop-shadow`, and optional reduced-motion-safe steam accent.
4. **JavaScript:** [`site/wp-content/themes/emg-topas/assets/js/modules/sections.js`](file:///d:/GitHub/hiddengem/site/wp-content/themes/emg-topas/assets/js/modules/sections.js) & [`wp-content/.../sections.js`](file:///d:/GitHub/hiddengem/wp-content/themes/emg-topas/assets/js/modules/sections.js) — upgrade the `/* ---------- 06 Menu (s-names) ---------- */` block with `gsap.matchMedia()` storyboard reveals and food visual scrub/parallax.

---

### Approval Gate
1. Confirm you approve this **Phase 4 Animation Storyboard** and the **4 hero food cutout assets** (`menu-snacks.webp`, `menu-milkshake.webp`, `menu-momos.webp`, `menu-brownie.webp` — plus whether you want the optional 5th `menu-loaded-fries.webp`).
2. Let me know if you'd like me to generate those 4 transparent food cutouts (using `image-generator` or sourcing) in the next phase before wiring them into `section.s-names`.
