# Plank Reloaded — Product Requirements

**Version:** 0.1 (factory onboarding)
**Date:** 2026-12-20
**Status:** Active
**Source:** Derived from `README.md`, `HACKING.md`, and the existing Plank Reloaded codebase.

## 1. Product

Plank Reloaded is a lightweight, customizable dock for **X11** Linux desktops, supporting Cinnamon, MATE, Xfce, and KDE. It is a fork of Plank and remains API-compatible with the original Plank library so third-party docklets continue to work.

The product is local, single-user desktop software. It stores its settings in GSettings and its application data under the user's XDG directories; it has no server, account, cloud sync, or telemetry.

## 2. Users

- Linux desktop users who want a simple application dock on Cinnamon, MATE, Xfce, or KDE.
- Users who want themes, configurable docklets, window previews, and multiple monitors without a heavy desktop shell.
- Docklet authors who use the Plank API to build third-party docklets.

## 3. Goals

1. Keep the dock lightweight, responsive, and visually integrated with X11 desktops.
2. Preserve Plank API and settings compatibility.
3. Keep all built-in docklets usable and consistent with the current desktop theme.
4. Make preferences discoverable, persistent, and predictable.
5. Keep builds reproducible with Meson and keep the test suite green.
6. Do not regress existing X11 features: multiple docks, monitors, workspaces, autohide, floating mode, zoom, themes, drag-and-drop, window previews, and third-party docklets.

## 4. Non-goals

- Wayland compositor support (explicitly unsupported in the current product).
- Windows, macOS, or mobile ports.
- Online accounts, cloud sync, telemetry, analytics, ads, or a hosted service.
- A plugin marketplace or remote docklet store.
- Rewriting the application in another toolkit or language.
- Changing the Plank public API in a way that breaks existing third-party docklets.

## 5. Functional requirements

### 5.1 Dock window and desktop integration

- Run as an X11 dock under Cinnamon, MATE, Xfce, and KDE.
- Support multiple dock instances; preferences and state are independent per dock.
- Support monitor selection, active-display tracking, workspace restriction, and multi-monitor layouts.
- Support dock position (bottom/top/left/right), alignment, icon size, zoom, hide mode, pressure reveal, and floating mode with a configurable screen gap.
- Support drag-and-drop reordering and removal with predictable behavior; prevent accidental removal from easy drag gestures.
- Provide window previews on hover with focus/close controls and configurable delay/size.
- Restore dock state after restart.

### 5.2 Preferences

- Preferences are exposed through the dock preferences UI and persisted in GSettings.
- Users can select built-in themes and GTK themes, and configure indicator, active-item, and badge styles.
- Changes apply live where safe; invalid or unavailable settings fall back to defaults.
- Preferences are accessible from the dock context menu and via the existing command-line preference entry point.

### 5.3 Docklets

- Ship Applications, Battery, Clock, Clippy, Notifications, Separator, and Workspaces docklets.
- Applications docklet supports pinning, running indicators, window matching, and reliable duplicate handling.
- Clock docklet supports digital/analog display and a pop-up calendar.
- Clippy docklet stores a local history with text, image, and color previews; it can be opened from the dock or a configurable hotkey.
- Notifications docklet displays system notifications.
- Workspaces docklet provides a graphical workspace switcher.
- Third-party docklets load from the documented docklet directories and use the existing Plank API.
- Docklets fail visibly or degrade gracefully when their service is unavailable; they must not crash the dock.

### 5.4 Themes and presentation

- Ship the built-in default, matte, matte-light, minimal, minimal-light, and transparent themes.
- Support GTK theme integration.
- Keep icons and indicators legible across supported themes and desktop panels.
- Respect the user's locale; translated strings load from the existing gettext catalogs.

### 5.5 Build, packaging, and tests

- Build with Meson and Ninja; `meson setup --prefix=/usr build` and `meson compile -C build` must succeed.
- `meson test -C build --print-errorlogs` must pass.
- Keep the library ABI and installed pkg-config metadata intact.
- The dock must start with `--version` working and must start without error under an X11 display.

## 6. Quality bar

- No new runtime network calls or telemetry.
- No crash when a docklet, preview, or desktop service is missing.
- Existing settings keys remain readable; new settings have defaults.
- A new user can start Plank, see the dock, and open Preferences without documentation.
- Tests cover the changed behavior; bug fixes include a regression test where practical.

## 7. Release 1 scope

The first factory release is **stability and feature work on the existing X11 dock**: fix regressions, improve docklet and preference reliability, and add small requested improvements that fit the existing architecture. Wayland and other non-goals above are not in Release 1.

## 8. Open questions

1. Should the dock keep its current default set of built-in docklets, or should any be opt-in?
2. What is the minimum supported X11 desktop version matrix for Release 1?
3. Which upstream Plank Reloaded issues should be treated as Release 1 blockers?
4. How should the Clippy history be retained and pruned on disk?
5. What is the target behavior for accidental drag-off of pinned applications?
