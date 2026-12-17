---
name: "Atiq Solarpunk"
description: "Minimalist solarpunk design system blending sunlit botanical warmth with structured Information Systems precision."
---

## Overview

**Atiq Solarpunk** is a minimalist solarpunk design system crafted for **Abdullah Atiq**, a fresh graduate in Information Systems specializing in **IT Governance** and **System Analysis**. Designed primarily for job recruiters, it balances organic calm—sunlit parchment surfaces, forest moss greens, and crisp ocean/sky blues—with analytical clarity, clean grids, and effortless scannability.

- **Style:** Minimalist Solarpunk & Tactile Bento. Technology and nature coexist harmoniously—combining botanical greenery, clear sky/ocean blues, and sunlit warmth without visual clutter or neon clichés.
- **Audience:** Hiring managers, HR recruiters, and IT Governance / System Analysis leads evaluating problem-solving depth, structured thinking, and project impact.
- **Do's & Don'ts:**
  - **Do** use generous whitespace (`Airy Editorial` rhythm), 1px ghost borders (`outline-variant`), and tonal surface layering (`surface` → `surface-container-low` → `sky-mist`).
  - **Do** pair every surface with its matching `on-` token and keep body copy concise (45–75 characters per line).
  - **Don't** use neon greens, dark cyberpunk glows, purple-blue gradients, `backdrop-blur` glassmorphism, or decorative `01/02/03` badges.

## Colors

The palette draws from sunlit coastal-botanical architecture: warm parchment (`#F9FAF5`) as the primary canvas, deep Forest Moss (`#144226` / `#2D5A3C`) for primary authority, and **Ocean & Sky Blue** (`#1B6585` / `#C3E8FF` / `#E3F3FF`) for interactive highlights, metadata tags, and airy visual contrast. **Sun Yellow** (`#F2B705`) and **Wood Brown** (`#7A4E2D`) serve as small complementary accents evoking natural sunlight and warm timber.

- **Primary:** Forest Moss — communicates reliability, sustainable growth, and governance rigor.
- **Secondary (Ocean & Sky Blue):** Deep Ocean (`#1B6585`) & Clear Sky (`#C3E8FF`) — brings openness, technological clarity, and fresh contrast to chips, accents, and secondary surfaces.
- **Tertiary:** Deep Cerulean (`#004A78` / `#CFE5FF`) — supports status pills, framework tags, and callout surfaces.
- **Complementary Accents (Pelengkap Kecil):** Sun Yellow (`#F2B705` / `#FFEFD4`) and Wood Brown (`#7A4E2D` / `#4B2709`) — used sparingly on small icons, subtle borders, and micro-highlights.

```yaml
colors:
  solar-amber: "#D98A2B"
  sun-yellow: "#F2B705"
  sun-glow: "#FFEFD4"
  sun-ink: "#5B4300"
  wood-brown: "#7A4E2D"
  wood-bark: "#4B2709"
  leaf-sprout: "#6C9B78"
  ocean-blue: "#1B6585"
  sky-blue: "#73B3D7"
  sky-mist: "#E3F3FF"
  light:
    primary: "#144226"
    on-primary: "#FFFFFF"
    primary-container: "#2D5A3C"
    on-primary-container: "#9ED0AA"
    secondary: "#1B6585"
    on-secondary: "#FFFFFF"
    secondary-container: "#C3E8FF"
    on-secondary-container: "#003549"
    tertiary: "#004A78"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#CFE5FF"
    on-tertiary-container: "#001D34"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#F9FAF5"
    on-background: "#1A1C1A"
    surface: "#F9FAF5"
    surface-dim: "#D9DAD6"
    surface-bright: "#F9FAF5"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F3F4EF"
    surface-container: "#EDEEE9"
    surface-container-high: "#E7E9E4"
    surface-container-highest: "#E2E3DE"
    on-surface: "#1A1C1A"
    surface-variant: "#DDE5DB"
    on-surface-variant: "#414942"
    outline: "#717971"
    outline-variant: "#C1C9BF"
    inverse-surface: "#2E312E"
    inverse-on-surface: "#F0F1EC"
    inverse-primary: "#A1D2AC"
  dark:
    primary: "#A1D2AC"
    on-primary: "#08381D"
    primary-container: "#144226"
    on-primary-container: "#7FAF8A"
    secondary: "#8FCEF3"
    on-secondary: "#003549"
    secondary-container: "#015979"
    on-secondary-container: "#C3E8FF"
    tertiary: "#99CBFF"
    on-tertiary: "#003355"
    tertiary-container: "#003C63"
    on-tertiary-container: "#CFE5FF"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#111411"
    on-background: "#E2E3DE"
    surface: "#111411"
    surface-dim: "#111411"
    surface-bright: "#373A37"
    surface-container-lowest: "#0C0F0C"
    surface-container-low: "#1A1C1A"
    surface-container: "#1E201E"
    surface-container-high: "#282B28"
    surface-container-highest: "#333532"
    on-surface: "#E2E3DE"
    surface-variant: "#414942"
    on-surface-variant: "#C1C9BF"
    outline: "#8B938A"
    outline-variant: "#414942"
    inverse-surface: "#E2E3DE"
    inverse-on-surface: "#2E312E"
    inverse-primary: "#3B6848"
```

