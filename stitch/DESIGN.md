---
name: Köz & Maye Studio System
colors:
  surface: '#fbf9f4'
  surface-dim: '#dbdad5'
  surface-bright: '#fbf9f4'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f5f3ee'
  surface-container: '#f0eee9'
  surface-container-high: '#eae8e3'
  surface-container-highest: '#e4e2dd'
  on-surface: '#1b1c19'
  on-surface-variant: '#54433f'
  inverse-surface: '#30312e'
  inverse-on-surface: '#f2f1ec'
  outline: '#87726e'
  outline-variant: '#dac1bc'
  surface-tint: '#944936'
  primary: '#702e1d'
  on-primary: '#ffffff'
  primary-container: '#8e4432'
  on-primary-container: '#ffc3b5'
  inverse-primary: '#ffb4a3'
  secondary: '#5f5e5e'
  on-secondary: '#ffffff'
  secondary-container: '#e4e2e1'
  on-secondary-container: '#656464'
  tertiary: '#3b462c'
  on-tertiary: '#ffffff'
  tertiary-container: '#525e42'
  on-tertiary-container: '#c9d7b3'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffdad2'
  primary-fixed-dim: '#ffb4a3'
  on-primary-fixed: '#3c0700'
  on-primary-fixed-variant: '#763221'
  secondary-fixed: '#e4e2e1'
  secondary-fixed-dim: '#c8c6c5'
  on-secondary-fixed: '#1b1c1c'
  on-secondary-fixed-variant: '#474747'
  tertiary-fixed: '#dae7c3'
  tertiary-fixed-dim: '#becba9'
  on-tertiary-fixed: '#151e08'
  on-tertiary-fixed-variant: '#3f4a30'
  background: '#fbf9f4'
  on-background: '#1b1c19'
  surface-variant: '#e4e2dd'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
  headline-md:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  headline-sm:
    fontFamily: Playfair Display
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Hanken Grotesk
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Hanken Grotesk
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-md:
    fontFamily: Hanken Grotesk
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
    letterSpacing: 0.05em
  label-sm:
    fontFamily: Hanken Grotesk
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 40px
  xxl: 80px
  container-max: 1440px
  gutter: 24px
---

## Brand & Style

The design system is built for a high-end catering and bakery studio, blending the warmth of artisanal craft with the precision of a professional workshop. The brand personality is "The Sophisticated Maker"—authoritative and meticulous, yet deeply rooted in organic textures and heat-driven processes (wood-fire, steam, earth).

The design style is **Minimalist-Tactile**. It utilizes heavy whitespace to evoke a premium editorial feel, punctuated by sharp, precise UI elements. It avoids generic SaaS aesthetics in favor of a "Studio" interface: thin borders, rich tonal backgrounds, and high-contrast typography that mirrors a printed menu or a culinary blueprint. The goal is to make the user feel like they are curated, not just managed.

## Colors

The palette is inspired by the elements of the kitchen: earth, fire, and organic produce.

*   **Primary (Terracotta - #8E4432):** Represents the "Köz" (embers). Used for primary actions, key brand moments, and accents that require warmth.
*   **Secondary (Deep Charcoal - #2C2C2C):** Represents the precision of the studio and the cast iron of the kitchen. Used for primary typography and structural UI elements.
*   **Tertiary (Olive - #5F6B4E):** Represents "Maye" (fluidity/nature). Used for status indicators, success states, and secondary botanical accents.
*   **Neutral (Cream - #F9F7F2):** The "Paper" base. This off-white provides a warmer, more premium feel than pure white, reducing eye strain in professional workflows.

Surface variations include a "Dusty Clay" (#E8E2D9) for subtle container backgrounds and "Charcoal Muted" (#4A4A4A) for secondary text.

## Typography

This design system uses a high-contrast typographic pairing to balance editorial beauty with functional clarity.

*   **Headlines (Playfair Display):** A sophisticated serif that brings a sense of heritage and luxury. It should be used for page titles, section headers, and high-level product names.
*   **Body & UI (Hanken Grotesk):** A contemporary sans-serif with a sharp, clean geometry. It provides the "technical" feel needed for operational views, order lists, and ingredient data.

All labels should utilize slightly increased letter-spacing and, where appropriate, uppercase styling to differentiate UI actions from narrative content.

## Layout & Spacing

The layout philosophy follows a **Hybrid Grid** model. 

1.  **Public/Brand Views:** Use "Heroic Spacing" (XL and XXL units) to create an editorial feel. Content should be centered with generous margins (80px+) to allow the photography and typography to breathe.
2.  **Operational/Studio Views:** Shift to a dense 12-column fluid grid. Use MD (16px) for internal component padding and LG (24px) for gutters between modules. 

The vertical rhythm is strictly 4px-based. Breakpoints occur at 768px (Tablet) and 1200px (Desktop). On mobile, the 80px XXL margins collapse to 24px, and typography scales down to maintain legibility without excessive scrolling.

## Elevation & Depth

This design system eschews heavy drop shadows in favor of **Tonal Layering** and **Low-Contrast Outlines**.

*   **Surface Depth:** Depth is created by stacking elements of slightly different neutral tones. A "Level 1" card uses the Cream base, while the "Level 0" background uses a slightly darker Ivory.
*   **Outlines:** Instead of shadows, use 1px borders in a muted version of the Charcoal (#E2E2E2) to define boundaries.
*   **Interactive Elevation:** Only when an element is "Active" or "Hovered" should a subtle, ambient shadow be applied. The shadow should be tinted with the Primary Terracotta (e.g., 8% opacity of #8E4432) to maintain the warm, organic feel.
*   **Glassmorphism:** Use sparingly for navigation overlays or modal backdrops (20px blur, 70% opacity of the Cream neutral) to maintain a sense of the "Studio" space behind the current task.

## Shapes

The shape language is **Soft yet Structured**.

*   **Standard Elements (Inputs, Buttons):** Use a 0.25rem (4px) radius. This provides a subtle "human" touch while maintaining the professional, architectural feel of the studio.
*   **Large Containers (Cards, Modals):** Use a 0.75rem (12px) radius for larger surfaces to soften the overall interface.
*   **Product Photography:** Images should always feature slightly rounded corners to avoid the harshness of a digital-first product and lean into the "boutique" aesthetic.

## Components

*   **Buttons:**
    *   *Primary:* Solid Terracotta background, Cream text, 4px radius. 
    *   *Secondary:* Charcoal 1px border, Charcoal text, transparent background.
    *   *Text:* No border or background, bold Hanken Grotesk with 0.05em tracking.
*   **Cards:** Use the Cream neutral background with a 1px "Dusty Clay" border. Title should be in Playfair Display (Headline SM), while metadata is in Hanken Grotesk (Label SM).
*   **Input Fields:** Minimalist design with only a bottom border (1px Charcoal) and a subtle Cream-to-Ivory background fill on focus. Labels are always positioned above the input in Hanken Grotesk Medium.
*   **Chips/Tags:** Used for dietary labels (e.g., "Vegan", "Gluten-Free") or order status. Use a Tertiary Olive background at 10% opacity with solid Olive text.
*   **Lists:** Operational lists use high-density rows (48px height) with 1px hairline separators. Use monospaced numbers for quantities to ensure vertical alignment in order summaries.
*   **Modals:** Centered, with a wide "Studio" blur background. Header must use Playfair Display to maintain brand authority during critical interactions.