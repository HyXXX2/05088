---
name: High-End Fashion Editorial
colors:
  surface: '#fbf9f9'
  surface-dim: '#dbdad9'
  surface-bright: '#fbf9f9'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f5f3f3'
  surface-container: '#efeded'
  surface-container-high: '#e9e8e7'
  surface-container-highest: '#e4e2e2'
  on-surface: '#1b1c1c'
  on-surface-variant: '#444748'
  inverse-surface: '#303031'
  inverse-on-surface: '#f2f0f0'
  outline: '#747878'
  outline-variant: '#c4c7c7'
  surface-tint: '#5f5e5e'
  primary: '#000000'
  on-primary: '#ffffff'
  primary-container: '#1c1b1b'
  on-primary-container: '#858383'
  inverse-primary: '#c8c6c5'
  secondary: '#5e604d'
  on-secondary: '#ffffff'
  secondary-container: '#e1e1c9'
  on-secondary-container: '#636451'
  tertiary: '#000000'
  on-tertiary: '#ffffff'
  tertiary-container: '#1e1b14'
  on-tertiary-container: '#888379'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#e5e2e1'
  primary-fixed-dim: '#c8c6c5'
  on-primary-fixed: '#1c1b1b'
  on-primary-fixed-variant: '#474746'
  secondary-fixed: '#e4e4cc'
  secondary-fixed-dim: '#c8c8b0'
  on-secondary-fixed: '#1b1d0e'
  on-secondary-fixed-variant: '#474836'
  tertiary-fixed: '#e9e2d6'
  tertiary-fixed-dim: '#ccc6ba'
  on-tertiary-fixed: '#1e1b14'
  on-tertiary-fixed-variant: '#4a463e'
  background: '#fbf9f9'
  on-background: '#1b1c1c'
  surface-variant: '#e4e2e2'
typography:
  display-xl:
    fontFamily: Bodoni Moda
    fontSize: 80px
    fontWeight: '400'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  display-lg:
    fontFamily: Bodoni Moda
    fontSize: 64px
    fontWeight: '400'
    lineHeight: '1.1'
    letterSpacing: -0.01em
  headline-lg:
    fontFamily: Bodoni Moda
    fontSize: 48px
    fontWeight: '400'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Bodoni Moda
    fontSize: 32px
    fontWeight: '400'
    lineHeight: '1.3'
  body-lg:
    fontFamily: DM Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.8'
  body-md:
    fontFamily: DM Sans
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.7'
  label-caps:
    fontFamily: DM Sans
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1.2'
    letterSpacing: 0.15em
spacing:
  unit: 8px
  container-max: 1440px
  gutter: 24px
  margin-mobile: 20px
  margin-desktop: 80px
  section-gap: 160px
---

## Brand & Style

The brand identity of this design system is rooted in "Quiet Luxury"—a philosophy where quality and space speak louder than ornamentation. It is designed for a discerning audience that values slow fashion, architectural silhouettes, and artisanal craftsmanship. 

The aesthetic is strictly **Minimalist** and **Editorial**. It mimics the layout of a physical high-fashion magazine, prioritizing visual breathing room and high-resolution photography over dense information clusters. The UI should feel like a gallery space: a neutral, sophisticated backdrop that recedes to allow the product photography to remain the singular point of focus. The emotional response should be one of calm, exclusivity, and timelessness.

## Layout & Spacing

This design system utilizes a **Fixed Grid** model for large viewports to maintain controlled, magazine-like compositions, transitioning to a fluid model for mobile.

- **The Grid:** A 12-column grid with generous 80px outer margins on desktop. Content should often span 6 or 8 columns, centered, to create "negative space gutters" that emphasize luxury.
- **Vertical Rhythm:** Utilize an 8px base unit. Section gaps are intentionally oversized (120px to 160px) to separate different product stories or editorial lookbooks.
- **Image-to-Space Ratio:** A minimum of 40% of the viewport should remain as empty (beige) space in editorial sections to prevent the UI from feeling "crowded" or "retail-heavy."

## Elevation & Depth

To maintain a minimalist and flat editorial aesthetic, traditional shadows are strictly avoided in this design system.

- **Tonal Layering:** Depth is achieved through the use of `#E8E1D5` surfaces placed on top of `#F5F5DC` backgrounds. This creates a soft, sophisticated "paper-on-paper" stacking effect.
- **Ghost Outlines:** Use ultra-thin (1px) borders in `#1A1A1A` with low opacity (10-15%) for subtle containment of UI elements like input fields or product cards.
- **Zero Elevation:** Buttons and cards should feel physically flush with the surface. Interaction is signaled through color shifts or subtle scale changes rather than "lifting" the element off the page.

## Components

- **Buttons:** Primary buttons are solid `#1A1A1A` with white or beige text. Secondary buttons are outlined (1px). All buttons are perfectly rectangular with no corner radius. Labels are in `label-caps`.
- **Input Fields:** Minimalist design consisting of a single 1px bottom border. Labels float above in a small sans-serif weight.
- **Product Cards:** No borders or background containers. The image fills the width of the allocated columns, with the product name (Serif) and price (Sans-serif) left-aligned or centered underneath with significant padding.
- **Chips/Filters:** Small, rectangular tags with a light beige background or a simple 1px outline. 
- **Navigation:** A persistent but minimalist top bar. Navigation links are in `label-caps` with wide tracking. On scroll, the bar remains transparent or adopts a slight blur to maintain the editorial flow.
- **Breadcrumbs & Pagination:** Kept as minimal text links, often using a "1 / 12" format for pagination to mimic a book layout.
