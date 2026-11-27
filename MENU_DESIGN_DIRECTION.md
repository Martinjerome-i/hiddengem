# Hidden Gem Cafe — Menu Design Direction (`section.s-names`)

> **Phase:** 2.1 — Refined Design Proposal (11-Category Architecture + Visual Mockups)  
> **Strict Gate:** No HTML, CSS, JavaScript, or existing assets were modified.  
> **Reference Status:** `menu-reference.png` is **not yet present** in `d:\GitHub\hiddengem\`. All 11 category names from your Phase 2.1 brief are incorporated, while exact item names, variants, and prices remain `[PENDING menu-reference.png]` (zero fabricated items or prices).

---

## 1. Visual Mockups (Desktop `1440 × 900` & Mobile `390 × 844`)

Rendered using the site's actual self-hosted fonts (`Archivo`, `Barlow Condensed`, `Source Sans 3`), verified Charte V2 color tokens, and `.s-amigos.edge-wave` scalloped transition:

- **Desktop Full Section (`1440px`):** [menu_mockup_desktop_full.png](file:///C:/Users/Martin/.gemini/antigravity/brain/b10879d9-2294-43a3-8d91-a40085e727eb/menu_mockup_desktop_full.png)
- **Desktop Above-the-Fold (`1440 × 900`):** [menu_mockup_desktop_fold.png](file:///C:/Users/Martin/.gemini/antigravity/brain/b10879d9-2294-43a3-8d91-a40085e727eb/menu_mockup_desktop_fold.png)
- **Mobile Above-the-Fold (`390 × 844`):** [menu_mockup_mobile_fold.png](file:///C:/Users/Martin/.gemini/antigravity/brain/b10879d9-2294-43a3-8d91-a40085e727eb/menu_mockup_mobile_fold.png)
- **Mobile Full Section (`390px`):** [menu_mockup_mobile_full.png](file:///C:/Users/Martin/.gemini/antigravity/brain/b10879d9-2294-43a3-8d91-a40085e727eb/menu_mockup_mobile_full.png)

---

## 2. Existing Website Visual Identity Analysis

Grounded in [`S_NAMES_SECTION_INSPECTION_REPORT.md`](file:///d:/GitHub/hiddengem/S_NAMES_SECTION_INSPECTION_REPORT.md) and direct inspection of `section.s-gallery`, `section.s-names`, and `section.s-amigos`:

- **Art Direction:** Alternating full-bleed **Rouge (`#B21236`)** and **Creme (`#EFEFE3`)** sections with **Jaune (`#FEB914`)**, **Orange Rouge (`#F03812`)**, and **Bleu (`#2C9FA2`)** accents.
- **Typography:** `Archivo` (`800`, `125%` stretch, uppercase) for section titles; `Barlow Condensed` (`700`/`800`, uppercase) for numerals and impact CTAs; `Source Sans 3` (`400`/`600`/`700`) for readable body copy.
- **Signature Motifs:** Asymmetric proportions, subtle tilts (`-4deg` rows, `-6deg`/`4deg` polaroids & illustrations), `--radius: 22px` editorial frames, `--bordeaux` (`#7C1820`) line-art illustrations, and `.edge-wave::before` scalloped dividers.

---

## 3. Reference Menu Image Analysis (`menu-reference.png`)

- **Confirmed 11 Categories:** `01 Snacks`, `02 Pasta`, `03 Buns`, `04 Sandwich`, `05 Milkshakes`, `06 Momos (Steam / Fried)`, `07 Soda`, `08 Loaded Fries`, `09 Brownie`, `10 Hot Beverages`, `11 Bun Pizza`.
- **Pending Exact Content:** Because `menu-reference.png` is not yet in `d:\GitHub\hiddengem\`, exact item names, prices, and illustration subjects are marked `[PENDING menu-reference.png]` and will be populated verbatim once the image is placed in the workspace.

---

## 4. Proposed Menu Art Direction & Marquee Decision

- **Concept:** **"Editorial Cafe Broadsheet on Rouge"** — translating the reference poster's dark/yellow/cream contrast into `.s-names`'s native **`--rouge` (`#B21236`)** canvas, **`--creme-fond` (`#EDEAE0`) / `--creme` (`#EFEFE3`)** editorial sheets, **`--jaune` (`#FEB914`)** open-canvas headers, and **`--orange-rouge` (`#F03812`)** prices on cream.
- **Marquee Decision:**
  - **Removed:** The old French `titres/le-*.webp` and `la-*.webp` image marquee is retired from display.
  - **No Second Text Marquee by Default:** Avoids competing motion above a 11-category reading experience.
  - **Compact Numbered Category Index:** A restrained single-row (wrapping on mobile) anchor strip (`01 Snacks` … `11 Bun Pizza`) with `1px` subtle cream hairlines (`rgba(239,239,227,0.28)`) and `--jaune` numbers so it aids navigation without competing visually with the menu.

