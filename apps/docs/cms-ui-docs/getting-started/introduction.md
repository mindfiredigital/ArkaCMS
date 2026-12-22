---
id: introduction
title: Introduction to Arka CMS
sidebar_label: Introduction
---

# Introduction to Arka CMS

Arka CMS is the visual studio and content administration interface built directly on top of the Agentic Headless CMS. It transforms a decoupled, API-first headless backend into a complete content management experience for editors, marketers, and developers.

While traditional headless CMS solutions force content teams to work with raw form fields or rely on developers for layout adjustments, Arka CMS combines the flexibility of headless content schemas with visual drag-and-drop page composition.

---

## Built on Top of Headless CMS

Arka CMS is not an isolated tool; it natively integrates with the Agentic Headless CMS core architecture:

### Websites, Pages & Schema Integration

Arka CMS organizes content around **Websites** (`/sites`), where each website workspace provides dedicated screens for **Pages** (`/sites/:siteId/pages`), **Posts** (`/sites/:siteId/posts`), **Inbox** (`/sites/:siteId/inbox`), **Media library** (`/sites/:siteId/media`), **Navigation Menus**, **Shared content**, **Theme & Styling**, **Site Settings**, **Schema Builder**, and **Layout blocks**:

- **Field Definitions**: Supports single-line and multi-line text, rich text (Tiptap), numbers, booleans, dropdown selections, URLs, and media attachments.
- **Validation Rules**: Runtime schema validation is enforced via Zod contracts on both the client and server.
- **Per-Website Content & Schemas**: Manage website pages, posts, and reusable structured schemas per site with independent draft and published states.

### Dual-Builder Architecture

To maintain architectural separation of concerns, Arka CMS implements a dual-builder pattern:

1. **Structured Schema Layer (PageSideDrawer)**
   - Content fields defined in **Schema Builder** (`/sites/:siteId/developer/schemas`) are entered through structured input drawers and stored as normalized JSON in PostgreSQL.
   - This structured data remains decoupled from presentation, ready for consumption by external frontends (Next.js), mobile applications, and AI agents via REST and MCP servers.

2. **Visual Presentation Layer (Page builder / GrapesJS Canvas)**
   - For website pages and landing layouts, editors design pages visually in **Page builder** (`/sites/:siteId/pages/:pageId`) using GrapesJS inside an isolated iframe.
   - The visual builder reads each page's structured schema definitions and provides dynamic tokens (such as `{{title}}`, `{{author}}`, and `{{excerpt}}`) that automatically hydrate with live site entry data.

---

## Core Capabilities

### Visual Page Builder

- Drag-and-drop canvas with pre-built production blocks (Hero, Feature Grid, Pricing, CTA, Testimonials).
- Responsive breakpoint switcher supporting Desktop (100%), Tablet (768px), and Mobile (320px).
- Element-level style inspector for typography, dimensions, spacing, flexbox, borders, and shadows.

### Centralized Media Library

- Manage images, videos, and documents with folder organization and search.
- Integrated directly into the visual page builder through the Media Asset Picker modal.

### Automated Snapshots and Rollback

- Point-in-time version history snapshots stored in PostgreSQL.
- Review past revisions with side-by-side comparison and perform one-click rollbacks.

### Tamper-Evident Audit Logs

- Immutable audit log tracking every login, schema modification, content update, and publication event.
- Includes actor identity, IP address, timestamp, and payload diffs for compliance.

### Enterprise Access Control and MFA

- Cookie-based session authentication with TOTP Multi-Factor Authentication.
- Role-Based Access Control (RBAC) with fine-grained capabilities (`manage_users`, `manage_content`).

---

## Next Steps

- [Installation and Setup](/cms-ui/docs/getting-started/installation)
- [Visual Page Builder Guide](/cms-ui/docs/guides/page-builder)
- [Navigation Menus Guide](/cms-ui/docs/guides/navigation-menus)
- [Shared Content Guide](/cms-ui/docs/guides/shared-content)
- [Theme and Styling Guide](/cms-ui/docs/guides/theme-and-styling)
- [Site Settings Guide](/cms-ui/docs/guides/site-settings)
- [Schema Builder Guide](/cms-ui/docs/guides/schema-builder)
- [Media Library Guide](/cms-ui/docs/guides/media-library)
- [Version History and Rollback](/cms-ui/docs/guides/version-history)
- [Audit Logs and Governance](/cms-ui/docs/guides/audit-logs)
- [Access Control and RBAC](/cms-ui/docs/guides/access-control)
