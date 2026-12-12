---
name: "HMS B2B Operations Design System"
description: "Modern enterprise design system for HMS (Handover Management System — B2B Operations), featuring a white collapsible sidebar, light workspace, and navy blue corporate identity."
---

## Overview

HMS (Handover Management System — B2B Operations) is a high-clarity operational platform for managing B2B handover workflows across Internal, Instan, Reguler SPK, Reguler Manifest, and POD History. The visual direction pairs a crisp white collapsible sidebar and light gray-blue workspace with a deep Navy Blue corporate identity (`#0F2B5B` / `#00163C`), compact spacing, clean typography, and friendly operational ergonomics inspired by modern logistics interfaces.

## Colors

Anchored by Navy Blue (`#00163C` primary, `#0F2B5B` primary-container) for the greeting banner, active navigation indicators, and primary actions, paired with pure white (`#FFFFFF`) sidebar and cards over a cool light workspace (`#EFF4FF` / `#F8F9FF`).

```yaml
colors:
  primary: "#00163C"
  on-primary: "#FFFFFF"
  primary-container: "#0F2B5B"
  on-primary-container: "#D9E2FF"
  secondary: "#3755C3"
  on-secondary: "#FFFFFF"
  secondary-container: "#DDE1FF"
  on-secondary-container: "#001453"
  tertiary: "#001C19"
  on-tertiary: "#FFFFFF"
  tertiary-container: "#00332E"
  on-tertiary-container: "#89F5E7"
  error: "#BF0715"
  on-error: "#FFFFFF"
  error-container: "#FFDAD6"
  on-error-container: "#93000B"
  background: "#F8F9FF"
  on-background: "#0B1C30"
  surface: "#F8F9FF"
  surface-dim: "#CBDBF5"
  surface-bright: "#F8F9FF"
  surface-container-lowest: "#FFFFFF"
  surface-container-low: "#EFF4FF"
  surface-container: "#E5EEFF"
  surface-container-high: "#DCE9FF"
  surface-container-highest: "#D3E4FE"
  on-surface: "#0B1C30"
  surface-variant: "#E1E2ED"
  on-surface-variant: "#44474F"
  outline: "#747780"
  outline-variant: "#C4C6D0"
  inverse-surface: "#213145"
  inverse-on-surface: "#EAF1FF"
  inverse-primary: "#AFC6FF"
  success: "#006E2D"
  on-success: "#FFFFFF"
  success-container: "#7FFC97"
  on-success-container: "#002109"
  warning: "#904D00"
  on-warning: "#FFFFFF"
  warning-container: "#FFDCC3"
  on-warning-container: "#2F1500"
```

## Typography

**Red Hat Display** delivers crisp, modern geometric headings and greeting titles, paired with **Radio Canada Big** for compact, highly legible operational labels and **Source Code Pro** for keyboard shortcuts (`Ctrl + K`) and warehouse codes (`CK1`).

```yaml
typography:
  display-lg:
    fontFamily: "Red Hat Display"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 44px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Red Hat Display"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Red Hat Display"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 32px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Red Hat Display"
    fontSize: 18px
    fontWeight: 700
    lineHeight: 26px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Red Hat Display"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  title-md:
    fontFamily: "Radio Canada Big"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Radio Canada Big"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  body-md:
    fontFamily: "Radio Canada Big"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Radio Canada Big"
    fontSize: 13px
    fontWeight: 600
    lineHeight: 18px
    letterSpacing: 0.1px
  label-md:
    fontFamily: "Radio Canada Big"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.2px
  label-sm:
    fontFamily: "Radio Canada Big"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.25px
  mono-md:
    fontFamily: "Source Code Pro"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0px
```

## Layout & Spacing

The application shell pairs a `240px` white collapsible sidebar with a `60px` top header bar and a compact fluid workspace (`20px` page margin, `16px` card gutters, `20px` section spacing). On smaller viewports (`< 1024px`), the sidebar collapses behind the header toggle and card grids stack cleanly.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 12px
  gutter-lg: 16px
  gutter-xl: 20px
  section: 24px
  page-margin: 20px
```

## Elevation & Depth

Clean tonal separation: pure white (`surface-container-lowest`) sidebar, header, and quick-access/metric cards sit over a light gray-blue (`surface-container-low`) workspace, bounded by crisp `1px` `outline-variant` borders and subtle hover elevation on interactive cards.

## Shapes

Modern enterprise radii: `8px` default for buttons, inputs, and nav items; `12px` for quick-access cards and summary tiles; `16px` for the navy greeting banner; and `9999px` pills for division/warehouse context chips.

```yaml
rounded:
  sm: 6px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  full: 9999px
```

## Motion & Micro-interaction

Snappy `100ms` ease-out transitions on sidebar collapse, quick-access card hover borders, and header context pills.

```yaml
motion:
  state-change:
    duration: 100ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 200ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

Friendly, concise B2B operational copy matching the existing Indonesian/English HMS terminology (`Akses Cepat`, `Ringkasan Handover`, `Total Handover`, `Valid`, `Status lainnya`, `Seluruh periode · sesuai hak akses`, `Pengaturan`, `Audit Trail`). All metrics use `tabular-nums`.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
