---
id: theme-and-styling
title: Theme and Styling Guide
sidebar_label: Theme & Styling
---

# Theme and Styling Guide

**Theme & Styling** (`/sites/:siteId/theme`) provides a split-screen design studio for customizing a website's colors, typography, layout dimensions, custom CSS, and reusable theme templates with a live interactive website preview.

---

## Accessing Theme & Styling

1. From **Websites** (`/sites`), open a website workspace.
2. In the **Site Setup** section of the sidebar, click **Theme & Styling** (requires the `manage_settings` capability).

---

## Live Interactive Preview

The right-hand preview pane renders your actual website pages inside an isolated iframe as you adjust theme settings:

- **Page Navigation**: Switch between any page on the website using the page dropdown, or navigate using the **Back**, **Forward**, and **Home (`/`)** controls.
- **Responsive Viewports**: Toggle between **Desktop (100%)**, **Tablet (768px)**, and **Mobile (390px)** views.

---

## Configuration Tabs

### 1. Themes (Presets & Custom Templates)

- **Curated Templates**: Choose from 10 built-in presets (`Modern Minimal`, `Editorial Serif`, `Dark Tech`, `Vibrant Studio`, `Nordic Slate`, `Neo-Brutalist`, `Luxury Atelier`, `Midnight Cyberpunk`, `Fintech Enterprise`, and `Warm Journal`).
- **Search & Category Filters**: Filter templates by `All Styles`, `Custom`, `Curated`, `Minimal`, `Editorial`, `Dark Mode`, `Vibrant`, `Corporate`, `Luxury`, or `Brutalist`.
- **Custom Themes**: Click **Create Theme** (or **Save Current as New** / **Duplicate**) to build, edit, or delete custom reusable theme templates for the site.
- **Import & Export JSON**: Export any preset or custom theme as a portable `*-theme.json` file, or import a theme JSON file directly into your site's library.

### 2. Colors

Fine-tune the site's six core color tokens:

- **Primary Brand Color** (`primary`)
- **Secondary Accent** (`accent`)
- **Page Background** (`background`)
- **Card & Header Surface** (`surface`)
- **Primary Text** (`text`)
- **Muted Text** (`muted`)

### 3. Typography

- **Headings Font Family**: Modern Sans (Inter / System), Literary Serif (Merriweather), Display Serif (Playfair), or Monospace (JetBrains Mono).
- **Body Font Family**: System Sans-Serif, Editorial Serif (Source Serif 4), Roboto Clean, or Inter Sans.
- **Base Font Size**: `14px`, `16px`, or `18px`.

### 4. Layout

- **Corner Rounding (Border Radius)**: `0px` (None), `4px` (Small), `8px` (Medium), `12px` (Large), or `9999px` (Full).
- **Max Container Width**: `1024px` (Narrow), `1200px` (Standard), or `1440px` (Wide).

### 5. CSS

Write custom CSS rules in the **CSS** tab to inject site-wide styling overrides into the rendered page header.

---

## Per-Page Theme Overrides

Individual pages can configure a page-level theme override inside **PageSideDrawer** (**Theme & Page Styling**) using three modes:

- **Inherit**: Uses the website's active **Theme & Styling** configuration.
- **Preset**: Applies a specific preset or custom template to that page only.
- **Custom**: Overrides primary, accent, and background colors for that page.

If any pages have per-page overrides, **Theme & Styling** displays a banner listing those pages and offers a **Reset now** action (publishing a site-wide theme also alerts you about overridden pages).

---

## Saving & Publishing

Click **Save & Publish Theme** in the header to persist the active theme (`kind: 'theme'`) and apply it across your site's preview and live website. Click **Reset** to revert to **Modern Minimal**.

---

## Next Steps

- [Shared Content Guide](/cms-ui/docs/guides/shared-content)
- [Site Settings Guide](/cms-ui/docs/guides/site-settings)
- [Visual Page Builder Guide](/cms-ui/docs/guides/page-builder)
