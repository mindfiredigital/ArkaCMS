---
id: user-journeys
title: Core User Journeys
sidebar_label: User Journeys
---

# Arka CMS User Journeys

This guide documents the primary end-to-end user journeys verified across **Arka CMS** (`apps/cms-ui`) through Playwright E2E and accessibility (`axe-core` WCAG 2.1 AA) test suites.

---

## 1. Authentication & Password Recovery Journey

**Routes**: `/login`, `/forgot-password`, `/request-access`, `/access-denied`

1. **Unauthenticated Redirect**: Visiting a protected route (such as `/sites`) without an active session redirects the user to `/login`.
2. **Form Validation & Error Feedback**: Submitting an empty form or invalid credentials keeps the user on `/login` and displays inline validation or server error messages.
3. **Sign-In**: Submitting valid credentials authenticates the session via `POST /api/v1/auth/login` and navigates into the workspace.
4. **Password Reset**: From `/forgot-password`, users can request a reset link (`POST /api/v1/auth/forgot-password`), view confirmation or error states, and return to `/login`.

---

## 2. Multi-Site Command Center & Workspace Navigation Journey

**Routes**: `/sites`, `/sites/:siteId/*`

1. **Site Discovery**: The dashboard (`/sites`) lists configured websites in Grid or List view (`All Websites`).
2. **Entering a Site Workspace**: Selecting a site card (via pointer click or keyboard `Enter`) opens the scoped workspace (`/sites/:siteId`).
3. **Section Switching**: From the workspace sidebar, editors navigate across **Posts**, **Pages**, **Media**, **Menus**, **Inbox**, **Settings**, and **Developer Schemas** (`/sites/:siteId/developer/schemas`).

---

## 3. Content & Page Authoring Lifecycle Journey

**Routes**: `/collections/:schemaSlug`, `/sites/:siteId/pages`, `/sites/:siteId/pages/:pageId`

1. **Collection Inspection**: Navigating to a collection opens its entry cards/rows with draft and published status indicators.
2. **Metadata Editing (`PageSideDrawer`)**: Opening an entry launches the accessible `PageSideDrawer` dialog (`role="dialog"`), where editors modify fields such as Page Title and slug.
3. **Save Draft**: Clicking **Save Draft** persists changes (`PUT` / `PATCH /api/v1/content/pages`) while keeping the draft unpublished.
4. **Publish Live**: Clicking **Publish Live** transitions the entry state to `Published Live` for delivery through the backend API.

---

## 4. Governance, Security & Error Handling Journey

**Routes**: `/users`, `/users/roles`, `/users/mfa-requests`, `/security`, `/audit-logs`, `/media`, `*` (404)

1. **Access & Audit Oversight**: Administrators manage users, roles, MFA reset requests, security settings, central media assets, and immutable audit logs without uncaught runtime errors.
2. **Fallback & Recovery Pages**:
   - Unknown routes render the **404 Page Not Found** view with a **Back to Dashboard** recovery button.
   - Unauthorized access displays **Access Denied** (with optional custom error message) and a **Return to Login** action.
3. **Accessibility Compliance**: Public and authenticated views expose a `Skip to main content` link targeting `main#main-content`, keep document titles synchronized per route, respect `prefers-reduced-motion`, and pass WCAG 2.1 AA checks.

---

## Running E2E Verification Locally

Run the full Playwright end-to-end suite for the `arka-cms` package:

```bash
pnpm --filter arka-cms run test:e2e
```
