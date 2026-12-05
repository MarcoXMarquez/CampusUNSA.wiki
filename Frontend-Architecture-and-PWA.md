# Frontend Architecture and PWA

## Table of Contents
* [Overview and Architectural Context](#overview-and-architectural-context)
* [Stitch-First Design System and Semantic Tokens](#stitch-first-design-system-and-semantic-tokens)
* [Navigation, Liquid Glass Dock, and Modal Sheet Gestures](#navigation-liquid-glass-dock-and-modal-sheet-gestures)
* [Native Mobile PWA Behavior and Viewport Ergonomics](#native-mobile-pwa-behavior-and-viewport-ergonomics)
* [Mandatory Six-State Data Contract](#mandatory-six-state-data-contract)
* [Testing and Static UI Directives Gate](#testing-and-static-ui-directives-gate)

---

## Overview and Architectural Context

The CampusUNSA frontend is an offline-resilient, iOS-native Progressive Web Application built with **Next.js 14 (App Router)**, **React 18**, **TypeScript (strict mode, zero `any`)**, **Tailwind CSS 3.4**, **Konsta UI v4**, **Phosphor Icons**, and **`date-fns` (`es` locale)**. All UI components strictly follow the Stitch-First engineering standard defined in `AGENTS.md` section 3.2 and `docs/design/DESIGN.md`.

* **Target Functional Domain:** Codebase Architecture (`architecture_and_core`)
* **Primary Source Files:**
  * Styles & Design Tokens: `frontend/src/app/globals.css`, `frontend/src/app/motion.css`, `frontend/tailwind.config.js`
  * Centralized API Client: `frontend/src/lib/api-client.ts`, `frontend/src/types/api.ts`
  * Navigation & Views: `frontend/src/components/MainNavigation.tsx`, `frontend/src/components/views/`
  * Interactive iOS Sheets & Gestures: `frontend/src/components/sheets/`, `frontend/src/hooks/useSheetSwipeDismiss.ts`
  * Automatic Sync & Session Hooks: `frontend/src/hooks/useCampusSession.ts`, `frontend/src/hooks/useAutoAcademicSync.ts`, `frontend/src/hooks/useWebPush.ts`
* **Associated Issues:** Issues `#88`, `#98`, `#101`, `#111`, `#113`, `#115`, `#121`, `#148`, `#151`, `#155`, `#158`, `#169`
* **Related Guides:** [[IOS PWA Design and Task Board|IOS-PWA-Design-and-Task-Board]], [[Interface Motion and Dock Navigation|Interface-Motion-and-Dock-Navigation]], [[Offline Resilience and IndexedDB|Offline-Resilience-and-IndexedDB]]

---

## Stitch-First Design System and Semantic Tokens

Every view and modal sheet maps directly to canonical semantic tokens rather than hardcoded hex literals or arbitrary pixel font sizes:
* **Adaptive Surfaces & Contrast (`globals.css`):** `bg-canvas`, `bg-surface-*`, `border-subtle`, `border-control`, `text-ink-*`, `bg-brand-cta`, `text-brand-action`, and `text-status-*` automatically adapt across system Light and Dark modes (`@media (prefers-color-scheme: dark)`).
* **Apple Dynamic Type Scale (`tailwind.config.js`):** 11-tier scale from `text-ios-large-title` through `text-ios-caption-2`.
* **Offline-Safe Typography:** External Google Fonts (`next/font/google`, `fonts.googleapis.com`) are strictly prohibited so rendering never blocks or degrades inside campus dead zones.
* **Centralized Localization (`es-PE`):** All user-facing Spanish copy is isolated inside `frontend/src/lib/messages/*.ts` catalogs while code identifiers, tests, and comments remain strictly in English.

---

## Navigation, Liquid Glass Dock, and Modal Sheet Gestures

```mermaid
---
title: Frontend Component Hierarchy and Sheet Gesture Lifecycle
---
flowchart TB
    Shell["App Shell (MainNavigation.tsx)"]
    Dock["Liquid Glass Bottom Dock<br>(Gesture Selection + Intensity Control)"]
    Views["Primary Tabs: Tareas | Horario | Hugo | Ajustes"]
    Portal["Document Body Modal Portal<br>(Synchronized Backdrop & Status Bar)"]
    Sheets["iOS Modal Sheets<br>(NewTask / TaskDetail / CoursePicker / DueDatePicker)"]
    Swipe["useSheetSwipeDismiss Hook<br>(Velocity + Distance Thresholds)"]

    Shell --> Dock
    Shell --> Views
    Views --> Portal
    Portal --> Sheets
    Sheets --> Swipe
```

* **Liquid Glass Dock (`#115`, `#158`):** Floating translucent 5-slot dock with configurable blur intensity, tactile pointer-driven tab switching, and reduced-motion accessibility compliance (`motion.css`).
* **Redesigned Hugo Workspace (`#155`):** Consolidates the RAG official regulations chat (`HugoChat.tsx`), university procedure guides, and secretarial escalation tickets (`SecretarialTickets.tsx`, `NewSecretarialTicket.tsx`) inside `HugoAssistantView.tsx`.
* **Interactive Swipe-Down Sheet Dismissal (`#169`):** `useSheetSwipeDismiss.ts` attaches pointer-tracking drag gestures to `NewTaskSheet`, `TaskDetailSheet`, `CoursePickerSheet`, and `DueDatePickerSheet`, translating sheets smoothly with rubber-band resistance and dismissing cleanly when drag distance or downward velocity crosses native iOS thresholds.

---

## Native Mobile PWA Behavior and Viewport Ergonomics

Recent hardening (`#148`, `#151`) eliminates browser-like artifacts on installed mobile PWAs:
* **Native Safe Areas:** Uses `viewportFit: "cover"` and CSS `env(safe-area-inset-*)` without synthetic status bars.
* **Status Bar & Portal Backdrop Synchronization (`#151`):** Synchronizes `<meta name="theme-color">` and full-bleed portal modal backdrops across iOS Safari / standalone PWA mode so notch and home-indicator regions match sheet overlays cleanly in both light and dark themes.
* **Touch & Overscroll Discipline (`#148`):** Prevents accidental rubber-band document scrolling while preserving smooth internal list scrolling and >= 44px touch targets.

---

## Mandatory Six-State Data Contract

Every data-driven view implements and tests all six resilience states:
1. **Loading:** Row-shaped skeleton placeholders (no blocking full-screen spinners).
2. **Empty:** Clear empty-state guidance (`es-PE` catalog).
3. **Offline:** Non-blocking top banner preserving cached IndexedDB items.
4. **Expired Session:** Actionable inline reconnect notice for Moodle without breaking Google Classroom items.
5. **Sync Error:** Non-destructive error banner with a retry button preserving previously loaded items.
6. **Long Content:** Deterministic truncation (`line-clamp-2` / ellipsis).

---

## Testing and Static UI Directives Gate

```bash
# Run TypeScript strict type-checking
docker compose exec frontend npx tsc --noEmit

# Run Vitest unit and component test suite
docker compose exec frontend npm run test

# Enforce static UI directives (no raw hex, no arbitrary text-[px], no process.env in components, no Google Fonts)
node scripts/verify-ui-directives.mjs
```
