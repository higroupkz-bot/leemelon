```markdown
# Design System Strategy: The Illuminated Academy

## 1. Overview & Creative North Star
This design system is built to transform a digital education platform into a high-end editorial experience. Moving away from the saturated "SaaS-template" look, this system embraces a Creative North Star we call **"The Illuminated Academy."**

The aesthetic centers on the concept of light and clarity. By utilizing a vibrant, high-energy blue against expansive, multi-layered white surfaces, we create an environment that feels intellectually stimulating yet professional. We break the rigid grid through intentional asymmetry—letting typography bleed across container boundaries and using overlapping imagery to create a sense of cinematic depth. This isn't just a school; it's a premium digital atelier for the next generation of creators.

---

## 2. Colors & Surface Philosophy
The palette is dominated by a high-contrast relationship between deep tech-blues and "paper-fresh" neutrals.

### Tonal Hierarchy
- **Primary (`#003bda`)**: Reserved for high-intent actions and brand signatures.
- **Primary Container (`#2b56fb`)**: Used for oversized decorative elements or "Hero" cards that need to command attention.
- **Surface & Background (`#fbf8ff`)**: The foundation of the layout. It should feel airy and unencumbered.

### The "No-Line" Rule
To maintain a high-end editorial feel, **1px solid borders are strictly prohibited for sectioning.** Structural boundaries must be defined through background color shifts.
- *Example:* A "Course Curriculum" section (`surface_container_low`) should sit directly on the main page (`surface`) without a divider. The subtle shift in tone creates a more sophisticated transition than a hard line.

### Surface Hierarchy & Nesting
Treat the UI as a series of physical layers.
- **Base Layer:** `surface`
- **Section Layer:** `surface_container_low`
- **Component Layer (Cards/Inputs):** `surface_container_lowest` (Pure white)
- **High-Emphasis Layer:** `surface_container_high`

### The "Glass & Gradient" Rule
For floating elements, such as navigation bars or mobile overlays, use Glassmorphism. Apply a backdrop-blur of 20px with a semi-transparent `surface_container_lowest` (opacity 80%). To provide "visual soul," use subtle linear gradients on CTAs, transitioning from `primary` to `primary_container` at a 135-degree angle.

---

## 3. Typography
We utilize a dual-typeface system to balance editorial authority with technical precision.

- **Display & Headlines (Manrope)**: This is our "Editorial" voice. Manrope’s geometric yet friendly curves should be used at large scales (`display-lg` to `headline-sm`) with tighter letter-spacing (-0.02em) to create a "bold" professional impact.
- **Titles & Body (Inter)**: This is our "Functional" voice. Inter provides maximum readability for educational content. 
- **The Contrast Rule**: Always pair a large Manrope headline with a much smaller Inter body tag. This "High-Low" scale is the hallmark of premium digital design.

---

## 4. Elevation & Depth
Depth in this design system is achieved through **Tonal Layering** rather than traditional drop shadows.

- **The Layering Principle**: Stack surface tokens to create lift. Place a `surface_container_lowest` card on top of a `surface_container_low` background. This creates a soft, "natural" elevation that feels integrated into the environment.
- **Ambient Shadows**: When a component must "float" (like a mentor profile card or a pricing pop-up), use an extra-diffused shadow: `box-shadow: 0 20px 40px rgba(26, 27, 36, 0.05)`. The shadow must be nearly invisible—a "suggestion" of light rather than a dark blur.
- **The "Ghost Border"**: For accessibility in form fields, use the `outline_variant` token at 15% opacity. It provides a guide without cluttering the visual field.

---

## 5. Components

### Primary Buttons
- **Style**: High-radius (`full` roundedness).
- **Color**: `primary` background with `on_primary` text.
- **Interaction**: On hover, transition to `primary_container`. No shadows; use a slight scale-up (1.02x) to indicate interactivity.

### Course Feature Cards
- **Structure**: Asymmetric layouts. Place a large `headline-sm` title at the top left and a high-quality videography still that "bleeds" off the right edge of the card.
- **Surface**: `surface_container_lowest`.

### Modules & Curriculum
- **Rule**: Forbid divider lines. Use `surface_container_low` for the parent container and `surface_container_lowest` for the active module item. Vertical spacing between modules should be generous (24px - 32px).

### Pricing Cards
- **Featured Card**: Use the `primary` color for the background with `on_primary` typography. This creates a "Power Block" that breaks the rhythm of the page.
- **Standard Card**: Use `surface_container_lowest` with a "Ghost Border."

### Mentor Profile
- **Imagery**: Use a "Squircle" mask (`xl` roundedness) for the mentor’s headshot.
- **Layout**: Overlap the mentor’s name (`title-lg`) across the edge of the photo to create a layered, "3D" editorial effect. Pair with a `label-md` badge in `tertiary_fixed` for their specialty.

---

## 6. Do's and Don'ts

### Do
- **Do** use massive amounts of white space (minimum 120px between major sections).
- **Do** use typography as a graphic element—don't be afraid of `display-lg` sizes.
- **Do** use high-quality, cinematic photography with cool (blue) color grading to match the `primary` brand color.

### Don't
- **Don't** use 1px solid black or dark grey borders.
- **Don't** use standard "Material Design" drop shadows. Stick to tonal shifts.
- **Don't** crowd content. If a module feels tight, double the padding.
- **Don't** use icons as primary navigation elements; prioritize clear, sophisticated typography.

---

*This design system is a living document intended to guide the creation of a premium, tech-forward educational platform. Every pixel should feel intentional, every space earned, and every interaction "illuminated."*```