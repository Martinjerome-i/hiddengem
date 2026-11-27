# Hidden Gem Cafe — `s-names` Section Inspection Report

> **Mode:** Inspection Only — No project files (`index.html`, CSS, JS, or assets) were modified.  
> **Dual-Directory Note:** Both root (`index.html`, `wp-content/...`) and `site/` (`site/index.html`, `site/wp-content/...`) exist with identical hashes for `index.html` and `main.css`. `run_server.py` serves `site/` on `http://localhost:8081`.

---

## 1. Verified Source-Code Findings

### 1.1 Exact HTML Structure & DOM Hierarchy
**Source:** [`site/index.html#L601-L649`](file:///d:/GitHub/hiddengem/site/index.html#L601-L649)

`section.s-names` is the **6th of 9 `<section>` elements** inside `<main id="contenu">` ([`site/index.html#L151-L898`](file:///d:/GitHub/hiddengem/site/index.html#L151-L898)):
- **Preceded by:** `section.s-gallery#photos` ([`L538-L600`](file:///d:/GitHub/hiddengem/site/index.html#L538-L600)) — cream (`--creme`) pinned horizontal card gallery ending with `.card--end` (`"Explore Our Menu"`).
- **Followed by:** `section.s-amigos.edge-wave#amigos` ([`L650-L687`](file:///d:/GitHub/hiddengem/site/index.html#L650-L687)) — cream (`--creme`) section whose `.edge-wave::before` pseudo-element creates an inverted scalloped wave overlapping the bottom edge of `.s-names`.

```text
<main id="contenu">
└── <section class="s-names" data-section="names">                          [L601-649]
    ├── <div class="s-names__intro">                                        [L602-605]
    │   ├── <p class="s-names__k">Crafted Fresh Daily.</p>                  [L603]
    │   └── <h2 class="s-names__title" data-split-chars="">                 [L604]
    │         Four categories,<br/>endless flavours :
    ├── <div class="s-names__rows">                                         [L606-647]
    │   ├── <div class="names-row" data-names-row="1">                      [L607-626]
    │   │   └── <div class="names-row__track">                              [L608-625]
    │   │       └── 16 × <span class="names-row__item"><img .../></span>    [L609-624]
    │   │           (8 unique `titres/le-*.webp` graphics, duplicated 2×)
    │   └── <div class="names-row" data-names-row="-1">                     [L627-646]
    │       └── <div class="names-row__track">                              [L628-645]
    │           └── 16 × <span class="names-row__item"><img .../></span>    [L629-644]
    │               (8 unique `titres/la-*.webp` graphics, duplicated 2×)
    └── <p class="s-names__cta">                                            [L648]
        ├── <span data-cursor-text="Visit Us">Come taste the joy!</span>
        └── <span class="s-names__fr">Discover delicious food, refreshing drinks and delightful treats at Hidden Gem Cafe.</span>
```

### 1.2 CSS Selectors, Tokens & Inherited Styles
**Source:** [`site/wp-content/themes/emg-topas/assets/css/main.css`](file:///d:/GitHub/hiddengem/site/wp-content/themes/emg-topas/assets/css/main.css)

- **Design Tokens (`:root`, L47–67):**
  - `--rouge: #B21236`, `--creme: #EFEFE3`, `--jaune: #FEB914`
  - `--f-title: "Archivo", "Arial Black", system-ui, sans-serif`
  - `--f-cond: "Barlow Condensed", "Arial Narrow", system-ui, sans-serif`
  - `--f-text: "Source Sans 3", Arial, system-ui, sans-serif`
  - `--gutter: clamp(16px, 4vw, 56px)`, `--wave: clamp(14px, 1.6vw, 26px)`
- **Global / Shared Rules:**
  - `body` (L84–95): `font-family: var(--f-text)`, `font-size: clamp(17px, 1.05vw + 10px, 21px)`, `line-height: 1.45`, `overflow-x: clip`.
  - `.s-names__title` (shared with other section titles, L138–147): `font-family: var(--f-title); font-stretch: 125%; font-weight: 800; text-transform: uppercase; letter-spacing: 0; line-height: .92;`
  - `.s-names__k` (shared with other kickers, L149–158): `font-family: var(--f-title); font-stretch: 125%; font-weight: 700; font-size: clamp(11px, .55vw + 8px, 15px); text-transform: uppercase; letter-spacing: 0;`
- **Section-Specific Rules (`L1004–1037`):**
  - `.s-names`: `position: relative; padding: clamp(90px, 12vw, 190px) 0; background: var(--rouge); color: var(--creme); overflow: hidden;`
  - `.s-names__intro`: `padding: 0 var(--gutter); margin-bottom: clamp(36px, 5vw, 80px);`
  - `.s-names__k`: `color: var(--jaune); margin-bottom: 12px;`
  - `.s-names__title`: `font-size: clamp(34px, 5vw, 90px);`
  - `.s-names__rows`: `display: grid; gap: clamp(18px, 2.4vw, 40px); transform: rotate(-4deg);`
  - `.names-row`: `overflow: hidden;`
  - `.names-row__track`: `display: flex; width: max-content; gap: clamp(30px, 4vw, 80px); will-change: transform;`
  - `.names-row__item`: `flex: none; height: clamp(54px, 8vw, 140px);`
  - `.names-row__item img`: `height: 100%; width: auto; max-width: none;`
  - Alternating opacity (L1019–1020): `.names-row:nth-child(2) .names-row__item:nth-child(odd) img { opacity: .55; }` and `.names-row:nth-child(1) .names-row__item:nth-child(even) img { opacity: .55; }`
  - `.s-names__cta` (L1021–1032): `margin-top: clamp(50px, 7vw, 110px); padding: 0 var(--gutter); display: flex; flex-wrap: wrap; align-items: baseline; justify-content: flex-end; gap: 8px 22px; font: 800 clamp(40px, 7vw, 120px)/.9 var(--f-cond); text-transform: uppercase; color: var(--jaune);`
  - `.s-names__fr` (L1033–1037): `font: 600 clamp(16px, .6vw + 12px, 22px)/1.2 var(--f-text); text-transform: none; color: var(--creme);`
- **Media Queries:**
  - `@media (prefers-reduced-motion: reduce)` (L1692): `.marquee__track, .names-row__track { flex-wrap: wrap; width: auto; }`
  - `@media (max-width: 760px)` (L1729): `.names-row__item { height: 15vw; }`

### 1.3 JavaScript & Animation Behavior
- **Title Character Reveal (`[data-split-chars]`):** [`sections.js#L11-L33`](file:///d:/GitHub/hiddengem/site/wp-content/themes/emg-topas/assets/js/modules/sections.js#L11-L33) splits `.s-names__title` via GSAP `SplitText.create` (`type: 'lines,chars'`) and animates each character once at `start: 'top 85%'` (`yPercent: 115`, `rotation: 'random(-14, 14)'`, `ease: 'back.out(1.4)'`).
- **Dual Marquee (`[data-names-row]`):** [`sections.js#L144-L170`](file:///d:/GitHub/hiddengem/site/wp-content/themes/emg-topas/assets/js/modules/sections.js#L144-L170) runs `loop(m, Number(m.dataset.namesRow), 70)` at `70` px/s (`repeat: -1`). Row `1` translates left (`0 → -w`); Row `-1` translates right (`-w → 0`). Loop period `w` is measured as `kids[half].offsetLeft - kids[0].offsetLeft`, requiring exact `2×` duplication of items. Scroll velocity boosts `timeScale` up to `6×` and smoothly decays back to `1`.
- **Custom Cursor:** [`cursor.js#L24-L28`](file:///d:/GitHub/hiddengem/site/wp-content/themes/emg-topas/assets/js/modules/cursor.js#L24-L28) reads `data-cursor-text="Visit Us"` on `.s-names__cta span` on fine-pointer hover.
- **No Pinning / No 3D WebGL:** Unlike `.s-build` and `.s-gallery`, `.s-names` has no `ScrollTrigger` `pin: true` and no `[data-view]` WebGL canvas.

---

## 2. Verified Browser Observations

Captured via headless Chromium (Playwright) against `http://localhost:8081` after the `.intro` loader cleared and `lenis-stopped` was removed:

- **Desktop Screenshot (`1440 × 900`):** [s_names_desktop.png](file:///C:/Users/Martin/.gemini/antigravity/brain/b10879d9-2294-43a3-8d91-a40085e727eb/s_names_desktop.png)
- **Mobile Screenshot (`390 × 844`):** [s_names_mobile.png](file:///C:/Users/Martin/.gemini/antigravity/brain/b10879d9-2294-43a3-8d91-a40085e727eb/s_names_mobile.png)

### 2.1 Desktop (`1440 × 900`) Computed & Visual Observations
- **Dimensions & Spacing:** `1440px` wide × `1073px` tall (`padding: 172.8px 0px`), spanning slightly more than one `900px` viewport height; the `.s-names__fr` sub-line sits just below the fold when scrolled to the top of the section.
- **Typography & Colors:**
  - `.s-names__k`: `15px` `Archivo`, `rgb(254, 185, 20)` (`#FEB914`).
  - `.s-names__title`: `72px` `Archivo` (SplitText created `31` `.split-char` spans), `rgb(239, 239, 227)` (`#EFEFE3`), rendering cleanly in 2 lines.
  - `.s-names__cta`: `100.8px` `Barlow Condensed`, `rgb(254, 185, 20)`.
  - `.s-names__fr`: `20.64px` `Source Sans 3`, `rgb(239, 239, 227)`.
- **Marquee & Tilt:** `.s-names__rows` renders with `matrix(0.997564, -0.0697565, 0.0697565, 0.997564, 0, 0)` (`-4deg`), item height `115.188px`, and live horizontal GSAP transforms (`track1`: `translateX(-1094.89px)`, `track2`: `translateX(-2876.11px)`). Alternating items clearly show `1.0` vs `0.55` opacity.
- **Top Boundary:** Crisp horizontal transition from `.s-gallery` (`#EFEFE3`) to `.s-names` (`#B21236`).

### 2.2 Mobile (`390 × 844`) Computed & Visual Observations
- **Dimensions & Spacing:** `390px` wide × `636.375px` tall (`padding: 90px 0px`)—the entire section fits comfortably within a single mobile viewport, showing both the top `.s-gallery` edge and the bottom `.s-amigos` scalloped wave (`.edge-wave::before`) simultaneously.
- **Typography & Wrapping:**
  - `.s-names__k`: `11px`.
  - `.s-names__title`: `34px`, wrapping cleanly across 4 lines (`FOUR / CATEGORIES, / ENDLESS / FLAVOURS :`).
  - `.s-names__cta`: `40px` (`COME TASTE THE JOY!`, right-aligned) above `.s-names__fr` at `16px` (2 lines, left-aligned within the wrapped flex container).
- **Marquee:** Item height scales down to `58.5px` (`15vw`), still tilted `-4deg` with live horizontal transforms (`track1`: `-837.822px`, `track2`: `-1185.18px`).

---

## 3. Existing Marquee Behavior & Asset Relevance

1. **Are the existing marquee image assets relevant to the new menu?**
   **No.** Direct inspection of [`le-suisse.webp`](file:///d:/GitHub/hiddengem/site/wp-content/themes/emg-topas/assets/img/titres/le-suisse.webp), [`la-suissesse.webp`](file:///d:/GitHub/hiddengem/site/wp-content/themes/emg-topas/assets/img/titres/la-suissesse.webp), and the live browser screenshots confirms that all 16 unique `.webp` files in `titres/le-*.webp` and `titres/la-*.webp` are **leftover French pincho names from the original Tòpas template** (`LE BERGER`, `LE CHEF`, `LE DOUX`, `LE PÊCHEUR`, `LA SUDISTE`, `LA FORESTIÈRE`, `LA CHALUTIÈRE`, `LA SUISSESSE`). Only their HTML `alt` attributes were updated to Hidden Gem Cafe categories (`Fruit Stick Ice Cream`, `Smoothies & Cold Drinks`, `Sandwiches & Maggi`, `Signature Milkshakes`).
2. **Can both marquee rows be reused?**
   **Structurally yes, content-wise no.** The CSS/GSAP `.names-row` mechanism works smoothly on both desktop and mobile, but the French `.webp` images cannot be reused for Hidden Gem Cafe's menu. If a marquee is kept, the items must be replaced with real Hidden Gem Cafe category/item typography or new SVG/text spans.
3. **Should the marquee animations be retained, adapted, or removed?**
   - **Recommended: Adapt or Remove for the main menu body.** A `-4deg` tilted, fast-moving (`70` px/s, scroll-accelerated) marquee is great as a **decorative divider/header band**, but **unsuitable for reading menu items and prices** (users need static, scannable, clickable/readable cards or lists).
   - **Option A (Adapt):** Keep a single or dual text-based marquee (using `var(--f-cond)` / `var(--f-title)` text instead of French `.webp` images) as a compact visual banner above the structured menu grid.
   - **Option B (Remove):** Replace `.s-names__rows` directly with the structured multi-category menu layout while keeping `.s-names__intro` and `.s-names__cta`.
4. **Can the current CTA (`.s-names__cta`) be reused?**
   **Yes.** `.s-names__cta` (`Come taste the joy!` + `.s-names__fr`) uses pure HTML/CSS typography (`Barlow Condensed` + `Source Sans 3`), adapts cleanly from `1440px` to `390px`, and sits safely above the `.s-amigos` wave edge. It can be reused as the closing band of the menu section (optionally linking `#acces` or keeping `[data-cursor-text="Visit Us"]`).

---

## 4. Menu Reference Image Observations

> **Blocked — Reference Image Missing:** The Hidden Gem Cafe menu image mentioned in your prompt is **not present in the conversation payload** and **no menu image file exists in the local workspace** (`d:\GitHub\hiddengem`). Per your instruction, no substitute image was used.
>
> **Action Needed:** Please place the Hidden Gem Cafe menu image into the project workspace (for example, as `menu-reference.png` or `menu-reference.jpg` in `d:\GitHub\hiddengem\`) and let me know its filename so I can inspect its categories, item names, prices, visual hierarchy, typography, illustrations, and layout.

---

## 5. Future Implementation Recommendations & Feasibility

- **High Feasibility:** `section.s-names` is an unpinned, normal-flow section with no WebGL canvas, so expanding its vertical height for a full menu will not break `ScrollTrigger` pins in `.s-build` or `.s-gallery` (especially since [`app.js#L107,L118`](file:///d:/GitHub/hiddengem/site/wp-content/themes/emg-topas/assets/js/app.js#L107) calls `ScrollTrigger.refresh()`).
- **Retain:** `.s-names` color palette (`--rouge`, `--creme`, `--jaune`), `--gutter` spacing, `.s-names__intro` (`[data-split-chars]` reveal), and `.s-names__cta` footer strip.
- **Modify/Guard in Future Phase:**
  - Switch `.s-names { overflow: hidden; }` to `overflow-x: clip;` if sticky category headers or edge-overlapping card shadows are introduced.
  - Preserve bottom padding (`>= clamp(90px, 12vw, 190px)`) so `.s-amigos.edge-wave::before` (`calc(2 * var(--wave))`) never overlaps menu items.
  - Keep `site/` and root copies in sync if both continue to be maintained.
