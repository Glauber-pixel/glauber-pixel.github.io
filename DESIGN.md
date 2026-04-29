---
name: Obsidian Neon
colors:
  surface: '#131313'
  surface-dim: '#131313'
  surface-bright: '#3a3939'
  surface-container-lowest: '#0e0e0e'
  surface-container-low: '#1c1b1b'
  surface-container: '#201f1f'
  surface-container-high: '#2a2a2a'
  surface-container-highest: '#353534'
  on-surface: '#e5e2e1'
  on-surface-variant: '#b9cacb'
  inverse-surface: '#e5e2e1'
  inverse-on-surface: '#313030'
  outline: '#849495'
  outline-variant: '#3b494b'
  surface-tint: '#00dbe9'
  primary: '#dbfcff'
  on-primary: '#00363a'
  primary-container: '#00f0ff'
  on-primary-container: '#006970'
  inverse-primary: '#006970'
  secondary: '#e9b3ff'
  on-secondary: '#510074'
  secondary-container: '#7d01b1'
  on-secondary-container: '#e5a9ff'
  tertiary: '#f8f5f5'
  on-tertiary: '#313030'
  tertiary-container: '#dcd9d8'
  on-tertiary-container: '#5f5e5e'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#7df4ff'
  primary-fixed-dim: '#00dbe9'
  on-primary-fixed: '#002022'
  on-primary-fixed-variant: '#004f54'
  secondary-fixed: '#f6d9ff'
  secondary-fixed-dim: '#e9b3ff'
  on-secondary-fixed: '#310048'
  on-secondary-fixed-variant: '#7200a3'
  tertiary-fixed: '#e5e2e1'
  tertiary-fixed-dim: '#c8c6c5'
  on-tertiary-fixed: '#1c1b1b'
  on-tertiary-fixed-variant: '#474746'
  background: '#131313'
  on-background: '#e5e2e1'
  surface-variant: '#353534'
typography:
  display-lg:
    fontFamily: Space Grotesk
    fontSize: 64px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Space Grotesk
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.2'
  body-lg:
    fontFamily: Manrope
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Manrope
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-mono:
    fontFamily: monospace
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1.4'
    letterSpacing: 0.05em
  caption:
    fontFamily: Manrope
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1.4'
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 4px
  xs: 0.5rem
  sm: 1rem
  md: 1.5rem
  lg: 2.5rem
  xl: 4rem
  gutter: 24px
  margin: max(24px, 5vw)
---

## Brand & Style

This design system is built for a high-end developer persona, emphasizing technical precision and creative energy. The brand personality is "The Architect of the Future"—authoritative, sophisticated, yet vibrant. The target audience includes hiring managers, open-source collaborators, and fellow engineers who value clean code and modern aesthetics.

The visual style is a hybrid of **Minimalism** and **Glassmorphism**, leaning into a "Dark Mode First" philosophy. It utilizes a deep, matte background to make vibrant functional accents pop, creating an interface that feels like a premium IDE. The emotional response should be one of immersion, reliability, and cutting-edge innovation.

## Colors

The palette is centered on a high-contrast dark theme. The foundation is "Obsidian" (#0A0A0A), providing a void-like depth. 

- **Primary (Neon Cyan):** Used for primary actions, success states, and critical code highlights.
- **Secondary (Electric Purple):** Used for interactive hover states, secondary accents, and decorative gradients.
- **Surface (Charcoal):** Used for card backgrounds and elevated containers to provide subtle separation from the base obsidian.
- **Functional Gradients:** Use a linear gradient (135deg) from Neon Cyan to Electric Purple for hero elements and progress indicators.

## Typography

This design system utilizes a dual-font strategy to balance character with readability.

- **Headlines:** Use **Space Grotesk** for its technical, geometric apertures. It should be set with tight letter-spacing for large display text to emphasize its futuristic construction.
- **Body:** Use **Manrope** for all long-form content. Its balanced proportions ensure high legibility against dark backgrounds.
- **Accents:** Use a standard system **monospace** font for terminal-style labels, metadata, and "code-like" UI elements. This reinforces the developer-centric nature of the portfolio.

## Layout & Spacing

The design system employs a **Fixed Grid** model for desktop (12 columns, 1200px max-width) and a **Fluid Grid** for mobile devices. 

- **The 8px Rhythm:** All spacing should be multiples of 4px or 8px to maintain vertical rhythm.
- **Composition:** Use generous top/bottom margins (xl) between sections to allow the dark aesthetic to "breathe."
- **Alignment:** Content should predominantly be left-aligned to mirror code structures, with mono-labels often acting as section "headers" above the main headlines.

## Elevation & Depth

Depth is achieved through **Glassmorphism** and **Tonal Layering** rather than traditional shadows.

- **Base Layer:** The Obsidian background (#0A0A0A).
- **Surface Layer:** Charcoal containers (#121212) with a 1px solid border (rgba(255, 255, 255, 0.08)).
- **Glass Layer:** For overlays and navigation bars, use a backdrop blur (12px to 20px) with a semi-transparent background (rgba(15, 15, 15, 0.7)).
- **Interaction Depth:** On hover, elements should increase their border opacity or gain a subtle outer glow using the primary Neon Cyan color (spread: 15px, opacity: 0.15).

## Shapes

The shape language is "Soft-Tech"—predominantly crisp and rectangular but with micro-radii to prevent the UI from feeling hostile.

- **Standard Elements:** Use a 4px (0.25rem) radius for buttons and small inputs.
- **Containers:** Use an 8px (0.5rem) radius for cards and larger content blocks.
- **Strictness:** Avoid pill-shaped elements unless they are small tags or status indicators. Borders must remain 1px wide and clearly defined to maintain the "crisp" requirement.

## Components

- **Buttons:** Primary buttons feature a solid Neon Cyan background with black text. Secondary buttons are ghost-style with a 1px Cyan border and Cyan text, transitioning to a subtle Cyan fill on hover.
- **Cards:** Use the Glassmorphism effect for project cards. They should have a 1px top-light border to simulate a light source from above.
- **Chips/Tags:** Monospace font, 0.5rem padding, with a subtle background color derived from the Secondary Purple at 10% opacity.
- **Inputs:** Darker than the surface layer, with a 1px border that glows Cyan upon focus. Use the monospace font for placeholder text.
- **Terminal Component:** A custom component for showing code snippets or "About Me" stats. Dark black background, 1px charcoal border, with a header containing three colored window controls (grayed out to match the dark theme).
- **Transitions:** All hover states and modal entries must use a `250ms cubic-bezier(0.4, 0, 0.2, 1)` transition for a "slick" feel.