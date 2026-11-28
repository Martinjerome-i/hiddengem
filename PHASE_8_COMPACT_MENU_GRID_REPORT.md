# Hidden Gem Cafe — Phase 8: Compact 3-Column Editorial Menu Grid Report

> **Scope:** Redesigned `section.s-names` into a compact 3-column editorial menu composition with light cream category blocks (`--creme-fond`), genuine transparent PNG food cutouts (zero image background cards), and the preserved sticky left category sidebar (`~10.5%` desktop / horizontal sticky bar on mobile). Both `site/` and root copies are synchronized (identical SHA-256 hashes verified).

---

## 1. Height Reduction & Grid Architecture

| Viewport | Phase 7 Height | Phase 8 Height | Reduction |
| --- | ---: | ---: | ---: |
| **Desktop (`1440 × 900`)** | `4779 px` | `2360 px` | **`-2419 px` (`-50.6%`)** |
| **Mobile (`390 × 844`)** | `5449 px` | `3752 px` | **`-1697 px` (`-31.1%`)** |

### 3-Column Editorial Compositions (Desktop `>= 1024px`)
- **Row 1 (Image Left):** `menu-snacks.png` | `01 Snacks` (4) | `02 Pasta` (3)
- **Row 2 (Image Center):** `03 Buns` (4) | `menu-sandwich.png` | `04 Sandwich` (6)
- **Row 3 (Image Right):** `05 Milkshakes` (10) | `06 Momos (Steam / Fried)` (4) + `menu-momos.png` | `menu-milkshake.png`
- **Row 4 (Image Left):** `menu-soda.png` | `07 Soda` (6) | `08 Loaded Fries` (2) + `09 Brownie` (3)
- **Row 5 (Image Right):** `10 Hot Beverages` (2) | `11 Bun Pizza` (2) | `menu-bun-pizza.png`

---

## 2. Genuine Transparent PNG Asset Verification

All 11 menu food assets in `assets/img/menu/` were verified via Pillow (`RGBA`, `corners_alpha=[0, 0, 0, 0]`) and converted/optimized as genuine transparent PNGs (`520px` max side, `object-fit: contain`, zero background cards):

| Asset | Dimensions | Corners Alpha | Size |
| --- | ---: | --- | ---: |
| `menu-snacks.png` | `320 × 520` | `[0, 0, 0, 0]` | `58.3 KB` |
| `menu-pasta.png` | `520 × 472` | `[0, 0, 0, 0]` | `63.3 KB` |
| `menu-buns.png` | `520 × 430` | `[0, 0, 0, 0]` | `67.0 KB` |
| `menu-sandwich.png` | `520 × 389` | `[0, 0, 0, 0]` | `95.7 KB` |
| `menu-milkshake.png` | `194 × 520` | `[0, 0, 0, 0]` | `26.4 KB` |
| `menu-momos.png` | `520 × 518` | `[0, 0, 0, 0]` | `86.9 KB` |
| `menu-soda.png` | `520 × 494` | `[0, 0, 0, 0]` | `95.8 KB` |
| `menu-loaded-fries.png` | `520 × 339` | `[0, 0, 0, 0]` | `52.1 KB` |
| `menu-brownie.png` | `520 × 365` | `[0, 0, 0, 0]` | `52.0 KB` |
| `menu-hot-beverages.png` | `520 × 262` | `[0, 0, 0, 0]` | `44.5 KB` |
| `menu-bun-pizza.png` | `520 × 432` | `[0, 0, 0, 0]` | `85.3 KB` |

---

## 3. Responsive, Sticky Sidebar & Animation Behavior

- **Desktop (`>= 1024px`):** `151 px` (`1440px`) / `143 px` (`1366px`) sticky left `.menu-sidebar` + 3-column `.menu-comp` grid.
- **Tablet (`761px–1023px`):** `128 px` sticky sidebar + 2-column `.menu-comp` grid (`grid-column: span 2` on hero cutouts).
- **Mobile (`<= 760px`):** Horizontal scrollable sticky `.menu-sidebar` at `top: var(--topbar-h)` + 1-column stack with `max-height: 145px` cutouts.
- **Animations (`sections.js`):** Restrained `.menu-card` (`y: 20 → 0`) and `.menu-cutout img` (`scale: 0.94 → 1`) entrances (`once: true`, `opacity: 0.25 → 1`), zero fake food physics, full `prefers-reduced-motion: reduce` fallback.

---

## 4. Modified Files

1. [`site/index.html`](file:///d:/GitHub/hiddengem/site/index.html#L601-L725) & [`index.html`](file:///d:/GitHub/hiddengem/index.html#L601-L725)
2. [`site/wp-content/themes/emg-topas/assets/css/main.css`](file:///d:/GitHub/hiddengem/site/wp-content/themes/emg-topas/assets/css/main.css#L1004-L1150) & [`wp-content/themes/emg-topas/assets/css/main.css`](file:///d:/GitHub/hiddengem/wp-content/themes/emg-topas/assets/css/main.css#L1004-L1150)
3. [`site/wp-content/themes/emg-topas/assets/js/modules/sections.js`](file:///d:/GitHub/hiddengem/site/wp-content/themes/emg-topas/assets/js/modules/sections.js#L286-L348) & [`wp-content/themes/emg-topas/assets/js/modules/sections.js`](file:///d:/GitHub/hiddengem/wp-content/themes/emg-topas/assets/js/modules/sections.js#L286-L348)

---

## 5. Screenshots & Multi-Viewport Validation

- **Desktop Full Menu (`1440px`):** [phase8_desktop_full.png](file:///C:/Users/Martin/.gemini/antigravity/brain/b10879d9-2294-43a3-8d91-a40085e727eb/phase8_desktop_full.png)
- **Desktop First Fold (`1440 × 900`):** [phase8_desktop_fold.png](file:///C:/Users/Martin/.gemini/antigravity/brain/b10879d9-2294-43a3-8d91-a40085e727eb/phase8_desktop_fold.png)
- **Desktop Middle Section (`1440 × 900`):** [phase8_desktop_mid.png](file:///C:/Users/Martin/.gemini/antigravity/brain/b10879d9-2294-43a3-8d91-a40085e727eb/phase8_desktop_mid.png)
- **Mobile First Fold (`390 × 844`):** [phase8_mobile_fold.png](file:///C:/Users/Martin/.gemini/antigravity/brain/b10879d9-2294-43a3-8d91-a40085e727eb/phase8_mobile_fold.png)
- **Mobile Full Menu (`390px`):** [phase8_mobile_full.png](file:///C:/Users/Martin/.gemini/antigravity/brain/b10879d9-2294-43a3-8d91-a40085e727eb/phase8_mobile_full.png)

| Viewport / Mode | Sidebar Width | Categories / Items | All Images OK & Transparent | Released at End | Overflow | Console Errors |
| --- | ---: | --- | --- | --- | --- | ---: |
| `1440 × 900` | `151 px` | `11` / `46` | `True` | `True` | `False` | `0` |
| `1366 × 768` | `143 px` | `11` / `46` | `True` | `True` | `False` | `0` |
| `1024 × 768` | `128 px` | `11` / `46` | `True` | `True` | `False` | `0` |
| `390 × 844` | `390 px` (horiz.) | `11` / `46` | `True` | `True` | `False` | `0` |
| `360 × 800` | `360 px` (horiz.) | `11` / `46` | `True` | `True` | `False` | `0` |
| `1440 × 900` (`reduced`) | `151 px` | `11` / `46` | `True` | `True` | `False` | `0` |
