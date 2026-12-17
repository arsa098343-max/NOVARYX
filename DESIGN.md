---
name: "NOVARYX — Obsidian & Electric Cyan"
description: "Luxurious dark-first design system for NOVARYX digital studio, pairing near-black obsidian surfaces with an electric blue to cyan gradient, fine 1px glassmorphism borders, and geometric Space Grotesk typography."
---

## Overview

NOVARYX is an international digital studio engineering websites, brand identities, and AI-powered digital products for ambitious businesses. The design system conveys precision, futuristic craft, and quiet authority without visual clutter or generic SaaS tropes.

- **Audience:** Founders, product leaders, and growth-focused executives seeking a high-craft technology partner.
- **Emotional Response:** Trust, technical sophistication, and effortless clarity.
- **Design Style:** Dark-first **Glassmorphism** & **Precision Minimalism** — deep `#05070D` obsidian grounds, translucent `1px` hairline-bordered surfaces, subtle ambient cyan/blue glows, and high-contrast geometric typography.

## Colors

The palette anchors on a near-black obsidian ground (`#05070D`) paired with crisp white primary ink (`#FFFFFF`) and legible cool-slate secondary ink (`#C2C6D7`) so body copy never drops into low-contrast grey. The signature brand energy comes from the `electric-blue` (`#2E7CFF`) to `cyan-glow` (`#00D4FF`) spectrum, used purposefully for primary actions, key highlights, and subtle ambient depth.

- **Background & Surface:** Deep obsidian (`#05070D`) with stepped container tiers (`#0B0F1A`, `#101626`, `#172036`) for subtle depth without heavy drop shadows.
- **Brand Accents:** `electric-blue` (`#2E7CFF`) and `cyan-glow` (`#00D4FF`) form the primary gradient and active focus states. High-contrast dark ink (`#05070D`) sits on top of bright accent fills.
- **Borders:** `outline-variant` (`#26314D`) provides crisp `1px` structural framing on glass cards and inputs.

```yaml
colors:
  background: "#05070D"
  on-background: "#FFFFFF"
  surface: "#05070D"
  on-surface: "#FFFFFF"
  surface-container-lowest: "#030509"
  surface-container-low: "#0B0F1A"
  surface-container: "#101626"
  surface-container-high: "#172036"
  surface-container-highest: "#1E2945"
  on-surface-variant: "#C2C6D7"
  outline: "#8C90A0"
  outline-variant: "#26314D"
  electric-blue: "#2E7CFF"
  on-electric-blue: "#05070D"
  cyan-glow: "#00D4FF"
  on-cyan-glow: "#05070D"
  primary: "#2E7CFF"
  on-primary: "#05070D"
  primary-container: "#00429A"
  on-primary-container: "#EDF0FF"
  secondary: "#00D4FF"
  on-secondary: "#05070D"
  secondary-container: "#003642"
  on-secondary-container: "#B4EBFF"
  error: "#FFB4AB"
  on-error: "#690005"
  success: "#34D399"
  on-success: "#05070D"
```

## Typography

A technical, futuristic pairing from Google Fonts: **Space Grotesk** for geometric, tightly tracked headlines and display statements; **Ubuntu** for clean, highly legible body copy; and **Space Mono** for uppercase letter-spaced labels, metrics, and technical metadata.

```yaml
typography:
  display-xl:
    fontFamily: "Space Grotesk"
    fontSize: 64px
    fontWeight: 700
    lineHeight: 70px
    letterSpacing: -1.5px
  display-xl-mobile:
    fontFamily: "Space Grotesk"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.75px
  display-lg:
    fontFamily: "Space Grotesk"
    fontSize: 48px
    fontWeight: 700
    lineHeight: 56px
    letterSpacing: -1px
  display-lg-mobile:
    fontFamily: "Space Grotesk"
    fontSize: 30px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Space Grotesk"
    fontSize: 36px
    fontWeight: 600
    lineHeight: 44px
    letterSpacing: -0.5px
  headline-lg-mobile:
    fontFamily: "Space Grotesk"
    fontSize: 26px
    fontWeight: 600
    lineHeight: 32px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Space Grotesk"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 32px
    letterSpacing: -0.25px
  title-lg:
    fontFamily: "Space Grotesk"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Ubuntu"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0px
  body-md:
    fontFamily: "Ubuntu"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 26px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Ubuntu"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Space Grotesk"
    fontSize: 15px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.25px
  label-md:
    fontFamily: "Space Mono"
    fontSize: 13px
    fontWeight: 700
    lineHeight: 18px
    letterSpacing: 1.5px
  label-sm:
    fontFamily: "Space Mono"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 1.8px
```

## Layout & Spacing

The homepage uses a **Fixed-Max-Width Grid** (`max-w-7xl`, `1280px`) centered on desktop with generous vertical section rhythm and a **Fluid Grid** on mobile (`390px`) and tablet (`768px`). All spacing derives from a strict `4px` / `8px` base unit.

- **Desktop (`>= 1024px`):** 12-column grid, `24px`–`32px` gutters, `96px` vertical section padding.
- **Tablet (`768px`–`1023px`):** 2-column card grids, `24px` gutters, `64px` vertical section padding.
- **Mobile (`< 768px`):** Single-column stack, `16px` gutters, `20px` horizontal page margin, `48px` vertical section padding.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section-sm: 48px
  section: 80px
  section-lg: 112px
  page-margin: 24px
```

## Elevation & Depth

Hierarchy on near-black `#05070D` is achieved through **Glassmorphism** and **Fine 1px Borders** rather than heavy drop shadows:

- **Glass Cards:** Translucent `surface-container/60` paired with `backdrop-blur-md` and a crisp `1px` `border-outline-variant` hairline.
- **Hover Elevation:** Cards subtly brighten their border toward `electric-blue/50` or `cyan-glow/50` and lift `2px` (`-translate-y-0.5`) with a soft ambient glow (`shadow-glow-blue`).
- **Sticky Navigation:** Frosted obsidian glass (`bg-background/80 backdrop-blur-xl`) separated by a `1px` bottom border (`border-outline-variant/60`).

## Shapes

Modern, architectural geometry with clean rounded corners. Primary buttons and tags use pill or crisp medium radii; large showcase cards use generous `16px`–`24px` corners.

```yaml
rounded:
  sm: 6px
  DEFAULT: 10px
  md: 14px
  lg: 20px
  xl: 28px
  full: 9999px
```

## Motion & Micro-interaction

Motion feels crisp, fluid, and engineered. Hover states respond immediately; scroll-triggered reveals and hero mesh animations move with smooth cubic-bezier deceleration. Honor `prefers-reduced-motion` and animate only `transform`, `opacity`, and color/border properties.

```yaml
motion:
  state-change:
    duration: 180ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  card-hover:
    duration: 240ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-enter:
    duration: 450ms
    delay: 0ms
    timingFunction: cubic-bezier(0.16, 1, 0.3, 1)
```

## Voice & Content Strategy

- **Tone of Voice:** Confident, direct, and technically sharp. Avoid empty buzzwords; speak in concrete outcomes ("We engineer digital experiences beyond limits").
- **Capitalisation:** Title Case for major headings and navigation links; UPPERCASE with wide tracking (`label-md` / `label-sm`) for section eyebrows and category tags; Sentence case for body copy and FAQ answers.
- **Currency & Metrics:** Always display pricing in **USD** (`$`). Never fabricate client counts, satisfaction percentages, or fake reviewer names.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Accordion** → `@components/accordion.html` — `accordion-single`, `accordion-group`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
