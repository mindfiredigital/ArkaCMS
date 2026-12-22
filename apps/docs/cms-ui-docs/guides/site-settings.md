---
id: site-settings
title: Site Settings Guide
sidebar_label: Site Settings
---

# Site Settings Guide

**Site Settings** (`/sites/:siteId/settings`) controls website identity, public live-site publishing, visitor submissions, SEO defaults, content modules, and website deletion.

---

## Accessing Site Settings

1. From **Websites** (`/sites`), open a website workspace.
2. In the **Site Setup** section of the sidebar, click **Site Settings** (requires `manage_settings`).

---

## 1. General Info

- **Logo**: Select or replace the website logo from the **Media library**. It renders wherever the Logo block or `data-cms-site="logo"` is placed and serves as a fallback social sharing image.
- **Public website (`/live/:siteSlug`)**: Toggle whether visitors can browse published pages and posts at `/live/:siteSlug` without signing in. Drafts and author details remain private.
- **Site Display Name & Primary Domain**: Update the public website name and primary domain.
- **Favicon & Browser Icon**: Configure the site's browser icon (`PNG`, `ICO` up to 512KB).
- **Danger Zone**: Privileged users (`manage_settings` or Admin) can permanently delete the website property and all linked pages, posts, media links, and submissions via **Delete Website**.

---

## 2. Domains & SSL

- **Public website**: Enable or disable public access at `/live/:siteSlug` and open the live URL directly when enabled.
- **Accept form messages and comments**: Allow visitors to submit contact forms and post comments. Submissions appear in **Inbox** (`/sites/:siteId/inbox`), and comments only appear on the public website after approval. Requires **Public website** to be enabled.
- **Primary Domain**: Configure the custom domain associated with the website (SSL certificates and DNS verification are managed by your hosting provider).

---

## 3. SEO & Social Defaults

Define fallback metadata used whenever an individual page does not specify its own values:

- **Page Title Template**: Supports `%page%` and `%site%` placeholders (default: `%page% | %site%`).
- **Default Meta Description**: Recommended up to 160 characters.
- **Default Social Share Image URL**: Fallback Open Graph / social preview image URL.

---

## 4. Features & Modules

- **Static Pages Engine**: Always active for managing website pages, URLs, and layouts.
- **Blog**: Toggle long-form blogging on or off. When enabled, the **Blog** setup panel lets you set the blog URL prefix and activate built-in or custom blog types for **Posts** (`/sites/:siteId/posts`).
- **Maintenance Mode**: Redirect public visitors to a Coming Soon / Maintenance splash screen while keeping studio editing available.

---

## Saving Changes

Unsaved modifications enable the **Save Changes** button in the top-right header. Click **Save Changes** to persist updated site metadata.

---

## Next Steps

- [Theme and Styling Guide](/cms-ui/docs/guides/theme-and-styling)
- [Navigation Menus Guide](/cms-ui/docs/guides/navigation-menus)
- [Shared Content Guide](/cms-ui/docs/guides/shared-content)
