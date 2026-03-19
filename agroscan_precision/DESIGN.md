# Design System Document: Agricultural Intelligence & Industrial Precision

## 1. Overview & Creative North Star: "The Digital Agronomist"
This design system moves away from the sterile, "bootstrap" look of typical industrial software. Our Creative North Star is **The Digital Agronomist**—a synthesis of raw, earthy textures (Gaplek/Cassava) and high-precision laboratory technology. 

We reject the rigid, boxed-in layouts of the past. Instead, we utilize **Tonal Layering** and **Intentional Asymmetry**. By utilizing deep forest greens (`primary`) and organic browns (`secondary`) against an expansive, airy background (`surface`), we create a workspace that feels authoritative yet breathable. The interface should feel like a high-end editorial spread: bold typography, generous white space, and components that "float" rather than sit trapped behind borders.

---

## 2. Colors & Surface Philosophy
The palette is rooted in the earth but energized by technology. 

### The "No-Line" Rule
**Strict Mandate:** Designers are prohibited from using 1px solid borders to define sections. Layout boundaries must be achieved through:
1.  **Background Shifts:** Transitioning from `surface` to `surface-container-low`.
2.  **Tonal Transitions:** Using `surface-variant` to anchor a sidebar against a `surface-bright` main stage.
3.  **Negative Space:** Using the Spacing Scale (e.g., `spacing-12` or `16`) to create a cognitive break between content blocks.

### Surface Hierarchy & Nesting
Treat the UI as physical layers of premium paper and frosted glass.
*   **Base Layer:** `surface` (#fafaf5) – The expansive "canvas."
*   **Content Blocks:** `surface-container-low` (#f4f4ef) – Used for primary content regions.
*   **Interactive Cards:** `surface-container-lowest` (#ffffff) – Placed inside containers to create a "lifted" feel without shadows.

### The "Glass & Gradient" Rule
To bridge the gap between "Industrial" and "Modern Tech," use **Glassmorphism** for floating overlays (e.g., detection modals). Apply `surface-container` at 80% opacity with a `20px` backdrop-blur. 
*   **Signature Texture:** Main CTAs (Detection) should use a subtle linear gradient from `primary` (#17361d) to `primary-container` (#2e4d32) at a 135-degree angle to provide depth.

---

## 3. Typography: Editorial Authority
We pair the geometric precision of **Manrope** for high-level data with the hyper-legibility of **Inter** for analytical work.

*   **Display & Headlines (Manrope):** Large scales (e.g., `display-lg` at 3.5rem) should be used for quality percentages or system status. The wide aperture of Manrope conveys modern industrial confidence.
*   **Body & Labels (Inter):** All functional data, model descriptions, and table entries use Inter. It is the "workhorse" that ensures accessibility in high-glare industrial environments.
*   **The Contrast Rule:** Use `on-surface-variant` (#424841) for secondary descriptions to ensure the `on-surface` (#1a1c19) headlines truly command attention.

---

## 4. Elevation & Depth: Tonal Layering
Traditional shadows are too "software-generic." We use light to define importance.

*   **The Layering Principle:** Instead of a shadow, place a `surface-container-lowest` card on a `surface-container` background. The shift in hex code creates a sophisticated, "quiet" elevation.
*   **Ambient Shadows:** If an element must float (e.g., a dropdown), use a "Soft Ambient" shadow: `y-8, blur-24, color: primary (opacity 4%)`. This feels like natural sunlight, not a digital effect.
*   **The "Ghost Border" Fallback:** If high-contrast accessibility is required, use the `outline-variant` token at **15% opacity**. It should be felt, not seen.

---

## 5. Components & Industrial Patterns

### Detection Buttons (The Vibrant Accent)
The "Start Detection" action is the system's heartbeat. 
*   **Style:** Use `tertiary` (#2e3300) with `on-tertiary-fixed` (#1a1d00) text. 
*   **Interaction:** On hover, shift to `tertiary-fixed` (#dded49) for a high-vis tech glow.

### File Upload (The "Lab" Area)
*   **Styling:** Forgo dashed lines. Use a large `surface-container-high` area with a `0.75rem (xl)` corner radius. 
*   **Micro-copy:** Use `headline-sm` for "Drop Gaplek Samples Here" to give the action weight.

### Model Selection (Radio Groups)
*   **Custom Style:** Abandon the standard circle. Use "Tile Selectors." Each model is a card (`surface-container-low`). When selected, the background shifts to `primary-fixed` (#c7ecc7) with a `primary` "Ghost Border."

### Data Tables & Results
*   **Rule:** **No vertical or horizontal lines.** 
*   **Structure:** Use `spacing-4` for row padding. Alternate row backgrounds are forbidden; instead, use a subtle hover state (`surface-container-highest`) to highlight the active row.
*   **Quality Indicators:** Use `tertiary-fixed-dim` for "Standard Quality" and `error` for "Contaminated."

### Gaplek Quality Cards
*   **Composition:** Image on top (full bleed to the container edges), data points below. Use `surface-container-lowest` as the card base to make it "pop" against the `surface` background.

---

## 6. Do’s and Don’ts

### Do:
*   **Do** use extreme typographic contrast (e.g., a `display-sm` number next to a `label-sm` unit).
*   **Do** allow elements to overlap slightly (e.g., a status chip overlapping a photo edge) to create an artisanal, non-grid feel.
*   **Do** use `primary-container` for successful detection states to maintain the earthy, deep-green aesthetic.

### Don’t:
*   **Don't** use pure black (#000000). Always use `on-surface` (#1a1c19) to maintain a natural, organic tone.
*   **Don't** use standard "Success Green" (#22c55e). Stick to the system’s `tertiary` lime-earth tones for a custom, branded feel.
*   **Don't** use sharp 0px corners. Use the `md` (0.375rem) or `lg` (0.5rem) scale to mimic the rounded, organic nature of agricultural products.