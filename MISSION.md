# Mission

**Derived from:** `PRD.md` (Plank Reloaded v0.1)
**Last reconciled with it:** 2026-12-20

## What Plank Reloaded is

Plank Reloaded is a lightweight, customizable application dock for X11 Linux desktops — Cinnamon, MATE, Xfce, and KDE. It is a fork of Plank that keeps the Plank docklet API and settings model, and adds modern themes, docklets, window previews, multi-monitor support, floating mode, and a Meson build system.

The product is single-user, local desktop software. Settings live in GSettings and user data lives under the user's XDG directories. There is no account, server, cloud service, telemetry, or runtime network dependency.

## Who it is for

- Linux desktop users who want a simple, fast application dock on an X11 desktop.
- Users who want themes, docklets, previews, and multiple monitors without a heavy shell.
- Docklet authors who build on the Plank API.

Plank Reloaded is not a Wayland compositor dock, an application launcher suite, or a hosted service.

## Core capabilities (in scope)

**Dock and desktop integration**
- Multiple independent dock instances.
- Monitor selection, active-display tracking, workspace restriction, and multi-monitor behavior.
- Position, alignment, icon size, zoom, autohide, pressure reveal, and floating mode with screen gap.
- Drag-and-drop reordering/removal, context menus, and predictable pointer behavior.
- Window previews on hover with focus and close controls.
- Restore dock state after restart.

**Preferences**
- GSettings-backed preferences UI and existing command-line preference entry point.
- Built-in and GTK themes; indicator, active-item, and badge style options.
- Live application of safe settings; safe defaults for invalid settings.

**Docklets**
- Applications, Battery, Clock, Clippy, Notifications, Separator, and Workspaces.
- Third-party docklets loaded from documented directories through the Plank API.
- Graceful behavior when a service or docklet is unavailable.

**Themes and localization**
- Built-in default, matte, matte-light, minimal, minimal-light, and transparent themes.
- GTK theme integration and gettext localization.

**Build and packaging**
- Meson/Ninja build, existing library ABI, pkg-config metadata, and the existing test suite.

## Out of scope -- the factory must never build this

**Wayland and non-X11 support**
- Wayland compositor integration or a Wayland-native dock.
- Windows, macOS, mobile, or other non-Linux ports.

**Hosted and connected services**
- Accounts, sign-in, cloud sync, remote settings, hosted storage, or a docklet store.
- Telemetry, analytics, crash reporting that phones home, ads, or any new runtime network call.

**Product replatforming**
- Rewriting the dock in another toolkit or language.
- Breaking the Plank public API or existing third-party docklets.
- Replacing GSettings with a new settings system.

**Unrelated desktop environments**
- Building a panel, launcher suite, or shell replacement beyond the dock's scope.
- Adding a Wayland compositor or desktop session manager.

**Content and commerce**
- Paid themes, paid docklets, license enforcement, or marketplace moderation.

## Hard invariants -- not tunable by any issue

1. **X11 desktop dock.** The product targets X11 desktops (Cinnamon, MATE, Xfce, KDE); Wayland support is not a requirement and must not be introduced as a side effect.
2. **Local, single-user data.** Settings stay in GSettings and data stays in XDG user directories. No account, server, cloud sync, or telemetry.
3. **Plank API compatibility.** Existing third-party docklets and the Plank library API must keep working unless a human explicitly changes that contract.
4. **No new runtime network dependence.** The dock must start and function offline; no analytics, remote config, or network-fetched assets.
5. **Settings persistence.** User preferences survive restart; new settings have safe defaults and existing keys remain readable.
6. **The factory cannot modify governance files.** `MISSION.md`, `FACTORY_RULES.md`, `PRD.md`, `engineering.md`, and `harness/**` are human-owned. A PR touching them is an automatic reject.
7. **The factory cannot modify its own judge.** `harness/` and `.factory/holdout/` define what "working" means. Adding an assertion is welcome; removing or loosening one is a human decision.

## Allowed evolutions

- Bug fixes and regression tests in the Vala/GTK3 implementation and docklets.
- Docklet reliability, theme compatibility, preference UX, and accessibility improvements.
- Performance improvements that preserve behavior.
- Meson/build and documentation updates that do not change the product contract.
- Adding tests and assertions; never weakening them.

## Definition of done

Every change the factory ships clears all three gates.

**Gate 1 -- static checks and tests pass.** `meson setup --prefix=/usr build && meson compile -C build` and `meson test -C build --print-errorlogs`.

**Gate 2 -- the product-level quality bar.** The dock starts on an X11 display, existing settings remain readable, no new network dependency appears, and changed behavior has test coverage or a documented manual check.

**Gate 3 -- the end-to-end path passes as a real user.** Start the built dock on X11 with a clean test configuration, confirm the dock appears, open Preferences, change a setting, restart the dock, and confirm the setting persisted. A human checks visual fit and desktop feel.

This runs on every change that touches runnable code, including ones that "seem unrelated". It is not optional.

## Open questions -- decisions nobody has made yet

These are undecided, not forbidden. The factory may propose an answer, build against it, and record the assumption; the merge is held for a human, so nothing ships on a guess.

- **Q1** Should all built-in docklets remain enabled by default, or should some be opt-in?
- **Q2** What is the minimum supported Cinnamon/MATE/Xfce/KDE version matrix for Release 1?
- **Q3** Which upstream issues are Release 1 blockers?
- **Q4** How should Clippy history retention and pruning work?
- **Q5** What is the desired behavior for accidental drag-off of pinned applications?

**Except these, which do stop the factory** — they are irreversible rather than open in the ordinary sense:

- Changing identity, authentication, or who may act as whom (there are none today; adding accounts is a product decision).
- Migrating or deleting stored user settings or app data.
- Breaking the Plank public API or third-party docklet compatibility.
- Any licensing, distribution, or paid-content decision.

## What the factory does NOT own -- permanently human

- Does it FEEL right — dock responsiveness, animation timing, pressure sensitivity, pointer feel.
- Does it LOOK right — visual fit with each desktop's panel, icon spacing, theme polish.
- Is it UNDERSTANDABLE — whether a first-time user can find and use preferences without docs.

The factory owns the Vala/GTK3 dock behavior, settings handling, docklet logic, and build/test correctness. That is the layer whose correctness can be asserted. The list above is reviewed by a human, on purpose, forever.
