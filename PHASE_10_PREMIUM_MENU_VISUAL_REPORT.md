# Hidden Gem Cafe — Phase 10: Premium Outer Background & Editorial Framing Report

## Summary

Enhanced the outer visual presentation of `section.s-names` in place using pure CSS gradients, subtle inline-SVG paper-grain texture, double-rule editorial framing, and delicate corner filigree brackets—strictly within the existing Hidden Gem Cafe brand palette (`--rouge`, `--bordeaux`, `--brun`, `--creme`, `--creme-fond`, `--jaune`, `--orange-rouge`, `--bleu`). All 11 categories, 46 menu items/prices, transparent PNG cutouts, 3-column broadsheet layout, sticky sidebar, and mobile navigation remain intact.

## Visual Direction Comparison

Two distinct outer framing approaches were prototyped and visually compared at `1440px` before selecting the final direction:

1. **Approach A — Integrated Folio Frame (`.menu-shell` framed):**
   - Wrapped both `.menu-sidebar` and `.menu-broadsheet` inside a single double-ruled folio frame with corner brackets.
   - **Pros:** Strong corner filigree brackets (`22px` Jaune/Creme L-brackets with diamond accents) and cohesive double-rule border.
   - **Cons:** Left an empty dark-bordeaux vertical void beneath the sticky `.menu-sidebar` on initial load.
   - Screenshot: [phase10_approach_a_desktop.png](file:///C:/Users/Martin/.gemini/antigravity/brain/b10879d9-2294-43a3-8d91-a40085e727eb/phase10_approach_a_desktop.png)

2. **Approach B — Layered Bistro Mat (`.menu-broadsheet` framed):**
   - Framed the 3-column `.menu-broadsheet` directly as a unified printed menu mat while keeping `.menu-sidebar` in the Rouge margin, paired with a subtle diagonal weave and tonal Rouge depth.
   - **Pros:** Tightly binds all 3 menu columns into one bespoke restaurant menu sheet with zero awkward void under the sticky sidebar.
   - Screenshot: [phase10_approach_b_desktop.png](file:///C:/Users/Martin/.gemini/antigravity/brain/b10879d9-2294-43a3-8d91-a40085e727eb/phase10_approach_b_desktop.png)

**Selected Direction (Refined Hybrid):** Combined Approach B's tight `.menu-broadsheet` folio mat and tonal Rouge diagonal-weave + SVG paper-grain canvas with Approach A's crisp double-rule Creme/Jaune borders and four delicate SVG corner filigree brackets.

## Files Modified

Both CSS files are synchronized with matching SHA-256 hashes (`CSS_SYNC True`):

- [site/wp-content/themes/emg-topas/assets/css/main.css](file:///D:/GitHub/hiddengem/site/wp-content/themes/emg-topas/assets/css/main.css#L1004-L1140) & [wp-content/themes/emg-topas/assets/css/main.css](file:///D:/GitHub/hiddengem/wp-content/themes/emg-topas/assets/css/main.css#L1004-L1140):
  - `.s-names` & `.s-names::before`: Deep tonal Rouge vignette (`#B21236` → `#9A112F` → `#841229`), subtle `135deg` micro-weave, and `opacity: 0.05` inline-SVG paper grain.
  - `.menu-broadsheet`, `::before`, `::after`: Layered Bordeaux/Brun tonal mat, `1px` outer Creme border, `1px` inset Jaune hairline, and four `22px` SVG corner filigree brackets.
  - `.menu-panel--light`, `.menu-panel--dark`, `.menu-panel--feature`, `.menu-col--centre`: Refined `1px` perimeter hairlines and soft contact shadows for cleaner separation from the outer folio mat.
  - `@media (max-width: 760px)` ([main.css](file:///D:/GitHub/hiddengem/site/wp-content/themes/emg-topas/assets/css/main.css#L1960-L1995)): Strips desktop folio padding/borders/corners on mobile so panels remain spacious and edge-aligned beneath the horizontal sticky category nav.

*No HTML or JavaScript files required modification.*

## Playwright Verification Results

Verified against local HTTP server (`http://127.0.0.1:8081/`):

| Viewport / Check | Overflow | Panels | Items | Images | Hidden Panels | Errors |
|---|---|---|---|---|---|---|
| `1440x900` (fold, sticky, release, full) | `false` (`1440px`) | `11` | `46` | `10 / 10` | `0` | `0` console, `0` page |
| `390x844` (mobile) | `false` (`390px`) | `11` | `46` | `10 / 10` | `0` | `0` |
| `1440x900` (`prefers-reduced-motion: reduce`) | `false` (`1440px`) | `11` | `46` | `10 / 10` | `0` | `0` |

- **Sticky Sidebar (`1440x900`):** Starts at `top: 279.94px`, pins at `top: 94px` mid-section, and releases at `top: -9.25px` near section end (`1888px` total section height).

## Captured Screenshots

- Desktop Full Section (`1440x900`): [phase10_desktop_1440_full.png](file:///C:/Users/Martin/.gemini/antigravity/brain/b10879d9-2294-43a3-8d91-a40085e727eb/phase10_desktop_1440_full.png)
- Mobile First Fold (`390x844`): [phase10_mobile_390_fold.png](file:///C:/Users/Martin/.gemini/antigravity/brain/b10879d9-2294-43a3-8d91-a40085e727eb/phase10_mobile_390_fold.png)
- Mobile Full Section (`390x844`): [phase10_mobile_390_full.png](file:///C:/Users/Martin/.gemini/antigravity/brain/b10879d9-2294-43a3-8d91-a40085e727eb/phase10_mobile_390_full.png)
