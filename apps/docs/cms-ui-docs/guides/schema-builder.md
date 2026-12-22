---
id: schema-builder
title: Schema Builder Guide
sidebar_label: Schema Builder
---

# Schema Builder Guide

**Schema Builder** (`/sites/:siteId/developer/schemas`) allows developers and administrators to inspect, create, edit, and delete structured content schemas attached to a website's pages without altering existing database records.

---

## Accessing Schema Builder

1. From **Websites** (`/sites`), open a website workspace.
2. In the **Developer Studio** section of the sidebar (available to `admin`, `super_admin`, `developer`, and `designer` roles with `manage_settings`), click **Schema Builder**.

---

## Inspecting Website Schemas

The **Schema Builder** table aggregates all custom schemas attached to the current website's pages and displays:

- **Schema Name**: Human-readable display name and API identifier (`slug`).
- **Entry Type**:
  - **Single-Entry**: One structured data object per page section (for example, a hero banner or CEO statement).
  - **Multi-Entry (Repeatable)**: A repeatable list of items (for example, feature cards, FAQs, or team members).
- **Fields Defined**: Summary of the schema's configured fields.
- **Assigned To Pages**: Which pages on the site currently reference the schema.

---

## Creating or Editing a Schema

Click **Create New Schema** (or **Edit** on an existing schema row) to open the **Schema Builder** drawer:

### 1. Schema Information

- **Schema Display Name**: Human-readable title (for example, `Feature Cards Grid`).
- **Schema API Identifier (Slug)**: Automatically generated snake-case API identifier (for example, `feature_cards_grid`), editable when needed.
- **Description**: Optional summary of the schema's purpose.
- **Entry Type**: Choose between **Single-Entry** and **Multi-Entry (Repeatable)**.

### 2. Defining Fields

Each field inside a schema specifies:

- **Display Name**
- **API ID** (snake-case key used in structured JSON and dynamic tokens)
- **Data Type**
- **Required** flag

Supported field types in **Schema Builder**:

| Field Type         | Data Type  | Purpose                                         |
| ------------------ | ---------- | ----------------------------------------------- |
| **Text Input**     | `text`     | Short single-line text, titles, or labels       |
| **Textarea**       | `textarea` | Multi-line plain text summaries or descriptions |
| **Rich Text**      | `richtext` | Formatted long-form content                     |
| **Numeric Value**  | `number`   | Numbers, prices, counts, or order values        |
| **Toggle Switch**  | `boolean`  | True/false flags                                |
| **Media Picker**   | `media`    | Asset selected from the **Media library**       |
| **URL Link**       | `url`      | Web links and external target URLs              |
| **Select Choices** | `select`   | Predefined choice values                        |

---

## Connecting Schemas to Pages & Layout Blocks

- **Structured Data Entry**: Editors fill out schema fields for a page inside the **PageSideDrawer** without touching HTML or CSS.
- **Visual Binding**: In the **Page builder** (`/sites/:siteId/pages/:pageId`), schema fields can be bound to canvas components using dynamic tokens (such as `{{title}}` or repeatable blocks), and **Layout blocks** (`/sites/:siteId/developer/templates`) shows each page's visual layout block alongside its bound schemas.

---

## Deleting a Schema

Click the delete button on any schema row to open the confirmation dialog. If the schema is attached to one or more pages, the dialog warns how many pages will have that schema structure removed before confirming deletion.

---

## Next Steps

- [Visual Page Builder Guide](/cms-ui/docs/guides/page-builder)
- [Media Library Guide](/cms-ui/docs/guides/media-library)
- [Site Settings Guide](/cms-ui/docs/guides/site-settings)
