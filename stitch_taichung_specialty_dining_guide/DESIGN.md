---
name: Taichung Heritage & Horizon
colors:
  surface: '#faf9f8'
  surface-dim: '#dadad9'
  surface-bright: '#faf9f8'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f4f3f2'
  surface-container: '#eeeeed'
  surface-container-high: '#e9e8e7'
  surface-container-highest: '#e3e2e1'
  on-surface: '#1a1c1c'
  on-surface-variant: '#3f4849'
  inverse-surface: '#2f3130'
  inverse-on-surface: '#f1f0f0'
  outline: '#707979'
  outline-variant: '#bfc8c8'
  surface-tint: '#2a6769'
  primary: '#003334'
  on-primary: '#ffffff'
  primary-container: '#004b4d'
  on-primary-container: '#7fbabc'
  inverse-primary: '#96d1d3'
  secondary: '#ac3509'
  on-secondary: '#ffffff'
  secondary-container: '#fe6f42'
  on-secondary-container: '#631800'
  tertiary: '#402709'
  on-tertiary: '#ffffff'
  tertiary-container: '#593d1d'
  on-tertiary-container: '#d0a880'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#b1edef'
  primary-fixed-dim: '#96d1d3'
  on-primary-fixed: '#002021'
  on-primary-fixed-variant: '#084f51'
  secondary-fixed: '#ffdbd0'
  secondary-fixed-dim: '#ffb59f'
  on-secondary-fixed: '#3a0a00'
  on-secondary-fixed-variant: '#852300'
  tertiary-fixed: '#ffdcbc'
  tertiary-fixed-dim: '#e9bf95'
  on-tertiary-fixed: '#2c1700'
  on-tertiary-fixed-variant: '#5e4120'
  background: '#faf9f8'
  on-background: '#1a1c1c'
  surface-variant: '#e3e2e1'
typography:
  h1:
    fontFamily: Playfair Display
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  h2:
    fontFamily: Playfair Display
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
  h3:
    fontFamily: Playfair Display
    fontSize: 24px
    fontWeight: '600'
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
    fontSize: 13px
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
  base: 8px
  container-max: 1280px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 48px
  section-gap: 80px
---

## Brand & Style

This design system captures the unique intersection of Taichung’s metropolitan ambition and its lush, mountainous backdrop. The brand personality is **Cultivated, Warm, and Discerning**. It positions the guide not just as a directory, but as a curated editorial experience for gastronomic explorers.

The visual style follows a **Modern Editorial** approach. It leverages high-end lifestyle photography, generous white space, and a sophisticated typographic hierarchy. While the structure is professional and grid-based, the use of organic color accents and soft shapes ensures the interface feels welcoming and accessible rather than clinical.

## Colors

The palette is a direct reflection of Taichung’s environmental character. 
- **Deep Teal** serves as the primary brand anchor, representing both the city's modern architecture and the verdant hills of central Taiwan. 
- **Sunset Orange** is the high-energy accent, used sparingly for calls-to-action and highlights to evoke the warmth of a Taichung evening.
- **Warm Wood** provides a grounding, natural texture, ideal for decorative accents and secondary UI elements that require a softer touch than teal.
- **Paper White** acts as the canvas, providing a slightly warm, sophisticated alternative to pure white that reduces eye strain and enhances food photography.

## Typography

The typographic strategy relies on a classic high-contrast pairing. **Playfair Display** brings an authoritative, literary elegance to headlines, suggesting the quality and history of the culinary establishments listed. 

**Plus Jakarta Sans** provides a clean, modern counterpoint for all functional and body text. Its slightly rounded terminals echo the friendly nature of the brand. Use "Label-SM" for metadata such as price ranges, neighborhoods, and cuisine types to ensure clear legibility at small scales.

## Layout & Spacing

This design system utilizes a **Fixed Grid** model for desktop to maintain editorial integrity, transitioning to a fluid layout for mobile devices. 

- **Grid:** A 12-column grid provides the framework for content. Photography often breaks the grid or spans multiple columns to create a dynamic, magazine-like feel.
- **Rhythm:** An 8px linear scale governs all padding and margins. 
- **Whitespace:** Prioritize large "Section Gaps" between different restaurant categories or features. Whitespace in this system is a functional tool used to frame photography and prevent the high-contrast colors from becoming overwhelming.

## Elevation & Depth

To maintain a sophisticated and modern feel, the design system avoids heavy drop shadows. Instead, it employs **Ambient Tonal Layers**:

- **Surface Levels:** Use slight variations of the Neutral palette to separate the background from content cards.
- **Shadows:** When necessary for interactivity (like hover states on cards), use a very soft, diffused shadow tinted with a hint of the Deep Teal (`rgba(0, 75, 77, 0.08)`) rather than pure black.
- **Map Depth:** Maps should appear slightly inset or flush with the surface, using a thin 1px border in a muted wood tone rather than elevated shadows.

## Shapes

The shape language is defined by **Softened Geometrics**. The `0.5rem` (8px) base radius ensures that components feel substantial and modern while remaining approachable.

- **Photography:** Should always feature rounded corners to match the UI elements, reinforcing the "welcoming" brand pillar.
- **Buttons & Chips:** Use the standard `rounded-lg` (16px) for a more tactile, "clicky" appearance.
- **Input Fields:** Maintain the base `rounded` (8px) to keep the professional, structured look for forms.

## Components

### Buttons
Primary buttons use a solid Deep Teal background with White text. Secondary buttons utilize a Sunset Orange outline with a transparent background for high-visibility secondary actions like "Book a Table."

### Cards
Restaurant cards are the primary vehicle for content. They feature a top-heavy layout with a large 4:3 or 16:9 image, followed by a headline in Playfair Display. Rating badges and price indicators are placed in the top-right corner of the image as semi-transparent "Glassmorphic" overlays.

### Chips & Tags
Used for cuisine types (e.g., "Fine Dining," "Street Food"). These should use a subtle Warm Wood background at 10% opacity with Deep Teal text to ensure they are readable but don't compete with primary actions.

### Map Markers
Markers are designed as stylized pins using the Sunset Orange to ensure they pop against the Deep Teal and neutral map tiles.

### Navigation
The top navigation bar is persistent and uses a blur effect (backdrop-filter) when scrolling over content, maintaining a sense of depth and modern urbanity.