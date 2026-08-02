---
name: StyleAI
colors:
  surface: '#f9f9f9'
  surface-dim: '#dadada'
  surface-bright: '#f9f9f9'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f3f3'
  surface-container: '#eeeeee'
  surface-container-high: '#e8e8e8'
  surface-container-highest: '#e2e2e2'
  on-surface: '#1a1c1c'
  on-surface-variant: '#444748'
  inverse-surface: '#2f3131'
  inverse-on-surface: '#f1f1f1'
  outline: '#747878'
  outline-variant: '#c4c7c7'
  surface-tint: '#5f5e5e'
  primary: '#000000'
  on-primary: '#ffffff'
  primary-container: '#1c1b1b'
  on-primary-container: '#858383'
  inverse-primary: '#c8c6c5'
  secondary: '#5d5f5f'
  on-secondary: '#ffffff'
  secondary-container: '#dfe0e0'
  on-secondary-container: '#616363'
  tertiary: '#000000'
  on-tertiary: '#ffffff'
  tertiary-container: '#1c1b1a'
  on-tertiary-container: '#868382'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#e5e2e1'
  primary-fixed-dim: '#c8c6c5'
  on-primary-fixed: '#1c1b1b'
  on-primary-fixed-variant: '#474746'
  secondary-fixed: '#e2e2e2'
  secondary-fixed-dim: '#c6c6c7'
  on-secondary-fixed: '#1a1c1c'
  on-secondary-fixed-variant: '#454747'
  tertiary-fixed: '#e6e2df'
  tertiary-fixed-dim: '#cac6c4'
  on-tertiary-fixed: '#1c1b1a'
  on-tertiary-fixed-variant: '#484645'
  background: '#f9f9f9'
  on-background: '#1a1c1c'
  surface-variant: '#e2e2e2'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  headline-lg-mobile:
    fontFamily: Playfair Display
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 36px
  title-md:
    fontFamily: Manrope
    fontSize: 18px
    fontWeight: '600'
    lineHeight: 24px
    letterSpacing: 0.01em
  body-lg:
    fontFamily: Manrope
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 26px
  body-sm:
    fontFamily: Manrope
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-caps:
    fontFamily: Manrope
    fontSize: 12px
    fontWeight: '700'
    lineHeight: 16px
    letterSpacing: 0.1em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  container-margin: 20px
  section-gap: 48px
  element-gap: 16px
  grid-columns: '4'
  unit: 8px
---

## Brand & Style
The design system is built on a "Digital Editorial" aesthetic—merging the timeless sophistication of high-fashion print magazines with the fluid, interactive nature of a modern AI service. It targets fashion-forward individuals who value curation, effortless elegance, and cutting-edge technology.

The style is **Modern Minimalist with Glassmorphic accents**. It relies on generous whitespace (breathing room) to evoke a premium, "boutique" feel. While the foundation is structured and clean, AI-driven features are highlighted with subtle glows and translucent layers to signify intelligence and "magic." The emotional goal is to make the user feel like they are stepping into a private atelier.

## Colors
The palette is rooted in a "High-Contrast Chic" philosophy. 
- **Elegant Black (#1A1A1A):** Used for primary text, iconography, and deep-fill buttons to provide a grounded, authoritative feel.
- **Pure White (#FFFFFF):** The canvas. Used for backgrounds and surfaces to maintain an airy, expensive atmosphere.
- **Accent Purple (#8B5CF6):** The "Intelligence" color. Reserved strictly for interactive states, call-to-actions, and AI-generated suggestions.
- **Subtle Grey (#F9F9F9 / #E5E5E5):** Used for soft sectioning and borders to avoid the harshness of pure black lines on white.

## Typography
The typography strategy employs a classic serif-on-sans pairing. 
- **Headlines:** Use **Playfair Display** to mimic the mastheads of luxury publications. High contrast between thick and thin strokes adds immediate sophistication.
- **Body & Interface:** Use **Manrope** for its modern, geometric clarity. It ensures that technical details and styling advice remain highly readable on mobile screens.
- **Micro-copy:** Uppercase labels with increased letter spacing should be used for category headers and small captions to maintain the "Editorial" structure.

## Layout & Spacing
This design system utilizes a **Mobile-First Fluid Grid**. 
- **The 8px Rhythm:** All spacing (padding, margins, gaps) must be multiples of 8px to ensure visual harmony.
- **Generous Gutters:** Mobile layouts use 20px side margins to prevent content from feeling cramped. 
- **Editorial Breathing Room:** Sections should be separated by large vertical gaps (48px+) to allow the eye to rest on imagery.
- **Visual Hierarchy:** Use asymmetrical layouts for lookbooks (e.g., one large image followed by two smaller ones) to break the "standard app" feel and mirror a magazine layout.

## Elevation & Depth
Depth is created through **Tonal Layering and Soft Ambient Shadows**.
- **Surface Elevation:** Use a "Level 0" background of Pure White. Cards and floating elements use "Level 1" elevation, defined by a very soft, diffused shadow (Blur: 20px, Y: 10, Opacity: 4% Black).
- **AI Surfaces:** Elements generated by the AI Stylist use a "Glass" effect: a background blur of 12px with a 60% white opacity fill and a 1px semi-transparent white border.
- **Transitions:** Use subtle fades rather than harsh slides to maintain the "chic" persona.

## Shapes
The shape language is **Softly Structured**.
- **Container Corners:** A consistent 0.5rem (8px) radius is used for cards and image containers to feel modern but approachable.
- **Interactive Elements:** Buttons and input fields use a slightly more pronounced 1rem radius to make them "touch-friendly" and distinct from content containers.
- **Image Treatment:** Fashion photography should always use the standard card roundedness; never sharp corners, to maintain the "soft luxury" feel.

## Components
- **Primary Action Button:** Solid Elegant Black (#1A1A1A) with white text. High-padding, centered text, 1rem roundedness. 
- **AI Trigger Button:** Uses the Accent Purple (#8B5CF6) with a subtle outer glow of the same color to denote "Magic/AI" functionality.
- **Lookbook Cards:** Full-bleed imagery with 8px rounded corners. Overlays should use the "Glass" effect for text descriptions.
- **Selection Chips:** For sizes/colors, use white backgrounds with 1px light grey borders (#E5E5E5). On selection, the border thickens to 2px Elegant Black.
- **Stylist Input Fields:** Minimalist design—only a bottom border (1px #E5E5E5) that turns into Accent Purple when focused.
- **Floating Action Button (FAB):** A circular button for "Ask the Stylist" located at the bottom right, utilizing the Accent Purple and a high elevation shadow.