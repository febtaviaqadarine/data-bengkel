---
name: Industrial Precision System
colors:
  surface: '#f7fafc'
  surface-dim: '#d7dadc'
  surface-bright: '#f7fafc'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f1f4f6'
  surface-container: '#ebeef0'
  surface-container-high: '#e5e9eb'
  surface-container-highest: '#e0e3e5'
  on-surface: '#181c1e'
  on-surface-variant: '#43474e'
  inverse-surface: '#2d3133'
  inverse-on-surface: '#eef1f3'
  outline: '#74777f'
  outline-variant: '#c4c6cf'
  surface-tint: '#455f88'
  primary: '#002045'
  on-primary: '#ffffff'
  primary-container: '#1a365d'
  on-primary-container: '#86a0cd'
  inverse-primary: '#adc7f7'
  secondary: '#875200'
  on-secondary: '#ffffff'
  secondary-container: '#ffb55c'
  on-secondary-container: '#744600'
  tertiary: '#122234'
  on-tertiary: '#ffffff'
  tertiary-container: '#28374a'
  on-tertiary-container: '#91a0b7'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d6e3ff'
  primary-fixed-dim: '#adc7f7'
  on-primary-fixed: '#001b3c'
  on-primary-fixed-variant: '#2d476f'
  secondary-fixed: '#ffddba'
  secondary-fixed-dim: '#ffb866'
  on-secondary-fixed: '#2b1700'
  on-secondary-fixed-variant: '#673d00'
  tertiary-fixed: '#d4e4fc'
  tertiary-fixed-dim: '#b8c8e0'
  on-tertiary-fixed: '#0d1c2e'
  on-tertiary-fixed-variant: '#39485c'
  background: '#f7fafc'
  on-background: '#181c1e'
  surface-variant: '#e0e3e5'
typography:
  display-lg:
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
  headline-md:
    fontFamily: Hanken Grotesk
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  headline-sm:
    fontFamily: Hanken Grotesk
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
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
    fontFamily: JetBrains Mono
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.02em
  label-sm:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 14px
    letterSpacing: 0.05em
  headline-lg-mobile:
    fontFamily: Hanken Grotesk
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 36px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 8px
  gutter: 24px
  margin-page: 40px
  container-max: 1440px
  stack-sm: 8px
  stack-md: 16px
  stack-lg: 32px
---

## Brand & Style
The design system is engineered for the high-utility environment of a workshop information system. It adopts a **Modern-Industrial Minimalism** aesthetic, focusing on extreme data clarity, functional reliability, and a professional atmosphere that evokes trust. 

The visual language avoids unnecessary decoration, opting instead for a structured, grid-based layout that prioritizes information density without sacrificing legibility. The emotional response is one of "ordered efficiency"—providing operators with a sense of control over complex real-time workflows through clean lines, ample whitespace, and deliberate focal points.

## Colors
This design system utilizes a palette grounded in industrial reliability. 

- **Primary (Deep Blue):** Used for navigation, primary actions, and headers to establish authority and trust.
- **Secondary (Safety Orange):** A high-visibility accent reserved for real-time status changes, warnings, or critical "Call to Action" buttons that require immediate operator attention.
- **Tertiary (Industrial Gray):** Applied to secondary metadata, borders, and non-interactive iconography to maintain a clean hierarchy.
- **Neutral (Slate White):** The foundation of the UI, providing a low-strain background for long-duration usage.

Status indicators should follow standard conventions: Success (Emerald), Alert (Orange), and Danger (Crimson), but always maintained within the system's muted saturation levels to prevent visual fatigue.

## Typography
The typography strategy prioritizes rapid scanning of technical data. 

- **Headlines:** Uses a sharp, contemporary grotesque for clear section identification.
- **Body:** Utilizes a highly systematic sans-serif designed for legibility in data-heavy interfaces.
- **Labels:** Uses a monospaced font for part numbers, timestamps, and status codes to ensure numerical alignment and a technical "industrial" feel.

Scale down large headlines on mobile devices to ensure that status dashboards remain visible without excessive scrolling. Use high-contrast weighting (Bold vs. Regular) rather than color shifts to denote hierarchy.

## Layout & Spacing
The layout follows a **Fixed Grid** philosophy for the main content area to ensure data tables and dashboards remain consistent across various widescreen industrial monitors.

- **Grid:** A 12-column system with generous 24px gutters to prevent information density from feeling claustrophobic.
- **Rhythm:** An 8px linear scale governs all padding and margins. 
- **Adaptation:** On tablet and mobile, the 12-column grid collapses to a 4-column fluid layout. Sidebars in the desktop view should transform into a bottom-navigation bar or a hidden "hamburger" drawer on mobile to maximize the visibility of active work orders.

## Elevation & Depth
This design system uses **Tonal Layering** and **Low-Contrast Outlines** rather than heavy shadows to maintain a flat, modern aesthetic.

- **Surface Levels:** The base background is the lightest neutral. Content cards sit on a pure white surface.
- **Outlines:** Use 1px solid borders in a soft gray (`#E2E8F0`) to define boundaries. 
- **Depth:** Elevation is communicated through subtle shifts in background saturation. For example, a "Pressed" button state should be slightly darker than its "Resting" state, rather than moving "closer" to the user via shadow. Shadows are reserved exclusively for temporary overlays like modals or dropdown menus, using a very soft, diffused blur (12px blur, 4% opacity).

## Shapes
The shape language is **Soft** but disciplined. 

A 0.25rem (4px) corner radius is the standard for most UI elements (inputs, buttons, cards). This slight rounding softens the "harshness" of the industrial data without losing the professional, geometric precision required for a workshop environment. 

Interactive elements like "Status Tags" may use a slightly more rounded corner (`rounded-lg`) to distinguish them from structural layout blocks.

## Components
- **Buttons:** Primary buttons use the Deep Blue background with white text. Secondary buttons use a thick 2px outline. The Safety Orange is reserved for "Start Job" or "Complete Order" actions.
- **Input Fields:** Use a solid 1px border. On focus, the border thickens to 2px in Deep Blue. Use monospaced fonts for fields requiring VINs or Part IDs.
- **Chips/Status Indicators:** Use a "dot + label" pattern. A colored circle indicates status (e.g., Pulsing Orange for 'In Progress', Solid Green for 'Ready for Pickup').
- **Work Order Cards:** These should feature a clear header with the monospaced ID, a central body for service details, and a footer with a clear time-elapsed indicator.
- **Data Tables:** Implement zebra-striping using the light neutral color. Rows should have a subtle hover state to help operators track their horizontal eye-line across many columns.
- **Navigation:** A persistent sidebar on the left with high-contrast icons and clear text labels, ensuring the operator can switch between 'Inventory', 'Active Jobs', and 'Customer Records' with a single click.