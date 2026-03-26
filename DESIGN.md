# Design System Strategy: The Culinary Editorial

## 1. Overview & Creative North Star
The "Creative North Star" for this design system is **"The Digital Garden Table."** 

We are moving away from the "industrial" feel of traditional school systems and toward a high-end, editorial experience that feels like a modern farm-to-table magazine. The system rejects the rigid, boxy constraints of standard web grids in favor of **Organic Asymmetry**. By utilizing overlapping food imagery, varied container heights, and a sophisticated typographic scale, we create a digital environment that feels healthy, energetic, and premium. The goal is to make a school cafeteria feel like an intentional culinary destination.

## 2. Colors & Surface Philosophy
The palette is rooted in appetite-stimulating warmth (`primary`: #8c4a00) and garden-fresh vitality (`secondary`: #006b1b).

*   **The "No-Line" Rule:** Under no circumstances should 1px solid borders be used to define sections. Layout boundaries must be established through tonal shifts. For example, a `surface-container-low` (#f0f1ee) card should sit on a `surface` (#f6f7f3) background.
*   **Surface Hierarchy & Nesting:** Treat the UI as physical layers of fine paper. 
    *   **Level 0 (Base):** `surface` (#f6f7f3)
    *   **Level 1 (Sections):** `surface-container-low` (#f0f1ee)
    *   **Level 2 (Active Cards):** `surface-container-lowest` (#ffffff) for maximum "pop" and cleanliness.
*   **The Glass & Gradient Rule:** For navigation bars or floating "Daily Special" cards, use Glassmorphism. Apply `surface` with 80% opacity and a `20px` backdrop-blur. To add "soul," use subtle linear gradients for CTAs, transitioning from `primary` (#8c4a00) to `primary_container` (#f68f2b) at a 135-degree angle.

## 3. Typography
We use a dual-typeface system to balance authority with approachability.

*   **Display & Headlines (Plus Jakarta Sans):** This is our "Editorial" voice. Use `display-lg` (3.5rem) for hero sections with tight letter-spacing (-0.02em) to create a bold, modern impact. It feels organized and high-end.
*   **Body & Titles (Be Vietnam Pro):** This typeface provides a technical yet friendly clarity. Use `title-lg` (1.375rem) for menu item names to ensure they feel appetizing and legible.
*   **The Hierarchy Goal:** Use `label-md` in all-caps with 0.05em tracking for category tags (e.g., "VEGAN," "GLUTEN-FREE") using the `tertiary` (#6c5a00) color to provide an energetic, organized "stamp" of quality.

## 4. Elevation & Depth
We eschew heavy drop shadows in favor of **Tonal Layering** and **Ambient Light**.

*   **The Layering Principle:** Depth is achieved by "stacking." A `surface-container-highest` element should be used for the most interactive pieces, like a "Cart" or "Meal Planner," creating a soft natural lift against the `surface`.
*   **Ambient Shadows:** If a floating element requires a shadow (like a "Back to Top" button), use a 24px blur with only 6% opacity. The shadow color must be a tint of `on-surface` (#2d2f2d), never pure black.
*   **The "Ghost Border" Fallback:** If accessibility requires a stroke (e.g., in high-contrast modes), use `outline-variant` (#acadab) at 15% opacity. It should feel like a suggestion of a border, not a fence.
*   **Roundedness Scale:** Embrace the `xl` (3rem) or `lg` (2rem) tokens for main content containers and imagery. This "softness" is essential to the "welcoming" requirement of the brief.

## 5. Components

### Buttons
*   **Primary:** High-energy. Background: Gradient from `primary` to `primary_container`. Text: `on_primary`. Shape: `full` (pill-shaped).
*   **Secondary:** Background: `secondary_container` (#91f78e). Text: `on_secondary_container` (#005e17). 
*   **Tertiary:** Ghost style. No background. Use `title-sm` typography with a `primary` color underline.

### Cards (Menu Items)
*   **Constraint:** No borders. No dividers.
*   **Styling:** Use `surface-container-lowest` (#ffffff). Apply `xl` (3rem) corner radius. Use the Spacing Scale `6` (2rem) for internal padding to give food photography room to "breathe."
*   **Interaction:** On hover, shift the background to `surface-container-high` (#e1e3df) and subtly scale the image.

### Input Fields
*   **Styling:** Use `surface-container-low` with a `md` (1.5rem) corner radius.
*   **Focus State:** Instead of a thick border, use a 2px glow of `primary_fixed` (#f68f2b) at 30% opacity.

### Nutritional Chips
*   **Styling:** Use `tertiary_container` (#ffd709) for high-energy callouts like "New" or "Hot." Use `secondary_fixed` (#91f78e) for "Healthy Choice" badges. Use `full` roundedness.

### The "Daily Tray" (Custom Component)
A horizontal scrolling list of the day's meals. Each item uses `spacing-8` (2.75rem) of margin to ensure the layout feels premium and uncrowded, moving away from "cafeteria line" clutter.

## 6. Do's and Don'ts

*   **DO** use "Negative Space" as a design element. Use `spacing-16` (5.5rem) between major sections to emphasize an "organized" feel.
*   **DO** overlap high-quality food photography across container boundaries. A salad bowl should "break" the edge of a card to create 3D depth.
*   **DON'T** use `error` (#b02500) for anything other than critical alerts. We want the palette to stay "appetizing"; red can be misread as "danger" rather than "freshness."
*   **DON'T** use 100% black text. Always use `on_surface` (#2d2f2d) for a softer, more sophisticated editorial look.
*   **DO** ensure all high-quality food imagery has a subtle warm overlay or is shot in natural "golden hour" lighting to align with our `warm oranges` and `soft yellows`.