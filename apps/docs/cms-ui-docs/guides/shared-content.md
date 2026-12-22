---
id: shared-content
title: Shared Content Guide
sidebar_label: Shared Content
---

# Shared Content Guide

**Shared content** (`/sites/:siteId/design`) manages reusable design sections, post tags, and URL redirects for an individual website. Changes saved in **Shared content** are published immediately with no separate draft state.

---

## Accessing Shared Content

1. From **Websites** (`/sites`), open a website workspace.
2. In the **Site Setup** section of the sidebar, click **Shared content**.

---

## 1. Reusable Sections

Design an HTML and CSS section once and reuse it across pages on the website:

- **Automatic Header & Footer**: Set **Show automatically as** to **Header of every page** or **Footer of every page** to render that section automatically on every page of the site. Only one header and one footer can be active at a time—assigning a new header or footer automatically clears the role from the previous one.
- **Manual Shared Sections**: Leave **Show automatically as** set to **Reusable section** to insert the section manually onto individual pages using the **Shared section** block in the **Page builder**.
- **Starter Templates & Menu Connection**: Use **Use starter header** or **Use starter footer** to populate markup quickly, and use the menu connector to bind a menu from **Navigation Menus** (`data-cms-menu="header-primary"`).
- **Dynamic Site Logo**: Include `data-cms-site="logo"` in a section's HTML to automatically render the logo configured in **Site Settings**.

---

## 2. Tags

Tags group posts across the website's **Posts** section:

1. Open the **Tags** tab in **Shared content**.
2. Enter a tag name and click **Add** (a URL-safe slug is generated automatically).
3. View how many posts currently use each tag, or remove unused tags.

Each tag automatically provides a filtered tag route (for example, `/blog/tag/ai`). Writers can also assign or add tags while authoring posts.

---

## 3. Redirects

Keep existing links working when page or post URLs change:

1. Open the **Redirects** tab in **Shared content**.
2. Enter the **Old address** (for example, `/old-blog`) and the **New address** (for example, `/blog`).
3. Click **Add** to publish the redirect rule immediately for visitors and search engines.

---

## Next Steps

- [Navigation Menus Guide](/cms-ui/docs/guides/navigation-menus)
- [Visual Page Builder Guide](/cms-ui/docs/guides/page-builder)
- [Site Settings Guide](/cms-ui/docs/guides/site-settings)
