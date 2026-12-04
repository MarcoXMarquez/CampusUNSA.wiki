# Interface Motion and Dock Navigation

## Table of Contents

- [Overview](#overview)
- [Layered anatomy](#layered-anatomy)
- [Dock gesture lifecycle](#dock-gesture-lifecycle)
- [Client state model](#client-state-model)
- [Testing and diagnostics](#testing-and-diagnostics)

## Overview

CampusUNSA uses motion to show the relationship between its existing navigation controls and destination views. The institutional tab bar remains separate from the center create-task command. A horizontal gesture can preview a destination without loading that section. Releasing inside the dock commits the selected destination and canceling the gesture keeps the current view. The presentation also includes directional entrances, modal transitions, map movement, and a zoom transition from an item thumbnail to the photo viewer.

> [!NOTE]
> The operating system reduced-motion preference removes drag scrubbing and the substantial movement. Standard button activation and accessible labels remain available.

## Layered anatomy

| Layer | Code | Responsibility |
| --- | --- | --- |
| Navigation controller | `frontend/src/components/navigation/BottomTabBar.tsx` | Maps pointer coordinates to tab slots, preserves the independent create action, and owns visual preview. |
| Navigation state | `frontend/src/components/MainNavigation.tsx` | Receives a committed tab and renders its view. |
| Presentation service | `frontend/src/app/motion.css` and `frontend/src/hooks/useOverlayMotion.ts` | Provides shared timings and handles outgoing overlay presence, focus, and reduced motion. |
| Existing application services and storage | Academic, campus, chat and lost-and-found handlers | Keep their existing API contracts and store application records as before. |

## Dock gesture lifecycle

```mermaid
sequenceDiagram
    participant User
    participant Dock
    participant Lens
    participant Navigation
    User->>Dock: Begin a horizontal drag
    Dock->>Lens: Preview pointer position and nearest tab
    alt Release inside dock
        User->>Dock: Release pointer
        Dock->>Navigation: Select the previewed destination
        Navigation->>Lens: Settle on the committed tab
    else Cancel or release outside dock
        Dock->>Lens: Return to the current destination
    end
```

## Client state model

| State | Lifetime |
| --- | --- |
| Active tab | Current navigation session. Reflected in the `aria-current` attribute. |
| Gesture and preview | One pointer gesture. Cleared at cancellation, capture loss, or release. |
| Overlay presence | Closing content remains mounted only while the exit is visible. Interaction is disabled during exit. |

## Testing and diagnostics

Run component tests from the frontend folder. Run the UI directives gate from the repository root. Verify that the preview changes while the active tab stays stable, that the release selects the destination once, and that canceling a gesture leaves the previous view intact. Check that the center action still opens the new task form. Verify modal focus restoration and preserved form values after selecting a course. Test both themes and use the browser reduced-motion emulation to confirm the accessible fallback.

```bash
cd frontend
npm run test
cd ..
node scripts/verify-ui-directives.mjs
```

Implemented under [issue #158](https://github.com/MarcoXMarquez/CampusUNSA/issues/158).