---

## 5. Proposed 11-Category Desktop Layout (`1440 × 900`)

Rather than 11 identical cards, the 11 categories are arranged across **4 asymmetric editorial movements** inside a 12-column CSS Grid (`gap: clamp(24px, 3.5vw, 52px)`):

1. **Movement I — Savoury Starters & Plates (`01`–`04`):**
   - **Left (7 cols, `--creme-fond` editorial sheet):** **`01 Snacks`** (2-column item sub-grid for high density + selective `--bordeaux` line-art illustration) above **`03 Buns`** separated by a dashed `--bordeaux` rule.
   - **Right (5 cols, open `--rouge` canvas):** **`02 Pasta`** stacked above **`04 Sandwich`** (`--jaune` headings and prices).
2. **Movement II — Cold Bar & Street Bites (`05`–`07`):**
   - **Left (5 cols, open `--rouge` with `--jaune` top rule):** **`05 Milkshakes`** (with optional `--bleu` `Chilled` pill + selective `--jaune` line-art illustration).
   - **Right (7 cols, `--creme` editorial sheet):** **`06 Momos (Steam / Fried)`** featuring a dedicated 3-column grid (`Item | Steam | Fried` tabular prices) above **`07 Soda`** (2-column sub-grid).
3. **Movement III — Indulgent Plates & Sweets (`08`–`09`):**
   - **Left (7 cols, open `--rouge` with `--jaune` top rule):** **`08 Loaded Fries`** (2-column sub-grid).
   - **Right (5 cols, `--creme-fond` sheet with subtle `-1deg` editorial tilt):** **`09 Brownie`** (echoing `.s-def` "The Brownie Corner").
4. **Movement IV — Warm Cups & Signatures (`10`–`11`):**
   - **Left (6 cols, `--creme` sheet):** **`10 Hot Beverages`**.
   - **Right (6 cols, open `--rouge` with `--jaune` top rule):** **`11 Bun Pizza`**.

---

## 6. Proposed Mobile Layout (`390 × 844`)

- **Reorganized Vertical Flow (not merely scaled down):**
  - 12-column bands collapse cleanly to 1 column; 2-column item sub-grids (`01 Snacks`, `07 Soda`, `08 Loaded Fries`) collapse to 1 column so item names never wrap awkwardly.
  - `-1deg` desktop tilt on `09 Brownie` resets to `0deg` for crisp mobile alignment.
  - Category index pills expand to `min-height: 44px` touch targets and wrap naturally.
  - `06 Momos` retains its aligned `Steam | Fried` two-price column layout (`grid-template-columns: 1fr auto auto`) so dual prices stay scannable on `390px` screens.
  - Minimum `16px–17px` `Source Sans 3` item names and `18px–22px` `Barlow Condensed` tabular prices.

---

## 7. Typography, Color & Asset Strategy

- **Fonts:** Strictly `Archivo`, `Barlow Condensed`, and `Source Sans 3` (already self-hosted).
- **Colors:** `--rouge` (`#B21236`), `--creme` (`#EFEFE3`), `--creme-fond` (`#EDEAE0`), `--jaune` (`#FEB914`), `--orange-rouge` (`#F03812`), `--bleu` (`#2C9FA2`), `--bordeaux` (`#7C1820`).
- **Illustrations:** Selective line-art SVG/transparent `.webp` illustrations (1–3 accents total, e.g., Snacks, Milkshakes, Bun Pizza/Brownie) in `--bordeaux` on cream and `--jaune` on rouge—no repetitive icons on every row.

---

## 8. Animation & Section Transitions

- **Retained:** `[data-split-chars]` on `.s-names__title`, `[data-cursor-text="Visit Us"]` on `.s-names__cta`.
- **Added (Restrained):** Subtle `y: 24, opacity: 0` staggered reveal (`once: true`) per category movement; gentle `[data-parallax]` on selective illustrations; full `prefers-reduced-motion` / `.reduced` static fallback; no `pin: true`.
- **Transitions:**
  - **`s-gallery` → `s-names`:** Straight horizontal edge from `--creme` `.s-gallery` (ending on the circular `--rouge` `"Explore Our Menu"` card) directly into `--rouge` `s-names`.
  - **`s-names` → `s-amigos`:** Retained `.s-names__cta` above generous bottom padding (`clamp(90px, 12vw, 170px)`), cleanly framed by `.s-amigos.edge-wave::before`.

---

### Approval Gate
1. Please place **`menu-reference.png`** in `d:\GitHub\hiddengem\menu-reference.png` so I can populate all 11 categories with the exact item names and prices.
2. Confirm approval of this 11-category design direction and visual mockups before any HTML/CSS/JS implementation begins.
