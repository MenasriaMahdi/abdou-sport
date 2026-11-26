---
name: "Abdou Sport Atelier"
description: "A refined athletic and fashion footwear design system tailored for modern e-commerce with bilingual French and Arabic support, high-contrast dark neutrals, and vibrant energetic orange highlights."
---

## Overview

Abdou Sport Atelier is a contemporary retail design system celebrating 30 years of footwear mastery. Designed for a heritage Algerian family business expanding into high-touch omnichannel e-commerce, it merges athletic precision with editorial luxury. The design system prioritizes high-contrast visual storytelling, bold typographic headlines, tactile product cards, intuitive inventory/size selection, and seamless checkout optimized for local market realities (including Wilaya logistics and Cash on Delivery).

The visual language balances deep obsidian/charcoal foundations (`#0F1115`), crisp off-white gallery backdrops (`#F8F9FA`), and a disciplined warm solar orange (`#E04F16`) for active triggers, cart actions, and badges.

## Colors

The palette establishes authority and high-fashion sport energy. The primary neutral anchors the brand with deep charcoal and midnight tones, while solar orange acts as the energetic performance catalyst.

- **Primary:** Deep midnight charcoal representing stability, heritage, and modern athletic elegance.
- **Accent:** Restrained athletic solar orange reserved for active callouts, CTA triggers, sale flags, and cart indicators.
- **Surface:** Gallery off-white and pure whites for clean editorial product separation.

```yaml
colors:
  accent: "#E04F16"
  accent-hover: "#C43E0B"
  accent-soft: "#FFECE5"
  neutral-dark: "#0F1115"
  neutral-charcoal: "#1A1D24"
  neutral-muted: "#5B6271"
  neutral-border: "#E2E5E9"
  neutral-surface: "#F8F9FA"
  neutral-card: "#FFFFFF"
  success: "#1B8755"
  warning: "#D97706"
  error: "#DC2626"
  light:
    primary: "#0F1115"
    on-primary: "#FFFFFF"
    surface: "#F8F9FA"
    on-surface: "#0F1115"
    surface-card: "#FFFFFF"
    on-surface-card: "#1A1D24"
    surface-container: "#F1F3F5"
    on-surface-container: "#2B303A"
  dark:
    primary: "#FFFFFF"
    on-primary: "#0F1115"
    surface: "#0F1115"
    on-surface: "#F8F9FA"
    surface-card: "#1A1D24"
    on-surface-card: "#FFFFFF"
    surface-container: "#232730"
    on-surface-container: "#E2E5E9"
```

## Typography

Pairing **Wix Madefor Display** for bold, architectural headlines with **Instrument Sans** for neutral, hyper-legible e-commerce and administrative data tables. Numerical data utilizes `tabular-nums` throughout.

```yaml
typography:
  display-xl:
    fontFamily: "Wix Madefor Display"
    fontSize: 48px
    fontWeight: 800
    lineHeight: 56px
    letterSpacing: -1px
  display-xl-mobile:
    fontFamily: "Wix Madefor Display"
    fontSize: 32px
    fontWeight: 800
    lineHeight: 38px
    letterSpacing: -0.5px
  display-lg:
    fontFamily: "Wix Madefor Display"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 44px
    letterSpacing: -0.75px
  display-lg-mobile:
    fontFamily: "Wix Madefor Display"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Wix Madefor Display"
    fontSize: 30px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.5px
  headline-lg-mobile:
    fontFamily: "Wix Madefor Display"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 30px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Wix Madefor Display"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: -0.25px
  headline-sm:
    fontFamily: "Wix Madefor Display"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Instrument Sans"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Instrument Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.25px
  label-md:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.5px
  label-sm:
    fontFamily: "Instrument Sans"
    fontSize: 11px
    fontWeight: 600
    lineHeight: 14px
    letterSpacing: 0.5px
```

## Layout & Spacing

A structured 12-column grid layout accommodating full-bleed lifestyle banners, 4-column product grids on desktop (collapsing to 2-column or 1-column on mobile devices), and a clean 260px administrative navigation sidebar. Spacing is anchored to an 8px modular baseline scale.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 64px
  page-margin: 24px
```

## Elevation & Depth

Surfaces rely on subtle tonal segregation, thin clean hairlines (`#E2E5E9`), and crisp low-blur ambient shadows (`0 8px 24px rgba(15, 17, 21, 0.06)`). No glassy heavy blurs or excessive gradients. Elevated cards lift slightly on hover with subtle translations.

## Shapes

Refined modern corners: tight 6px and 8px radii for inputs, chips, and buttons; gentle 12px to 16px radii for product showcases, promotional cards, and admin data panels.

```yaml
rounded:
  sm: 4px
  DEFAULT: 8px
  md: 10px
  lg: 14px
  xl: 20px
  full: 9999px
```

## Motion & Micro-interaction

Interactions are crisp, direct, and sporty. Hover effects on product thumbnails reveal secondary angles with subtle cross-fades (180ms ease-out). Add-to-cart triggers and drawer transitions feel responsive without lag.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: cubic-bezier(0.16, 1, 0.3, 1)
  drawer-slide:
    duration: 240ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  card-hover:
    duration: 180ms
    delay: 0ms
    timingFunction: ease-out
```

## Voice & Content Strategy

The voice of Abdou Sport is trustworthy, passionate about footwear craftsmanship, and energetic.
- **Tone:** Authoritative yet approachable, celebrating 30 years of serving Algerian families and athletes.
- **Language:** Primary French ("Panier", "Commander", "Pointure", "Livraison Rapide"), ready for Arabic RTL toggle ("عَبْدُو سبور").
- **Currency:** Explicitly formatted as "DZD" with tabular numerals (e.g. `14 500 DZD`).
- **Logistics Clarity:** Clear distinction between 58 Wilayas, stop-desk pick-up, home delivery, and Cash on Delivery (COD / Paiement à la livraison).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html`: `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html`: `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html`: `input-field-text`, `input-field-icon`
- **Table** → `@components/table.html`: `table-standard`, `table-interactive`, `table-selectable`
- **Tabs** → `@components/tabs.html`: `tabs-horizontal`, `tabs-with-icon`
