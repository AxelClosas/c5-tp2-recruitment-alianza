---
name: Alianza Athletic
colors:
  surface: '#131313'
  surface-dim: '#131313'
  surface-bright: '#393939'
  surface-container-lowest: '#0e0e0e'
  surface-container-low: '#1c1b1b'
  surface-container: '#201f1f'
  surface-container-high: '#2a2a2a'
  surface-container-highest: '#353534'
  on-surface: '#e5e2e1'
  on-surface-variant: '#c5c6ce'
  inverse-surface: '#e5e2e1'
  inverse-on-surface: '#313030'
  outline: '#8f9098'
  outline-variant: '#44474d'
  surface-tint: '#b6c7ec'
  primary: '#b6c7ec'
  on-primary: '#20304e'
  primary-container: '#081b38'
  on-primary-container: '#7484a6'
  inverse-primary: '#4e5e7f'
  secondary: '#ffb2b7'
  on-secondary: '#67001c'
  secondary-container: '#ac0134'
  on-secondary-container: '#ffb7bb'
  tertiary: '#c6c6c7'
  on-tertiary: '#2f3131'
  tertiary-container: '#1a1c1c'
  on-tertiary-container: '#838484'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#d7e2ff'
  primary-fixed-dim: '#b6c7ec'
  on-primary-fixed: '#081b38'
  on-primary-fixed-variant: '#364766'
  secondary-fixed: '#ffdadb'
  secondary-fixed-dim: '#ffb2b7'
  on-secondary-fixed: '#40000e'
  on-secondary-fixed-variant: '#92002a'
  tertiary-fixed: '#e2e2e2'
  tertiary-fixed-dim: '#c6c6c7'
  on-tertiary-fixed: '#1a1c1c'
  on-tertiary-fixed-variant: '#454747'
  background: '#131313'
  on-background: '#e5e2e1'
  surface-variant: '#353534'
typography:
  display-lg:
    fontFamily: Anton
    fontSize: 80px
    fontWeight: '400'
    lineHeight: 80px
    letterSpacing: 0.02em
  headline-lg:
    fontFamily: Anton
    fontSize: 48px
    fontWeight: '400'
    lineHeight: 48px
  headline-lg-mobile:
    fontFamily: Anton
    fontSize: 36px
    fontWeight: '400'
    lineHeight: 36px
  headline-md:
    fontFamily: Anton
    fontSize: 32px
    fontWeight: '400'
    lineHeight: 32px
  subtitle:
    fontFamily: Anton
    fontSize: 20px
    fontWeight: '400'
    lineHeight: 24px
    letterSpacing: 0.05em
  body-lg:
    fontFamily: Libre Franklin
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Libre Franklin
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-bold:
    fontFamily: Libre Franklin
    fontSize: 14px
    fontWeight: '700'
    lineHeight: 16px
spacing:
  base: 8px
  xs: 4px
  sm: 12px
  md: 24px
  lg: 48px
  xl: 80px
  gutter: 20px
  margin-mobile: 16px
  margin-desktop: 40px
---

## Brand & Style
The brand personality is aggressive, energetic, and rooted in the physical intensity of competitive handball. The design system adopts a **Modern Brutalist** aesthetic with a high-contrast sporting edge. It evokes the feeling of a stadium arena through raw textures and sharp, dynamic angles. The target audience includes athletes, club members, and fans who value tradition, grit, and high-performance results. 

The visual language is defined by heavy structural elements, bold typography, and the signature 20-degree diagonal bands that create a sense of forward momentum and "on-court" action.

