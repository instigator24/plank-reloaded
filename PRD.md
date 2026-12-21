# Plank Reloaded — Wayland Product Requirements

**Version:** 0.2 (Wayland fork)
**Date:** 2026-12-20
**Status:** Active
**Source:** Derived from `README.md`, `HACKING.md`, and the existing Plank Reloaded codebase, with an explicit owner scope change: this fork is **Wayland-only**.

## 1. Product

Plank Reloaded is a lightweight, customizable application dock for **Wayland Linux desktops**. This fork exists to make the dock fully Wayland-native: it must use Wayland protocols and APIs for its window, surface, input, monitor, and workspace behavior, with **no X11 compatibility path and no XWayland dependency**.

The product is local, single-user desktop software. Settings live in GSettings and user data lives under XDG directories; there is no server, account, cloud sync, or telemetry.

## 2. Users

- Linux desktop users on Wayland who want a simple application dock.
- Users who want themes, configurable docklets, window previews, and multi-monitor behavior without a heavy shell.
- Docklet authors targeting the Wayland version of the Plank API.

## 3. Goals

1. Make the dock **pure Wayland**: every surface, window-management, input, monitor, and workspace operation uses Wayland-native paths.
2. Reach feature parity with the current Plank Reloaded dock experience on Wayland: launch/pin applications, running indicators, drag-and-drop, context menus, preferences, themes, docklets, previews, and multi-monitor handling.
3. Remove reliance on X11-only libraries and protocols (including X11 window-management APIs and XWayland).
4. Keep the dock lightweight, responsive, and usable on supported Wayland desktops.
5. Keep builds reproducible and tests green.
6. Make Wayland limitations and the supported compositor matrix explicit in documentation and diagnostics.

## 4. Non-goals

- **X11 support of any kind:** no X11 backend, no XWayland fallback, no X11 compatibility mode, no dual-stack X11+Wayland build.
- Wayland-to-X11 bridges or running the dock as an X11 client.
- Windows, macOS, or mobile ports.
- Online accounts, cloud sync, telemetry, analytics, ads, or a hosted service.
- A plugin marketplace or remote docklet store.
- Rewriting the application in another toolkit or language beyond what the Wayland port requires.

## 5. Functional requirements

### 5.1 Wayland-native dock window

- Create a Wayland surface appropriate for a dock using the supported protocol path (for example layer-shell where available).
- Position and size the dock on the selected output; support bottom/top/left/right placement, alignment, icon size, zoom, autohide/pressure reveal, and floating mode with screen gap.
- Support multiple dock instances; state is independent per dock.
- Handle output hotplug, scale factor, and fractional-scaling changes without crashing or off-screen placement.
- Restore dock state after restart.

### 5.2 Wayland window and workspace integration

- Track running applications and their windows through Wayland-native protocols/interfaces; no X11 window APIs.
- Support workspace switching and per-workspace filtering where the compositor exposes the required Wayland protocol.
- Provide window previews on hover with focus and close controls where the compositor supports it; otherwise degrade gracefully with a clear, non-crashing fallback.
- Use Wayland input/pointer/keyboard paths for clicks, drag-and-drop, and context menus.

### 5.3 Preferences and persistence

- Preferences UI runs under Wayland and persists settings in GSettings.
- Built-in and GTK themes, indicator/active-item/badge styles, icon size, position, hide behavior, and docklet settings apply live where safe.
- Invalid settings fall back to safe defaults; existing user settings remain readable.

### 5.4 Docklets

- Ship Applications, Battery, Clock, Clippy, Notifications, Separator, and Workspaces docklets on the Wayland dock.
- Applications docklet supports pinning, running indicators, window matching, and reliable duplicate handling.
- Clock supports digital/analog display and pop-up calendar.
- Clippy stores a local history with text, image, and color previews; opens from the dock or a configurable hotkey where supported.
- Notifications displays system notifications where the platform exposes them.
- Docklets degrade safely when a service is unavailable; they must not crash the dock.

### 5.5 Themes, localization, and build

- Ship the built-in default, matte, matte-light, minimal, minimal-light, and transparent themes; support GTK themes.
- Respect the user's locale; translated strings load from existing catalogs.
- Build with Meson/Ninja; `meson setup --prefix=/usr build` and `meson compile -C build` succeed.
- `meson test -C build --print-errorlogs` passes.
- Startup smoke: `--version` works; the dock starts under Wayland and exits cleanly on SIGTERM.

## 6. Quality bar

- No X11 libraries or X11 window-manager calls in the built product path.
- No new runtime network calls or telemetry.
- No crash when a preview, docklet, notification service, or compositor feature is unavailable.
- A new user can start the dock, see it, and open Preferences without documentation.
- Changed behavior is covered by tests where practical; Wayland-specific behavior is exercised on a real Wayland session.

## 7. Release 1 scope

A Wayland-native dock that starts on a supported Wayland session, shows pinned/running applications, opens Preferences, persists settings, and supports the core dock interactions. Wayland protocol gaps (for example previews or workspace filtering on a given compositor) must be surfaced as explicit limitations, not hidden X11 fallbacks.

Release 1 implements the **Applications and Workspaces** docklets; Battery, Clock, Clippy, Notifications, and Separator follow in later slices.

## 8. Open questions

1. Which Wayland desktop/compositor matrix is required for Release 1 (Cinnamon Wayland, KDE Plasma, wlroots-based desktops)?
2. Should the dock use layer-shell exclusively, or compositor-specific protocol adapters where necessary?
3. What is the replacement for X11/Bamf/Wnck window tracking and previews, and which protocol is mandatory versus best-effort?
4. How should third-party docklet API compatibility be handled when underlying X11 assumptions are removed?
5. Should the project keep the Plank library name/API or introduce a Wayland-only API namespace?

## 9. Owner decisions (2026-12-20)

- **Q1 — Release 1 target:** Cinnamon Wayland first; other Wayland desktops as protocol support allows.
- **Q2 — Protocol path:** use layer-shell where available, otherwise the compositor's supported Wayland dock/surface protocol; never X11 or XWayland.
- **Q3 — Window tracking:** Wayland-native provider using foreign-toplevel where available, otherwise a compositor-supported equivalent; graceful fallback when unavailable.
- **Q4 — API compatibility:** keep the Plank API only where it remains meaningful on Wayland; third-party docklet API work follows Release 1.
- **Q5 — Library/API naming:** keep the existing Plank library name unless a Wayland-only API requires a new namespace; decide in the API ticket.
