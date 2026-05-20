---
name: Lumina Neural
colors:
  surface: '#f8f9fa'
  surface-dim: '#d9dadb'
  surface-bright: '#f8f9fa'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f4f5'
  surface-container: '#edeeef'
  surface-container-high: '#e7e8e9'
  surface-container-highest: '#e1e3e4'
  on-surface: '#191c1d'
  on-surface-variant: '#5b3f43'
  inverse-surface: '#2e3132'
  inverse-on-surface: '#f0f1f2'
  outline: '#8f6f73'
  outline-variant: '#e4bdc2'
  surface-tint: '#bc004b'
  primary: '#b80049'
  on-primary: '#ffffff'
  primary-container: '#e2165f'
  on-primary-container: '#fffbff'
  inverse-primary: '#ffb2be'
  secondary: '#006876'
  on-secondary: '#ffffff'
  secondary-container: '#58e6ff'
  on-secondary-container: '#006573'
  tertiary: '#9721ac'
  on-tertiary: '#ffffff'
  tertiary-container: '#b441c7'
  on-tertiary-container: '#fffbff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffd9de'
  primary-fixed-dim: '#ffb2be'
  on-primary-fixed: '#400014'
  on-primary-fixed-variant: '#900038'
  secondary-fixed: '#a1efff'
  secondary-fixed-dim: '#44d8f1'
  on-secondary-fixed: '#001f25'
  on-secondary-fixed-variant: '#004e59'
  tertiary-fixed: '#ffd6fe'
  tertiary-fixed-dim: '#f9abff'
  on-tertiary-fixed: '#35003f'
  on-tertiary-fixed-variant: '#7b008f'
  background: '#f8f9fa'
  on-background: '#191c1d'
  surface-variant: '#e1e3e4'
typography:
  headline-xl:
    fontFamily: Hanken Grotesk
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Hanken Grotesk
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Hanken Grotesk
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 36px
  headline-md:
    fontFamily: Hanken Grotesk
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-mono:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.05em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 8px
  xs: 4px
  sm: 12px
  md: 24px
  lg: 48px
  xl: 80px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 64px
---

## Brand & Style

This design system transitions the neural interface from a dark, clandestine aesthetic to a high-clarity, optimistic environment. The brand personality is "Enlightened Intelligence"—merging the complexity of neural computing with an approachable, light-filled interface. 

The design style is a hybrid of **Minimalism** and **Glassmorphism**. It utilizes a pure white foundation to symbolize clarity, using vibrant pink accents to denote energy and active neural pathways. The UI should feel airy and expansive, evoking a sense of limitless cognitive potential rather than technical density. The emotional response is one of focus, empowerment, and refined precision.

## Colors

The palette is anchored by a sterile **#FFFFFF** background to maximize perceived brightness and cleanliness. 

- **Primary (#E91E63):** A vibrant "Neural Pink" used for high-intent actions, active states, and critical data visualizations.
- **Secondary (#00BCD4):** A cool cyan used for secondary data streams or status indicators to provide a visual counterweight to the primary pink.
- **Tertiary (#9C27B0):** A deep violet reserved for deep-learning processes or complex neural nodes.
- **Neutrals:** Systematic greys (from #F8F9FA to #1A1A1B) ensure high-contrast legibility for text and structural borders.

## Typography

The typography system balances contemporary sharp edges with systematic utility. 

- **Headlines:** Uses **Hanken Grotesk** for a modern, tech-forward, yet friendly professional look. Tight tracking on larger sizes enhances the "crisp" feel.
- **Body:** Uses **Inter** for its exceptional legibility and neutral character, ensuring that long-form data remains readable against the high-brightness background.
- **Labels:** Uses **JetBrains Mono** for metadata, neural coordinates, and technical parameters to maintain a link to the underlying neural architecture.

## Layout & Spacing

The layout utilizes a **Fixed Grid** philosophy for desktop to maintain a tightly controlled editorial feel, transitioning to a fluid model for mobile devices.

- **Desktop:** 12-column grid with a max-width of 1440px. Gutters are kept wide (24px) to allow the white space to "breathe."
- **Mobile:** 4-column fluid grid with 16px side margins.
- **Rhythm:** An 8px linear scale governs all padding and margin decisions. Component spacing should lean towards the "loose" side to avoid the visual clutter typical of technical dashboards.

## Elevation & Depth

This design system avoids heavy shadows in favor of **Tonal Layers** and **Soft Ambient Occlusion**.

- **Surface Tiers:** Backgrounds are #FFFFFF. Secondary containers use #F8F9FA with a 1px border (#E9ECEF) instead of a shadow.
- **Floating Elements:** Modals and dropdowns use an extremely diffused shadow: `0px 10px 30px rgba(233, 30, 99, 0.08)`. The slight pink tint in the shadow maintains brand warmth even in depth.
- **Glassmorphism:** For overlays, a `backdrop-filter: blur(12px)` combined with `background: rgba(255, 255, 255, 0.7)` is used to maintain context of the neural map beneath.

## Shapes

The shape language is **Soft** but disciplined. 

Standard components (buttons, inputs) utilize a 0.25rem (4px) radius to maintain a professional, "engineered" look. Larger containers or cards can scale up to 0.75rem (12px) to soften the overall interface. Circularity is reserved strictly for status pips and user avatars to create a clear distinction between structural elements and organic/human elements.

## Components

- **Buttons:** Primary buttons are solid #E91E63 with white text. Secondary buttons use a 1px border of the primary color with a transparent background. 
- **Neural Chips:** Small, #F8F9FA background with #E91E63 text. Use JetBrains Mono for the label.
- **Input Fields:** Pure white background with a #E9ECEF border. On focus, the border shifts to #E91E63 with a 2px outer glow of the same color at 10% opacity.
- **Cards:** Defined by a 1px #E9ECEF border. No shadow is used unless the card is "active" or being hovered, at which point it gains the soft pink ambient shadow.
- **Lists:** Clean rows separated by 1px hairlines. Interactive rows should have a subtle #FFF0F5 (5% pink) hover state.
- **Data Visualization:** Use high-saturation strokes for neural paths against the white background. Avoid dark fills; use light tints of the accent colors for area charts.