## Colors
The palette is dominated by **Azul Noche** (#081B38), providing a deep, professional foundation that allows the **Rojo Sangre** (#B9133C) to serve as a high-energy "action" color. 

- **Primary (Azul Noche):** Used for deep backgrounds, primary navigation, and heavy UI containers.
- **Secondary (Rojo Sangre):** Used for calls to action, active states, and the characteristic diagonal decorative bands.
- **Tertiary (Blanco Roto):** Used for primary text and high-contrast iconography to ensure legibility against dark backgrounds.
- **Accent Overlays:** Use Rojo Sangre at 90% opacity over wood-grain textures to create a "clubhouse" depth.

## Typography
The typography system relies on a stark contrast between high-impact display faces and highly legible body text. 

- **Headlines & Subtitles:** Utilize **Anton** (as a high-quality web-equivalent to Impact). All headings must be rendered in **ALL CAPS**. For large display titles, a slight letter-spacing of 0.02em enhances the aggressive, blocky feel.
- **Body & Interface:** Utilize **Libre Franklin** (a robust alternative to Helvetica Neue/Arial). It provides the necessary clarity for statistics, news articles, and player rosters.
- **Mobile Scaling:** Headline sizes drop significantly on mobile to prevent excessive word-breaking, while maintaining the heavy visual weight.

## Layout & Spacing
The layout uses a **Fluid-Fixed Hybrid Grid**. While the margins and gutters are fluid to accommodate the specific breakpoints (375/768/1024/1440), the interior content blocks follow a strict 8px rhythmic scale.

- **The Diagonal Rule:** Decorative elements and background bands must be angled at exactly **20 degrees**. These bands should bleed off the edge of the viewport to create an expansive, uncontained feel.
- **Parquet Textures:** High-resolution wood floor textures should be used as background layers for major sections (Hero, Call to Action), always tinted with a 60-80% Azul Noche or Rojo Sangre overlay.
- **Breakpoints:** On mobile (375px), use a single column with 16px margins. On desktop (1024px+), transition to a 12-column grid to allow for complex data/statistical layouts.

## Elevation & Depth
In line with the Brutalist influence, this design system avoids soft ambient shadows. Instead, it uses **Structural Layering** and **Hard Borders**.

- **Tonal Layering:** Depth is achieved by placing Tertiary (Blanco Roto) surfaces or Parquet-textured cards over the Primary (Azul Noche) background.
- **Hard Offsets:** Instead of blurs, use solid 4px or 8px offsets in Rojo Sangre to create a "shadow" effect behind buttons and cards.
- **Overlays:** Use the 20-degree Rojo Sangre bands (90% opacity) to "strike through" or sit behind content modules, creating a layered, collage-like depth.

## Shapes
The shape language is **Sharp (0px)**. To reflect the toughness of handball, no rounded corners are permitted. 

- **Hard Edges:** All buttons, cards, and input fields must have 0px border-radius.
- **Angled Cuts:** For a more distinctive look, container corners can occasionally be "clipped" at a 45-degree angle (24px size) to mirror the geometric lines of a handball court.
- **Borders:** Use 2px solid borders in Blanco Roto or Rojo Sangre to define interactive elements against dark backgrounds.

## Components
- **Buttons:** Large, rectangular, and 100% width on mobile. Primary buttons use a Rojo Sangre background with Blanco Roto text in `subtitle` style. Include a 4px hard-offset border in Azul Noche.
- **Diagonal Bands:** A reusable background component. A Rojo Sangre rectangle rotated 20 degrees, set to 90% opacity. Use these to separate sections or as a backing for "Breaking News" headlines.
- **Cards (The "Match Card"):** A dark Azul Noche container with a 2px Blanco Roto border. Header text uses `headline-md`. The background can feature a subtle wood-grain texture.
- **Input Fields:** Stark Blanco Roto background with Azul Noche text. No rounding. Focus state is indicated by a 4px Rojo Sangre bottom border.
- **Scoreboard Chips:** High-contrast blocks using Rojo Sangre for the score and Azul Noche for the team name. Text must be `label-bold`.
- **Lists:** Use heavy 1px dividers in Blanco Roto with 20% opacity. List items should have a hover state that triggers a Rojo Sangre left-hand "accent bar" 8px wide.