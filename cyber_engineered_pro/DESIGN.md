---
name: Cyber-Engineered Pro
colors:
  surface: '#0b1326'
  surface-dim: '#0b1326'
  surface-bright: '#31394d'
  surface-container-lowest: '#060e20'
  surface-container-low: '#131b2e'
  surface-container: '#171f33'
  surface-container-high: '#222a3d'
  surface-container-highest: '#2d3449'
  on-surface: '#dae2fd'
  on-surface-variant: '#b9caca'
  inverse-surface: '#dae2fd'
  inverse-on-surface: '#283044'
  outline: '#849495'
  outline-variant: '#3a494a'
  surface-tint: '#00dce5'
  primary: '#e9feff'
  on-primary: '#003739'
  primary-container: '#00f5ff'
  on-primary-container: '#006c71'
  inverse-primary: '#00696e'
  secondary: '#d7ffc5'
  on-secondary: '#053900'
  secondary-container: '#2ff801'
  on-secondary-container: '#0f6d00'
  tertiary: '#fef8ff'
  on-tertiary: '#3c0090'
  tertiary-container: '#e5d7ff'
  on-tertiary-container: '#751fff'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#63f7ff'
  primary-fixed-dim: '#00dce5'
  on-primary-fixed: '#002021'
  on-primary-fixed-variant: '#004f53'
  secondary-fixed: '#79ff5b'
  secondary-fixed-dim: '#2ae500'
  on-secondary-fixed: '#022100'
  on-secondary-fixed-variant: '#095300'
  tertiary-fixed: '#e9ddff'
  tertiary-fixed-dim: '#d1bcff'
  on-tertiary-fixed: '#23005b'
  on-tertiary-fixed-variant: '#5700c9'
  background: '#0b1326'
  on-background: '#dae2fd'
  surface-variant: '#2d3449'
typography:
  headline-lg:
    fontFamily: Hanken Grotesk
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Hanken Grotesk
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
    letterSpacing: -0.01em
  body-lg:
    fontFamily: Hanken Grotesk
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-sm:
    fontFamily: Hanken Grotesk
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  code-md:
    fontFamily: JetBrains Mono
    fontSize: 14px
    fontWeight: '450'
    lineHeight: 22px
  code-sm:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '400'
    lineHeight: 18px
  label-caps:
    fontFamily: JetBrains Mono
    fontSize: 11px
    fontWeight: '700'
    lineHeight: 16px
    letterSpacing: 0.1em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 4px
  container-max: 1440px
  gutter: 16px
  margin-mobile: 16px
  margin-desktop: 32px
---

## Brand & Style

This design system is engineered for power users, developers, and security researchers. The brand personality is **precise, authoritative, and sophisticated**, evoking the feeling of a high-end integrated development environment (IDE). 

The visual style is **Modern Pro Minimalist**, characterized by a dark, high-contrast environment that minimizes eye strain during long technical sessions. It draws from **Geist and Material design principles**, but incorporates **subtle glassmorphism** for depth and **brutalist precision** in its grid-based layout. The emotional response should be one of total control and absolute technical transparency.

## Colors

The palette is built on a foundation of **Deep Slate (#0F172A)** and **Charcoal (#1E293B)** to provide a professional, low-light environment. 

- **Primary (Electric Cyan):** Used for primary actions, active states, and successful injections. It represents the "pulse" of the software.
- **Secondary (Neon Green):** Reserved for code diffs, positive status indicators, and "active" code patches.
- **Surface Tiers:** Use incremental shifts in slate to define hierarchy. Background is #0F172A, while cards and modals use #1E293B.
- **Accents:** Use Tertiary Purple for complex technical operations (e.g., deobfuscation) to distinguish them from standard UI flows.

## Typography

This design system utilizes a dual-font strategy to balance readability and technical utility.

- **UI Sans-Serif (Hanken Grotesk):** Chosen for its sharp, contemporary terminals and exceptional legibility at small sizes. Used for all core navigation and structural text.
- **Technical Mono (JetBrains Mono):** Used for all code blocks, hex offsets, package names, and metadata labels. The increased x-height ensures clarity in complex strings.
- **Styling:** Headlines should be tight and impactful. Meta-labels use uppercase monospaced text to reinforce the "terminal" aesthetic.

## Layout & Spacing

The system follows a strict **4px baseline grid** to ensure mathematical alignment, essential for data-heavy developer tools.

- **Grid:** A 12-column fluid grid for desktop, collapsing to 4 columns on mobile.
- **Density:** Use a "High-Density" layout for code editors and file explorers (8px padding) and a "Standard" density for settings and dashboards (16px+ padding).
- **Adaptation:** On mobile, sidebars transition to bottom sheets or full-screen overlays to maximize the horizontal space for code viewing.

## Elevation & Depth

Hierarchy is established through **Tonal Layering** rather than traditional drop shadows, keeping the UI feeling flat and integrated.

- **Base Layer:** #0F172A (The application canvas).
- **Surface Layer:** #1E293B (Cards, sidebar, and main panels).
- **Overlay Layer:** #334155 (Popovers, tooltips, and active input highlights).
- **Accents:** Use a 1px inner stroke for containers using a 10% white opacity to create a "glass" edge effect. 
- **Shadows:** When necessary, use a "Hard Shadow" (0px blur, 2px offset) in a dark navy tint to maintain the crisp, technical look.

## Shapes

The shape language is **Soft-Geometric**. We use a 4px (0.25rem) radius for most UI elements to maintain a professional, sharp edge while avoiding the clinical harshness of 0px corners.

- **Buttons/Inputs:** 4px radius.
- **Large Cards:** 8px radius (rounded-lg).
- **Tags/Chips:** 2px radius or 0px for a more "industrial" feel in code environments.

## Components

### Buttons
- **Primary:** Solid Cyan background with Black text. No gradients.
- **Ghost:** 1px Cyan border with Cyan text. Transparent background.
- **Code-Action:** Monospaced text with a subtle background highlight on hover.

### Inputs
- **Code Field:** Darker background than the surface, utilizing `code-md` typography.
- **Search:** Persistent 1px Slate-700 border, turning Cyan on focus with a subtle outer glow.

### Cards & Modules
- Use a 1px border (#334155) instead of shadows.
- Headers within cards should have a subtle bottom border to separate metadata from the content body.

### Chips
- **Status Chips:** Small, monospaced text. Use "Neon Green" for 'Applied', "Cyan" for 'Patched', and "Amber" for 'Warning'.

### Data Visualization
- **Activity Feed:** Use vertical lines and "nodes" (small circles) to represent code injection sequences, utilizing the primary and secondary accent colors.