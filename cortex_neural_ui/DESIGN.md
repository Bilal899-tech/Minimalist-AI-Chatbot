---
name: Cortex Neural UI
colors:
  surface: '#131315'
  surface-dim: '#131315'
  surface-bright: '#39393b'
  surface-container-lowest: '#0e0e10'
  surface-container-low: '#1b1b1d'
  surface-container: '#201f21'
  surface-container-high: '#2a2a2c'
  surface-container-highest: '#353437'
  on-surface: '#e5e1e4'
  on-surface-variant: '#c1c6d7'
  inverse-surface: '#e5e1e4'
  inverse-on-surface: '#303032'
  outline: '#8b90a0'
  outline-variant: '#414755'
  surface-tint: '#adc6ff'
  primary: '#adc6ff'
  on-primary: '#002e69'
  primary-container: '#4b8eff'
  on-primary-container: '#00285c'
  inverse-primary: '#005bc1'
  secondary: '#d3fbff'
  on-secondary: '#00363a'
  secondary-container: '#00eefc'
  on-secondary-container: '#00686f'
  tertiary: '#ffb595'
  on-tertiary: '#571e00'
  tertiary-container: '#ef6719'
  on-tertiary-container: '#4c1a00'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#d8e2ff'
  primary-fixed-dim: '#adc6ff'
  on-primary-fixed: '#001a41'
  on-primary-fixed-variant: '#004493'
  secondary-fixed: '#7df4ff'
  secondary-fixed-dim: '#00dbe9'
  on-secondary-fixed: '#002022'
  on-secondary-fixed-variant: '#004f54'
  tertiary-fixed: '#ffdbcc'
  tertiary-fixed-dim: '#ffb595'
  on-tertiary-fixed: '#351000'
  on-tertiary-fixed-variant: '#7c2e00'
  background: '#131315'
  on-background: '#e5e1e4'
  surface-variant: '#353437'
typography:
  headline-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
    letterSpacing: -0.01em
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
  label-md:
    fontFamily: Geist
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.05em
  code-sm:
    fontFamily: Geist
    fontSize: 13px
    fontWeight: '400'
    lineHeight: 20px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 4px
  xs: 8px
  sm: 12px
  md: 16px
  lg: 24px
  xl: 32px
  gutter: 16px
  margin-mobile: 20px
---

## Brand & Style

The design system is engineered for a high-tech, high-performance AI ecosystem. It balances the cold precision of developer tools with the fluid, organic nature of conversational intelligence. The aesthetic is rooted in **Glassmorphism** and **Modern Minimalism**, utilizing translucent layers to suggest depth and data transparency.

The target audience consists of power users and tech-forward individuals who value speed and clarity. The UI should evoke a sense of "intelligence behind the glass"—a responsive, ethereal presence that feels both cutting-edge and dependable. Visual weight is concentrated on the conversation, with secondary controls receding into the background through subtle blurs and deep monochromatic tones.

## Colors

The palette is optimized for OLED displays and low-light environments, prioritizing eye comfort during long sessions.

- **Primary (Electric Blue):** Used for actionable states, user message bubbles, and critical focal points. It represents the "spark" of intelligence.
- **Secondary (Cyan/Data):** Reserved for system status indicators, AI "thinking" animations, and code-block accents.
- **Neutrals:** A range of deep grays (`#0A0A0B` to `#1E1E20`) forms the foundation. Pure black is avoided to prevent "smearing" during scrolls; instead, deep charcoal provides the base for glass effects.
- **Semantic Colors:** Success (Emerald), Warning (Amber), and Error (Crimson) are used with low-saturation backgrounds and high-vibrancy text labels.

## Typography

This design system uses **Inter** for its exceptional legibility and neutral, modern character. For technical metadata and labels, **Geist** is introduced to provide a "monospaced-adjacent" feel that reinforces the AI/tech narrative.

- **Scale:** Headlines utilize tight letter-spacing to feel impactful on mobile screens.
- **Hierarchy:** User messages use `body-lg` for high legibility, while system responses use `body-md` to accommodate longer-form content.
- **Code Snippets:** Always rendered in Geist with a slightly reduced font size and generous line-height to ensure complex syntax is readable on small viewports.

## Layout & Spacing

The layout follows a **Fluid Grid** model optimized for the vertical orientation of mobile devices. 

- **Chat Flow:** Content is centered with a maximum width of 600px for tablet views, but expands to full width minus side margins on mobile.
- **Rhythm:** A 4px baseline grid ensures vertical consistency. Message bubbles are separated by `sm` (12px) spacing when from the same sender, and `lg` (24px) when switching senders.
- **Safe Areas:** Adhere strictly to device notches. The message input field is anchored to the bottom with a frosted glass background that extends behind the home indicator.

## Elevation & Depth

Depth is conveyed through **Tonal Layers** and **Backdrop Blurs** rather than traditional drop shadows.

- **Level 0 (Base):** The dark canvas (`#0A0A0B`).
- **Level 1 (Sub-surface):** Sidebar navigation and secondary containers. Uses a slightly lighter gray with no blur.
- **Level 2 (Glass):** Message bubbles and cards. Features a `20px` backdrop blur, a `10%` white border-stroke (top/left) to simulate light catching the edge, and a `5%` white fill.
- **Level 3 (Overlay):** Modals and context menus. These use a higher opacity blur (`40px`) and a subtle `0 8px 32px rgba(0,0,0,0.5)` shadow to pop against the chat history.

## Shapes

The design system employs a "soft-tech" geometric language. 

- **Main Elements:** Containers and message bubbles use a `1.5rem` (24px) radius to create a friendly, approachable conversational feel.
- **Actionable Elements:** Buttons and input fields use the same `rounded-xl` logic to maintain a consistent silhouette.
- **Visual Continuity:** Small elements like chips or badges use a fully rounded (pill) shape to distinguish them from structural layout components.

## Components

### Chat Bubbles
- **User:** Primary color background (Electric Blue), white text, rounded corners on all sides except the bottom-right.
- **AI:** Glassmorphic background (Surface-2), subtle border, white text, rounded corners except bottom-left.

### Input Field
- **Structure:** A persistent footer component with a `20px` backdrop blur. The text area is a simple underlined or low-opacity container that expands vertically.
- **Action:** The "Send" button is a floating circle with a primary gradient and a haptic-responsive icon.

### Sidebar Navigation
- **Style:** Full-height drawer using Level 1 elevation. 
- **List Items:** Active states use a "ghost" highlight—a subtle primary-tinted background with a high-vibrancy left border (2px).

### Chips & Tags
- **Style:** Small, pill-shaped elements used for "Suggested Replies" or "Model Types." They feature a dark gray stroke and light gray text, lighting up with a primary glow upon interaction.

### Cards & Code Blocks
- **Code Blocks:** High-contrast black background within the AI bubble, Geist font, and a "Copy" button visible only on hover or long-press.
- **Cards:** Used for rich media or link previews, featuring a `rounded-lg` clip-path and a 1px internal stroke.