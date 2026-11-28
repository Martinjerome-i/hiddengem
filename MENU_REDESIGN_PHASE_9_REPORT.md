# Hidden Gem Cafe — Phase 9 Menu Redesign Report

## Summary

Replaced the `section.s-names` menu layout in place with a compact, printed restaurant broadsheet 3-column editorial menu while preserving Hidden Gem Cafe's existing brand palette (`--rouge`, `--creme`, `--creme-fond`, `--jaune`, `--orange-rouge`, `--bleu`, `--brun`, `--bordeaux`), self-hosted typography (`Archivo`, `Barlow Condensed`, `Source Sans 3`), sticky left category sidebar (`.menu-sidebar`), all **11 categories**, and all **46 verified menu items and prices**.

## Files Modified

Both production copies (`site/` and root) are synchronized with matching SHA-256 hashes:

- [site/index.html](file:///D:/GitHub/hiddengem/site/index.html#L620-L744) & [index.html](file:///D:/GitHub/hiddengem/index.html#L620-L744): Replaced `.menu-grid` with `.menu-broadsheet` 3-column layout (`menu-col--left`, `menu-col--centre`, `menu-col--right`), alternating `.menu-panel--light`, `.menu-panel--dark`, and `.menu-panel--feature` panels, `.menu-item__dots` dotted leaders, and transparent PNG food cutouts integrated directly inside panels.
- [site/wp-content/themes/emg-topas/assets/css/main.css](file:///D:/GitHub/hiddengem/site/wp-content/themes/emg-topas/assets/css/main.css#L1059-L1151) & [wp-content/themes/emg-topas/assets/css/main.css](file:///D:/GitHub/hiddengem/wp-content/themes/emg-topas/assets/css/main.css#L1059-L1151): Added `.menu-broadsheet`, `.menu-col*`, `.menu-panel*`, `.menu-item__dots`, tablet (`@media (max-width: 1120px)`), and mobile (`@media (max-width: 760px)`) styles.
- [site/wp-content/themes/emg-topas/assets/js/modules/sections.js](file:///D:/GitHub/hiddengem/site/wp-content/themes/emg-topas/assets/js/modules/sections.js#L286-L331) & [wp-content/themes/emg-topas/assets/js/modules/sections.js](file:///D:/GitHub/hiddengem/wp-content/themes/emg-topas/assets/js/modules/sections.js#L286-L331): Updated `section.s-names` `IntersectionObserver` and GSAP ScrollTrigger reveals for `.menu-panel[id]`.

## Broadsheet Column Composition

- **Left Column (`menu-col--left`):** `01 Snacks`, `02 Pasta`, `03 Buns`, `04 Sandwich`
- **Centre Column (`menu-col--centre`):** `05 Milkshakes` (feature panel), `06 Momos (Steam / Fried)`, `07 Soda`
- **Right Column (`menu-col--right`):** `08 Loaded Fries`, `09 Brownie`, `10 Hot Beverages`, `11 Bun Pizza`
- **Footer Notes & CTA:** Preserved `Parcel: +₹5 extra on each.`, `Every order will take 10 to 15 minutes to serve.`, and `.s-names__cta` (`COME TASTE THE JOY!`).

## Playwright Verification Results

Verified against local HTTP server (`http://127.0.0.1:8081/`) across desktop, tablet, mobile, and reduced-motion viewports:

| Viewport / Mode | Overflow | Panels | Items | Images Loaded | Hidden Panels | Errors |
|---|---|---|---|---|---|---|
| `1440x900` (fold, sticky, release, full) | `false` (`1440px`) | `11` | `46` | `10 / 10` | `0` | `0` console, `0` page |
| `1366x768` | `false` (`1366px`) | `11` | `46` | `10 / 10` | `0` | `0` |
| `1024x768` | `false` (`1024px`) | `11` | `46` | `10 / 10` | `0` | `0` |
| `390x844` (mobile) | `false` (`390px`) | `11` | `46` | `10 / 10` | `0` | `0` |
| `360x800` (mobile) | `false` (`360px`) | `11` | `46` | `10 / 10` | `0` | `0` |
| `1440x900` (`prefers-reduced-motion: reduce`) | `false` (`1440px`) | `11` | `46` | `10 / 10` | `0` | `0` |

- **Sticky Sidebar Behavior (`1440x900`):** `.menu-sidebar` starts at `top: 279.94px`, pins at `top: 94px` mid-section, and releases cleanly at the bottom of `section.s-names` (`top: -8.88px` near section end).
- **Desktop Section Height:** `1801.28px` at `1440x900`.

## Captured Screenshots

- Desktop Full Section (`1440x900`): [phase9_desktop_1440_full.png](file:///C:/Users/Martin/.gemini/antigravity/brain/b10879d9-2294-43a3-8d91-a40085e727eb/phase9_desktop_1440_full.png)
- Mobile First Fold (`390x844`): [phase9_mobile_390_fold.png](file:///C:/Users/Martin/.gemini/antigravity/brain/b10879d9-2294-43a3-8d91-a40085e727eb/phase9_mobile_390_fold.png)
- Mobile Full Section (`390x844`): [phase9_mobile_390_full.png](file:///C:/Users/Martin/.gemini/antigravity/brain/b10879d9-2294-43a3-8d91-a40085e727eb/phase9_mobile_390_full.png)
- Mobile Small Fold (`360x800`): [phase9_mobile_360_fold.png](file:///C:/Users/Martin/.gemini/antigravity/brain/b10879d9-2294-43a3-8d91-a40085e727eb/phase9_mobile_360_fold.png)
