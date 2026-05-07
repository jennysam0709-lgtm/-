---
name: Artisanal Pâtisserie
colors:
  surface: '#fff8f4'
  surface-dim: '#dfd9d5'
  surface-bright: '#fff8f4'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f9f2ee'
  surface-container: '#f3ede9'
  surface-container-high: '#eee7e3'
  surface-container-highest: '#e8e1dd'
  on-surface: '#1e1b19'
  on-surface-variant: '#504446'
  inverse-surface: '#33302d'
  inverse-on-surface: '#f6efeb'
  outline: '#827376'
  outline-variant: '#d4c2c4'
  surface-tint: '#7e525c'
  primary: '#7b5059'
  on-primary: '#ffffff'
  primary-container: '#966871'
  on-primary-container: '#fffbff'
  inverse-primary: '#f0b8c3'
  secondary: '#8b4c50'
  on-secondary: '#ffffff'
  secondary-container: '#ffafb1'
  on-secondary-container: '#7b3f42'
  tertiary: '#78543e'
  on-tertiary: '#ffffff'
  tertiary-container: '#946c55'
  on-tertiary-container: '#fffbff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffd9df'
  primary-fixed-dim: '#f0b8c3'
  on-primary-fixed: '#31111a'
  on-primary-fixed-variant: '#633b44'
  secondary-fixed: '#ffdada'
  secondary-fixed-dim: '#ffb3b5'
  on-secondary-fixed: '#380b10'
  on-secondary-fixed-variant: '#6f3539'
  tertiary-fixed: '#ffdbc9'
  tertiary-fixed-dim: '#edbca2'
  on-tertiary-fixed: '#2e1505'
  on-tertiary-fixed-variant: '#613f2b'
  background: '#fff8f4'
  on-background: '#1e1b19'
  surface-variant: '#e8e1dd'
typography:
  h1:
    fontFamily: Noto Serif
    fontSize: 48px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  h2:
    fontFamily: Noto Serif
    fontSize: 32px
    fontWeight: '500'
    lineHeight: '1.3'
  h3:
    fontFamily: Noto Serif
    fontSize: 24px
    fontWeight: '500'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: 0.05em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 40px
  container-margin: 32px
  gutter: 20px
---

## Brand & Style

The brand personality is rooted in the concept of "Handcrafted Elegance." This design system evokes a sense of quiet luxury, warmth, and whimsy, tailored for a sophisticated audience that appreciates the slow, intentional art of pastry making. The emotional response is one of comfort and invitation—like stepping into a boutique bakery at sunrise.

The design style is **Minimalist-Tactile**. It utilizes generous whitespace and a restricted, muted color palette to maintain a high-end editorial feel, while employing soft shadows and organic layering to hint at the physical textures of flour, cream, and paper.

## Colors

This design system uses a palette of desaturated, warm tones to create a cohesive artisanal aesthetic. 

- **Primary (Dusty Rose):** Used for key brand moments and active states.
- **Secondary (Creamy Blush):** Used for accents and soft highlights.
- **Tertiary (Warm Apricot):** Used sparingly for micro-interactions or warmth.
- **Surface (Off-White):** A creamy base (`#F8F1ED`) that prevents the sterile look of pure white.
- **Text (Warm Cocoa):** A deep, rich brown (`#4A3736`) replaces pure black to maintain softness while ensuring WCAG AA readability.

## Typography

The typography strategy balances the traditional authority of a serif with the modern clarity of a geometric sans-serif.

- **Headlines:** Noto Serif provides a "literary" and premium feel. It should be used for product titles and section headers. 
- **Body:** Plus Jakarta Sans offers a soft, slightly rounded character that complements the brand's friendliness without sacrificing professional legibility.
- **Letter Spacing:** Headlines should use slight negative tracking for a tighter, editorial look, while labels and small caps should be tracked out for a refined, spacious feel.

## Layout & Spacing

The design system employs a **Fixed Grid** model within a maximum container width of 1280px to ensure an intentional, gallery-like presentation. 

A 12-column layout is used for desktop, shifting to 4 columns for mobile. The spacing rhythm is strictly based on a 4px baseline. Large "air" gaps (40px+) are encouraged between major sections to emphasize the minimalist, high-end nature of the pâtisserie. Content should never feel crowded; margin areas serve as "breathing room" for the product photography.

## Elevation & Depth

Visual hierarchy is established through **Tonal Layers** and **Ambient Shadows**. Instead of traditional drop shadows, this design system uses:

- **Soft Diffused Shadows:** Shadows use the primary color tint (e.g., a dusty rose tint) with a 20% opacity, 20px blur, and 4px offset. This makes elements feel like they are floating on a soft surface.
- **Layered Surfaces:** Primary content sits on the off-white background, while secondary information or cards sit on a slightly lighter white surface to create a subtle "lift."
- **Glassmorphism Lite:** For navigation overlays, a very subtle backdrop blur (8px) with a semi-transparent creamy blush background mimics the look of frosted glass display cases.

## Shapes

The shape language is defined by organic, gentle curves that mirror the form of a puff pastry or a dollop of cream.

- **Standard Corners:** 8px for small components like inputs and buttons.
- **Large Components:** 16px for cards and containers.
- **Imagery:** Product photos should occasionally feature "squircle" masks or very large radii (24px) to emphasize the artisanal, non-industrial feel of the brand.

## Components

- **Buttons:** Use a "pill-lite" approach (8px-12px radius). Primary buttons are solid Dusty Rose with White text. Secondary buttons are Cocoa outlines with no fill.
- **Input Fields:** Soft Off-White backgrounds with a subtle 1px Cocoa border at 20% opacity. On focus, the border transitions to the Primary Dusty Rose.
- **Cards:** No borders; instead, use the ambient tinted shadows defined in Elevation. Cards should have generous internal padding (24px) to ensure a premium feel.
- **Chips:** Used for pastry categories (e.g., "Seasonal," "Gluten-Free"). These should have a secondary Creamy Blush background with Cocoa text and full-rounded ends.
- **Checkboxes/Radios:** Rounded forms only. Use the Primary color for checked states.
- **Specialty Component - 'Flavor Badge':** A small, circular decorative element with a Noto Serif initial, used to denote the key flavor profile (e.g., 'V' for Vanilla) atop product images.