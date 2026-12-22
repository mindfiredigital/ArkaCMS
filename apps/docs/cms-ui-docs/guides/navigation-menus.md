---
id: navigation-menus
title: Navigation Menus Guide
sidebar_label: Navigation Menus
---

# Navigation Menus Guide

**Navigation Menus** (`/sites/:siteId/menus`) lets you configure header, footer, mobile, and custom navigation hierarchies for each website in Arka CMS.

---

## Accessing Navigation Menus

1. From **Websites** (`/sites`), select a website to open its workspace.
2. In the **Site Setup** section of the sidebar, click **Navigation Menus**.

---

## Default & Custom Menus

Each website comes with three default menu slots:

| Menu ID          | Display Name                  | Typical Placement                   |
| ---------------- | ----------------------------- | ----------------------------------- |
| `header-primary` | **Header Primary Navigation** | Site header navigation bar          |
| `footer-links`   | **Footer Legal & Resources**  | Site footer link columns            |
| `mobile-nav`     | **Mobile Slide-out Menu**     | Responsive mobile drawer navigation |

You can also create additional menus at any time:

1. Click **Create New Menu** in the selector bar.
2. Enter a menu name (for example, `Sidebar Links`) and click **Create**.
3. Switch between menus using the **Select a menu to edit** dropdown.

---

## Adding Menu Items

The left panel offers two ways to add links to the active menu:

### 1. Add Pages from the Website

- The **Add Pages to Menu** list shows the published and draft pages belonging to the current website (excluding non-page records such as menus, tags, shared sections, redirects, posts, and visitor submissions).
- Select one or more pages via their checkboxes and click **Add Selected Pages to Menu**.
- If a primary menu has nothing saved yet, Arka CMS automatically seeds up to the first five website pages into `header-primary`.

### 2. Add Custom Web Links

- Under **Custom Web Link**, enter a **Link Label** and **URL / Target** (for example, an external URL or anchor).
- Click **Add Custom Link** to append it to the menu.

---

## Ordering, Nesting & Editing Items

In the **Menu Structure** canvas on the right:

- **Reorder items**: Drag and drop an item using its grip handle, or click the **Move up** / **Move down** buttons. Moving a parent item moves all of its nested children together as one block.
- **Nest sub-items**: Use the **Nest under the link above** (`IndentIncrease`) and **Move out (un-nest)** (`IndentDecrease`) controls to create dropdown hierarchies up to 2 levels deep.
- **Edit item details**: Click **Details** on any item to edit its **Navigation Label** (and **URL / Target** for custom links). For page links, the page path is managed from **Pages** (`/sites/:siteId/pages`).
- **Remove items**: Click the delete icon on an item to remove it (any child items are promoted one level rather than silently discarded).

---

## Saving & Publishing Menus

- Unsaved edits display an **Unsaved changes** badge in the page header.
- Click **Save Menu** to persist your menu definitions and items on the website (`kind: 'menus'`). Saving automatically publishes the menu so both the live website (`/live/:siteSlug`) and **Shared content** header/footer sections (`data-cms-menu`) reflect the latest links immediately.

---

## Next Steps

- [Shared Content Guide](/cms-ui/docs/guides/shared-content)
- [Visual Page Builder Guide](/cms-ui/docs/guides/page-builder)
- [Site Settings Guide](/cms-ui/docs/guides/site-settings)
