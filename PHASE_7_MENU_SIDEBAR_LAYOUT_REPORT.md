# Hidden Gem Cafe — Phase 7: Sticky Category Sidebar + Alternating Image-Led Menu Report

> **Scope:** Redesigned `section.s-names` into an editorial image-led restaurant menu with a sticky left category sidebar (`~10.5%` desktop width, horizontal sticky bar on mobile) and alternating 42%/58% food photography + menu rows for all 11 categories and 46 verified items. Both `site/` and root copies are synchronized (identical SHA-256 hashes verified).

---

## 1. Files Modified & Assets Used

### Modified Files (Synchronized `site/` & Root)
1. [`site/index.html`](file:///d:/GitHub/hiddengem/site/index.html#L601-L756) & [`index.html`](file:///d:/GitHub/hiddengem/index.html#L601-L756) — Rebuilt `section.s-names` with `.menu-shell`, `.menu-sidebar` (`01`–`11`), and 11 `.menu-row` / `.menu-row--flip` alternating category blocks, preserving all 46 verified items, exact prices, `Momos` single ₹110 pricing, `Parcel` / `Preparation Time` notes, and `.s-names__cta`.
2. [`site/wp-content/themes/emg-topas/assets/css/main.css`](file:///d:/GitHub/hiddengem/site/wp-content/themes/emg-topas/assets/css/main.css#L1004-L1142) & [`wp-content/themes/emg-topas/assets/css/main.css`](file:///d:/GitHub/hiddengem/wp-content/themes/emg-topas/assets/css/main.css#L1004-L1142) — Implemented `.menu-shell`, `.menu-sidebar` (`position: sticky`), alternating `.menu-row` / `.menu-row--flip` grid areas, editorial media stage (`--creme-fond` / `--bordeaux` tint), and `@media (max-width: 760px)` horizontal sticky mobile nav + 1-column stack.
3. [`site/wp-content/themes/emg-topas/assets/js/modules/sections.js`](file:///d:/GitHub/hiddengem/site/wp-content/themes/emg-topas/assets/js/modules/sections.js#L286-L334) & [`wp-content/themes/emg-topas/assets/js/modules/sections.js`](file:///d:/GitHub/hiddengem/wp-content/themes/emg-topas/assets/js/modules/sections.js#L286-L334) — Implemented `IntersectionObserver` active-category tracking (`rootMargin: '-22% 0px -62% 0px'`) and restrained odd/even directional `gsap.matchMedia()` entrances (`0.72s` desktop / `0.52s` mobile, `power3.out`, `once: true`).

### Food Photography Assets (`assets/img/menu/`)
All 11 categories have dedicated, isolated transparent WebP studio food photography:
- Existing (4): `menu-snacks.webp` (`394×640`), `menu-milkshake.webp` (`239×640`), `menu-momos.webp` (`640×638`), `menu-brownie.webp` (`640×449`).
- Newly generated (7): `menu-pasta.webp` (`720×653`, `63.2 KB`), `menu-buns.webp` (`720×596`, `70.0 KB`), `menu-sandwich.webp` (`720×538`, `111.5 KB`), `menu-soda.webp` (`720×684`, `109.2 KB`), `menu-loaded-fries.webp` (`720×469`, `57.5 KB`), `menu-hot-beverages.webp` (`720×363`, `55.5 KB`), `menu-bun-pizza.webp` (`720×598`, `93.1 KB`).

---

## 2. Layout, Sticky Sidebar & Responsive Behavior

- **Desktop Sidebar Dimensions:** `clamp(128px, 10.5vw, 158px)` (`151 px` at `1440px`, `143 px` at `1366px`, ~10.5% width) beside a `1fr` (`~89.5%`) content area.
- **Sticky Constraint & Release:** Uses CSS `position: sticky; top: calc(var(--topbar-h) + 18px);` inside `.menu-shell` (with `overflow-x: clip` on `.s-names`). Measured mid-scroll (`sbTop: 94px`, `active: cat-05`) and at section end (`sbBottom: 343px <= shellBottom: 343px`, `released: True`), releasing naturally before `.menu-notes`, `.s-names__cta`, and `.s-amigos`.
- **Alternating Composition:** Odd categories (`01, 03, 05, 07, 09, 11`) place `.menu-row__media` (`42%`) on the left and `.menu-row__body` (`1fr`) on the right; even categories (`02, 04, 06, 08, 10`) flip via `.menu-row--flip` (`grid-template-areas: "body media"`).
- **Mobile (`<= 760px`):** `.menu-sidebar` converts into a horizontal scrollable sticky bar (`top: var(--topbar-h)`, `40px` touch height) inside `.menu-shell`, and all 11 rows stack cleanly (`media` above `body`, `max-height: 170px`).
- **Accessibility & Reduced Motion:** Semantic `<nav aria-label="Menu Categories">`, `aria-current="true"` on active link, keyboard `Enter` navigation verified (`cat7_top=96px` desktop / `136px` mobile), meaningful `alt` attributes, and `prefers-reduced-motion: reduce` skips `initSections()` so all content renders immediately at `opacity: 1`.

---

## 3. Screenshots & Validation Results

### Captured Screenshots
- **Desktop Full (`1440px`):** [phase7_desktop_1440_full.png](file:///C:/Users/Martin/.gemini/antigravity/brain/b10879d9-2294-43a3-8d91-a40085e727eb/phase7_desktop_1440_full.png)
- **Desktop First Fold (`1440 × 900`):** [phase7_desktop_1440_fold.png](file:///C:/Users/Martin/.gemini/antigravity/brain/b10879d9-2294-43a3-8d91-a40085e727eb/phase7_desktop_1440_fold.png)
- **Desktop Sticky Sidebar Mid-Scroll:** [phase7_desktop_sticky.png](file:///C:/Users/Martin/.gemini/antigravity/brain/b10879d9-2294-43a3-8d91-a40085e727eb/phase7_desktop_sticky.png)
- **Desktop Sidebar Release at Section End:** [phase7_desktop_release.png](file:///C:/Users/Martin/.gemini/antigravity/brain/b10879d9-2294-43a3-8d91-a40085e727eb/phase7_desktop_release.png)
- **Mobile Full (`390px`):** [phase7_mobile_390_full.png](file:///C:/Users/Martin/.gemini/antigravity/brain/b10879d9-2294-43a3-8d91-a40085e727eb/phase7_mobile_390_full.png)
- **Mobile First Fold (`390 × 844`):** [phase7_mobile_390_fold.png](file:///C:/Users/Martin/.gemini/antigravity/brain/b10879d9-2294-43a3-8d91-a40085e727eb/phase7_mobile_390_fold.png)

### Multi-Viewport Validation (`http://127.0.0.1:8081`)
| Viewport / Mode | Sidebar Width | Categories / Items | All 11 Images Loaded | Horizontal Overflow | Keyboard `#cat-07` Top | Console Errors |
| --- | ---: | --- | --- | --- | ---: | ---: |
| `1440 × 900` (Desktop) | `151 px` | `11` / `46` | `True` | `False` | `96 px` | `0` |
| `1366 × 768` (Desktop) | `143 px` | `11` / `46` | `True` | `False` | `96 px` | `0` |
| `390 × 844` (Mobile) | `390 px` (horiz.) | `11` / `46` | `True` | `False` | `136 px` | `0` |
| `360 × 800` (Mobile) | `360 px` (horiz.) | `11` / `46` | `True` | `False` | `136 px` | `0` |
| `1440 × 900` (`reduced`) | `151 px` | `11` / `46` | `True` | `False` | — | `0` |
