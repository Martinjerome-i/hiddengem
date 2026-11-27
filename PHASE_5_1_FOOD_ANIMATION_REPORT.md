# Hidden Gem Cafe — Phase 5.1 Food-Action Animation Report

> **Scope:** Upgraded `section.s-names` from entrance-only reveals to four coordinated, object-level food-action GSAP timelines (1.2s–1.7s each) with lightweight SVG overlay layers, using only GSAP 3.15, ScrollTrigger, Lenis, and `gsap.matchMedia()`. Both `site/` and root copies are synchronized (identical SHA-256 hashes verified).

---

## 1. Implemented Food-Action Timelines (`sections.js`)

**Source:** [`site/wp-content/themes/emg-topas/assets/js/modules/sections.js#L286-L426`](file:///d:/GitHub/hiddengem/site/wp-content/themes/emg-topas/assets/js/modules/sections.js#L286-L426)

### A. Snacks — French Fries Burst (`animateSnacks`)
- **Target:** `[data-menu-visual="snacks"]` (`menu-snacks.webp` + `.menu-fx--snacks` 4 SVG `.fx-fry` elements)
- **Trigger & Duration:** `ScrollTrigger` `start: 'top 88%'`, `once: true` | `~1.3s` desktop (`~0.85s` mobile)
- **Sequence:**
  1. `menu-snacks.webp` enters from below and settles (`y: 24 → 0`, `rotate: 5 → -2`, `0.5s`, `power3.out`).
  2. 4 staggered SVG fries emerge upward from the cup along curved paths (`y: 22 → -14`, `x: [-14, -4, 6, 14]`, `rotate: [-16, -5, 7, 16]`, `stagger: 0.08s`, `back.out(1.4)`), then settle gently back into the cup (`y: -2`, `opacity: 0`).
  3. **Desktop only:** gentle `yPercent: -3 → 4` scrub parallax.

### B. Milkshake — Pour, Fill & Float (`animateMilkshake`)
- **Target:** `[data-menu-visual="milkshake"]` (`menu-milkshake.webp` + `.menu-fx--milkshake` SVG clip-path liquid fill, straw, cream swirl, and glass sheen)
- **Trigger & Duration:** `ScrollTrigger` `start: 'top 88%'`, `once: true` | `~1.65s` desktop (`~1.05s` mobile)
- **Sequence:**
  1. Glass enters from above and settles with a soft 3px cushion bounce (`y: -24 → 0`, `0.45s`, `power2.out`).
  2. Clipped liquid fill rises smoothly from bottom to top (`scaleY: 0 → 1`, `0.5s`, `power2.inOut`) and blends into the photo.
  3. Striped straw enters at the rim with a small rotation (`y: -22 → 0`, `rotate: 10 → 0`, `0.35s`).
  4. Cream topping accent scales in softly (`scale: 0.65 → 1`, `0.3s`).
  5. **Desktop only:** diagonal highlight sheen sweeps upward along the glass (`y: 90 → -90`, `0.55s`) + gentle `yPercent: 4 → -4` scrub parallax.

### C. Momos — Steam & Preparation Lift (`animateMomos`)
- **Target:** `[data-menu-visual="momos"]` (`menu-momos.webp` + `.menu-fx--momos` 3 SVG `.fx-steam-path` wisps + `.fx-momo-lift`)
- **Trigger & Duration:** `ScrollTrigger` `start: 'top 88%'`, `once: true` | `~1.4s` desktop (`~0.9s` mobile)
- **Sequence:**
  1. Bamboo basket appears and settles (`scale: 0.92 → 1`, `y: 14 → 0`, `0.48s`).
  2. 3 independent SVG steam paths draw via `strokeDashoffset` and drift upward (`y: -12`, `stagger: 0.14s`).
  3. One momo lifts gently from the basket (`y: -12`, `rotate: -6`, `scale: 1.06`, `0.4s`) and settles smoothly back to its resting state (`0.45s`).

### D. Brownie — Chocolate Drizzle & Ice Cream (`animateBrownie`)
- **Target:** `[data-menu-visual="brownie"]` (`menu-brownie.webp` + `.menu-fx--brownie` `.fx-scoop`, 2 `.fx-drizzle` paths, `.fx-glint`)
- **Trigger & Duration:** `ScrollTrigger` `start: 'top 88%'`, `once: true` | `~1.6s` desktop (`~1.05s` mobile)
- **Sequence:**
  1. Brownie enters and settles (`rotate: -6 → -2`, `scale: 0.94 → 1`, `y: 16 → 0`, `0.5s`).
  2. Vanilla ice cream scoop highlight scales in softly (`scale: 0.7 → 1.04 → 1`).
  3. Two curved chocolate sauce SVG paths drizzle top-to-bottom via `strokeDashoffset` (`0.55s`, `stagger: 0.12s`, `power2.inOut`).
  4. Tiny glossy chocolate glint sweeps across (`x: -10 → 14`, `0.35s`) to complete the sequence.

---

## 2. Animated Previews & Screenshots

### Animated Food-Action GIFs (18 frames each, ~1.8s capture)
- **Snacks Burst:** [anim_snacks.gif](file:///C:/Users/Martin/.gemini/antigravity/brain/b10879d9-2294-43a3-8d91-a40085e727eb/anim_snacks.gif) (`34.0 KB`)
- **Milkshake Pour & Fill:** [anim_milkshake.gif](file:///C:/Users/Martin/.gemini/antigravity/brain/b10879d9-2294-43a3-8d91-a40085e727eb/anim_milkshake.gif) (`54.2 KB`)
- **Momos Steam & Lift:** [anim_momos.gif](file:///C:/Users/Martin/.gemini/antigravity/brain/b10879d9-2294-43a3-8d91-a40085e727eb/anim_momos.gif) (`28.8 KB`)
- **Brownie Drizzle & Glint:** [anim_brownie.gif](file:///C:/Users/Martin/.gemini/antigravity/brain/b10879d9-2294-43a3-8d91-a40085e727eb/anim_brownie.gif) (`132.1 KB`)

### Desktop & Mobile Full-Section Screenshots
- **Desktop (`1440px`):** [phase5_1_desktop_1440_full.png](file:///C:/Users/Martin/.gemini/antigravity/brain/b10879d9-2294-43a3-8d91-a40085e727eb/phase5_1_desktop_1440_full.png)
- **Mobile (`390px`):** [phase5_1_mobile_390_full.png](file:///C:/Users/Martin/.gemini/antigravity/brain/b10879d9-2294-43a3-8d91-a40085e727eb/phase5_1_mobile_390_full.png)

---

## 3. Desktop vs. Mobile & Reduced-Motion Behavior

- **Desktop (`>= 761px`):** Full food-action sequences (`1.3s–1.65s`), all 4 fries, milkshake glass sheen, and gentle `yPercent` scrub parallax on Snacks & Milkshake.
- **Mobile (`<= 760px`):** `0.65×` shorter durations and movement distances, 2 fries instead of 4, glass sheen and continuous scrub parallax disabled.
- **Reduced Motion (`prefers-reduced-motion: reduce` / `.reduced`):** `app.js` bypasses `initSections()`, `.reduced .menu-fx { display: none; }` hides overlay layers, and all 11 categories, 46 items, and 4 static WebP food visuals render immediately at `opacity: 1`.

---

## 4. Multi-Viewport Validation Results

| Viewport / Mode | Categories / Items | All 4 Images Loaded | Horizontal Overflow | Visual-Text Overlap | Console / JS Errors |
| --- | --- | --- | --- | --- | --- |
| `1440 × 900` (Desktop) | `11` / `46` | `True` | `False` | `0` | `0` |
| `1366 × 768` (Desktop) | `11` / `46` | `True` | `False` | `0` | `0` |
| `390 × 844` (Mobile) | `11` / `46` | `True` | `False` | `0` | `0` |
| `360 × 800` (Mobile) | `11` / `46` | `True` | `False` | `0` | `0` |
| `1440 × 900` (`reduced`) | `11` / `46` | `True` | `False` | `0` | `0` |
