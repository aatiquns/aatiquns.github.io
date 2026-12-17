---
name: "Atiq Solarpunk Dark"
description: "Dedicated dark-mode minimalist solarpunk design system pairing nocturnal forest moss surfaces with moonlit botanical greens, deep ocean blues, and warm solar-amber accents."
---

## Overview

**Atiq Solarpunk Dark** is a dedicated dark-mode design system for **Abdullah Atiq**'s Information Systems portfolio, crafted as the nocturnal counterpart to *Atiq Solarpunk*. Rather than inverting light surfaces or adopting neon cyberpunk tropes, it draws from moonlit botanical architecture—deep moss-charcoal grounds, soft sage-leaf primaries, clear night-sky cyan highlights, and warm solar-amber accents.

- **Style:** Nocturnal Minimalist Solarpunk & Tactile Bento. Calm, low-glare dark surfaces (`#121412` → `#1E201E`) paired with 1px botanical-slate ghost borders (`#414942`) and clear typographic hierarchy.
- **Audience:** Technical recruiters, IT Governance / System Analysis leads, and users preferring a comfortable low-light reading experience.
- **Do's & Don'ts:**
  - **Do** build depth through tonal surface stepping (`dark-surface` `#121412` → `dark-surface-container-low` `#1A1C1A` → `dark-surface-container-high` `#282A28`) and 1px `dark-outline-variant` borders.
  - **Do** pair every dark surface with its matching `dark-on-*` token (`>= 4.5:1` WCAG AA contrast) and keep solar-amber accents restrained to badges, icons, and micro-highlights.
  - **Don't** use pure `#000000` backgrounds, neon-green glows, harsh `#FFFFFF` text on dark cards, or `backdrop-blur` glassmorphism.

## Colors

The dark palette anchors on deep nocturnal moss (`#121412`) with stepped charcoal-botanical containers (`#1A1C1A` to `#282A28`). **Moonlit Moss** (`#A1D2AC`) serves as the primary action color, **Night Sky Cyan** (`#8FCFF3`) and **Sky Dusk** (`#0C2938`) highlight frameworks and interactive chips, and **Solar Amber** (`#F2B705` / `#2D240B`) provides warm solarpunk accents.

- **Primary (Moonlit Moss):** High-legibility sage green (`#A1D2AC`) paired with deep forest ink (`#08381D`) for primary buttons and active indicators.
- **Secondary (Night Sky Cyan):** Crisp cyan (`#8FCFF3`) and deep ocean container (`#015978`) for links, framework tags, and secondary actions.
- **Tertiary (Cerulean Glow):** Soft cerulean (`#99CBFF`) and deep cerulean container (`#003C63`) for supporting metadata and status chips.
- **Solarpunk Dark Accents:** `sun-amber` (`#F2B705`), `sun-surface` (`#2D240B`), `sun-on-surface` (`#FFE599`), `wood-amber` (`#C99A72`), `leaf-sprout` (`#6C9B78`), and `sky-dusk` (`#0C2938`).

```yaml
colors:
  sun-amber: "#F2B705"
  sun-surface: "#2D240B"
  sun-on-surface: "#FFE599"
  wood-amber: "#C99A72"
  leaf-sprout: "#6C9B78"
  sky-dusk: "#0C2938"
  dark:
    primary: "#A1D2AC"
    on-primary: "#08381D"
    primary-container: "#144226"
    on-primary-container: "#7FAF8A"
    secondary: "#8FCFF3"
    on-secondary: "#003549"
    secondary-container: "#015978"
    on-secondary-container: "#C3E8FF"
    tertiary: "#99CBFF"
    on-tertiary: "#003354"
    tertiary-container: "#003C63"
    on-tertiary-container: "#CFE5FF"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#121412"
    on-background: "#E2E3DF"
    surface: "#121412"
    surface-dim: "#121412"
    surface-bright: "#383A37"
    surface-container-lowest: "#0D0F0D"
    surface-container-low: "#1A1C1A"
    surface-container: "#1E201E"
    surface-container-high: "#282A28"
    surface-container-highest: "#333533"
    on-surface: "#E2E3DF"
    surface-variant: "#414942"
    on-surface-variant: "#C1C9BF"
    outline: "#8B938A"
    outline-variant: "#414942"
    inverse-surface: "#E2E3DF"
    inverse-on-surface: "#2F312F"
    inverse-primary: "#3B6848"
```

## Typography

Retains the **Ubuntu** and **Red Hat Mono** pairing from the core portfolio system so light and dark modes share identical typographic rhythm, hierarchy, and scannability. Slightly softened `#E2E3DF` (`dark-on-surface`) and `#C1C9BF` (`dark-on-surface-variant`) prevent halation on dark screens.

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

Uses the same **Fixed-Max-Width Bento Grid** (`max-w-6xl`, 1152px–1200px) on desktop (`1280px`) and 8px-based spacing scale (`4px` half-step) with `80px` vertical section rhythm for seamless parity with the light-mode layout.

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

In dark mode, drop shadows lose visibility, so hierarchy is conveyed strictly through **Tonal Surface Stepping** (`dark-surface` `#121412` → `dark-surface-container-low` `#1A1C1A` → `dark-surface-container` `#1E201E` → `dark-surface-container-high` `#282A28`) paired with crisp **1px Ghost Borders** (`dark-outline-variant` `#414942`). Interactive cards brighten one tonal step on hover rather than casting heavy shadows.

## Shapes

**Tactile Bento**: Outer bento modules use `16px` (`rounded-lg`) corners, nested blocks and media frames use `12px` (`rounded-md`), and interactive pills, chips, and primary buttons use `9999px` (`rounded-full`).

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

Calm, understated transitions matching the light-mode system: `150ms` `ease-out` for hover/focus state changes on dark surfaces, and `280ms` decelerating curves for surface entrances. Respects `prefers-reduced-motion`.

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

- **Tone of voice:** Clear, analytical, and grounded in natural Indonesian with standard English IT Governance / System Analysis terminology (`TOGAF 10 ADM`, `STLC`, `RBAC`, `AMI/LED`).
- **Capitalisation:** Sentence case for headings, buttons, and navigation links.
- **Action labels:** Verb-led and outcome-focused (`Lihat Rincian`, `Perbesar Gambar`, `Hubungi Saya`).
- **Metrics:** Always use `tabular-nums` for dates, GPA, and certificate IDs.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
