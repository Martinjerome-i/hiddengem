# Hidden Gem Cafe — Phase 5 Implementation Report

> **Scope:** Implemented the approved 4 transparent food visual cutouts and `gsap.matchMedia()` animation storyboard inside `section.s-names`, keeping `site/` and root copies synchronized. No unrelated sections, global design tokens, or external libraries were added or modified.

---

## 1. Modified & Added Files

### Modified Files (Identical SHA-256 Hashes Verified Between `site/` and Root)
1. [`site/index.html`](file:///d:/GitHub/hiddengem/site/index.html#L601-L760) & [`index.html`](file:///d:/GitHub/hiddengem/index.html#L601-L760) — Replaced placeholder SVGs and wired the 4 `[data-menu-visual]` `<img>` cutouts inside `section.s-names` (preserving all 11 categories, 46 items, exact prices, `Parcel` and `Preparation Time` notes, `.s-names__cta`, and `.s-amigos.edge-wave`).
2. [`site/wp-content/themes/emg-topas/assets/css/main.css`](file:///d:/GitHub/hiddengem/site/wp-content/themes/emg-topas/assets/css/main.css#L1124-L1178) & [`wp-content/themes/emg-topas/assets/css/main.css`](file:///d:/GitHub/hiddengem/wp-content/themes/emg-topas/assets/css/main.css#L1124-L1178) — Added `.cat-top`, `.menu-visual*`, `.menu-steam`, and `@media (max-width: 760px)` responsive visual sizing.
3. [`site/wp-content/themes/emg-topas/assets/js/modules/sections.js`](file:///d:/GitHub/hiddengem/site/wp-content/themes/emg-topas/assets/js/modules/sections.js#L286-L378) & [`wp-content/themes/emg-topas/assets/js/modules/sections.js`](file:///d:/GitHub/hiddengem/wp-content/themes/emg-topas/assets/js/modules/sections.js#L286-L378) — Implemented the `gsap.matchMedia()` storyboard under `/* ---------- 06 Menu (s-names) ---------- */`.

### Added Transparent WebP Assets (Both `site/` and Root `assets/img/menu/`)
| File | Dimensions | Size | Placement |
| --- | --- | ---: | --- |
| `menu-snacks.webp` | `394 × 640` | `60.1 KB` | Bottom-right of `01 Snacks / 03 Buns` cream sheet |
| `menu-milkshake.webp` | `239 × 640` | `28.1 KB` | Bottom-right of `05 Milkshakes` open Rouge column |
| `menu-momos.webp` | `640 × 638` | `80.7 KB` | Top-right of `06 Momos (Steam / Fried)` cream sheet |
| `menu-brownie.webp` | `640 × 449` | `48.7 KB` | Bottom-right of `09 Brownie` tilted cream sheet |

---

## 2. Animation Details (`sections.js`)

- **Shared:** `.menu-index a` stagger (`y: 16, opacity: 0, stagger: 0.03, once: true`) and `.s-names__cta` reveal (`y: 28, opacity: 0, ease: 'expo.out', once: true`).
- **Desktop (`(min-width: 761px)`):**
  - `.cat-head` (`y: 16`) & `.menu-item` (`y: 10, stagger: 0.03`) subtle vertical settles (`once: true`)—keeping text readable even if a trigger is skipped.
  - `menu-snacks`: `y: 28 → 0, rotate: 5 → -2` entrance + `yPercent: -3 → 4` scrub parallax.
  - `menu-milkshake`: `y: 32 → 0` entrance + `yPercent: 4 → -4` scrub parallax.
  - `menu-momos`: `scale: 0.92 → 1` entrance + subtle CSS `.menu-steam` wisps (disabled under `.reduced`).
  - `menu-brownie`: `rotate: -8 → -2, scale: 0.94 → 1` settle.
- **Mobile (`(max-width: 760px)`):** Whole-category `y: 14` (`0.45s`) and visual `y: 12` (`0.5s`) reveals with zero scrub parallax.
- **Reduced Motion:** `app.js` bypasses `initSections()` under `prefers-reduced-motion: reduce`, leaving all content and visuals immediately visible (`opacity: 1`).

---

## 3. Screenshots

- **Desktop Full Section (`1440px`):** [phase5_desktop_1440_full.png](file:///C:/Users/Martin/.gemini/antigravity/brain/b10879d9-2294-43a3-8d91-a40085e727eb/phase5_desktop_1440_full.png)
- **Desktop First Fold (`1440 × 900`):** [phase5_desktop_1440_fold.png](file:///C:/Users/Martin/.gemini/antigravity/brain/b10879d9-2294-43a3-8d91-a40085e727eb/phase5_desktop_1440_fold.png)
- **Mobile Full Section (`390px`):** [phase5_mobile_390_full.png](file:///C:/Users/Martin/.gemini/antigravity/brain/b10879d9-2294-43a3-8d91-a40085e727eb/phase5_mobile_390_full.png)
- **Mobile View (`390 × 844`):** [phase5_mobile_390_fold.png](file:///C:/Users/Martin/.gemini/antigravity/brain/b10879d9-2294-43a3-8d91-a40085e727eb/phase5_mobile_390_fold.png)

---

## 4. Multi-Viewport Validation Results

Tested via Playwright against `http://127.0.0.1:8081`:

| Viewport / Mode | Categories / Items | All 4 Images Loaded | Horizontal Overflow | Visual-Text Overlap | Console / JS Errors |
| --- | --- | --- | --- | --- | --- |
| `1440 × 900` (Desktop) | `11` / `46` | `True` | `False` | `0` | `0` |
| `1366 × 768` (Desktop) | `11` / `46` | `True` | `False` | `0` | `0` |
| `390 × 844` (Mobile) | `11` / `46` | `True` | `False` | `0` | `0` |
| `360 × 800` (Mobile) | `11` / `46` | `True` | `False` | `0` | `0` |
| `1440 × 900` (`reduced`) | `11` / `46` | `True` | `False` | `0` | `0` |