## Typography

The system centers on **Ubuntu** (as requested) for both display headlines and body copy, giving the portfolio a human, approachable, yet technically grounded voice. **Red Hat Mono** is paired for system identifiers, framework tags (e.g., `COBIT 2019`, `BPMN 2.0`), and tabular metrics.

```yaml
typography:
  display-lg:
    fontFamily: "Ubuntu"
    fontSize: 48px
    fontWeight: 700
    lineHeight: 56px
    letterSpacing: -0.75px
  display-lg-mobile:
    fontFamily: "Ubuntu"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Ubuntu"
    fontSize: 34px
    fontWeight: 700
    lineHeight: 42px
    letterSpacing: -0.5px
  headline-lg-mobile:
    fontFamily: "Ubuntu"
    fontSize: 26px
    fontWeight: 700
    lineHeight: 32px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Ubuntu"
    fontSize: 24px
    fontWeight: 500
    lineHeight: 32px
    letterSpacing: -0.2px
  title-lg:
    fontFamily: "Ubuntu"
    fontSize: 20px
    fontWeight: 500
    lineHeight: 28px
    letterSpacing: 0px
  title-md:
    fontFamily: "Ubuntu"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 24px
    letterSpacing: 0.1px
  body-lg:
    fontFamily: "Ubuntu"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0px
  body-md:
    fontFamily: "Ubuntu"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Ubuntu"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Ubuntu"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.25px
  mono-sm:
    fontFamily: "Red Hat Mono"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.2px
```

## Layout & Spacing

The portfolio uses a **Fixed-Max-Width Bento Grid** (`max-w-6xl`, 1152px–1200px) on desktop (`1280px`) with generous airy editorial section spacing (`80px`–`96px` vertical rhythm) so recruiters can scan the hero, featured **Integrated Operational System** case study, supporting projects, and governance competencies without visual fatigue.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 80px
  page-margin: 48px
```

## Elevation & Depth

Hierarchy relies on **Tonal Layers** paired with **1px Ghost Borders** (`outline-variant` at subtle opacity) and minimal, diffused ambient shadows on interactive bento modules. Cards sit on `surface-container-lowest` (`#FFFFFF`) or `surface-container-low` (`#F3F4EF`) over the warm `surface` (`#F9FAF5`) ground.

## Shapes

**Tactile Bento**: Outer bento modules use `16px` (`rounded-lg`) corners, inner media and nested blocks step down to `12px` (`rounded-md`), and interactive pill buttons and capability chips use `9999px` (`rounded-full`) for an organic, approachable silhouette.

```yaml
rounded:
  sm: 8px
  DEFAULT: 12px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Motion is calm, natural, and understated. Hover states on bento cards and links respond within `150ms` with subtle color or 2px upward translation, while section entrances decelerate smoothly. Nothing loops or distracts from reading.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 280ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Clear, analytical, and grounded—confident without buzzwords. Written in natural Indonesian with standard English IT Governance / System Analysis terms (`IT Governance`, `System Analyst`, `COBIT 2019`, `BPMN`, `Integrated Operational System`).
- **Capitalisation:** Sentence case for headings, buttons, and navigation links.
- **Action labels:** Verb-led and outcome-focused (e.g., `Lihat Studi Kasus`, `Unduh CV`, `Hubungi via Email`).
- **Metrics:** Always use `tabular-nums` for project impact figures, timelines, and percentages.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
