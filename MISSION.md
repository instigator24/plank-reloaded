# Mission

**Derived from:** `PRD.md` (Plank Reloaded Wayland v0.2)
**Last reconciled with it:** 2026-12-20

## What Plank Reloaded is

Plank Reloaded is a lightweight, customizable application dock for **Wayland Linux desktops**. This fork exists to make the dock fully Wayland-native: it uses Wayland protocols and APIs for its surface, input, monitor, window, and workspace behavior. It has **no X11 compatibility path and no XWayland dependency**.

The product is single-user, local desktop software. Settings live in GSettings and user data lives under XDG directories; there is no account, server, cloud service, telemetry, or runtime network dependency.

## Who it is for

- Linux desktop users on Wayland who want a simple, fast application dock.
- Users who want themes, docklets, previews, and multi-monitor behavior without a heavy shell.
- Docklet authors who build on the Wayland version of the Plank API.

Plank Reloaded is not an X11 dock, an XWayland client, or a Wayland compositor.

## Core capabilities (in scope)

**Wayland-native dock**
- A Wayland dock surface (layer-shell where supported), positioned on a chosen output.
- Multiple independent dock instances; position, alignment, icon size, zoom, autohide, pressure reveal, and floating mode with screen gap.
- Output hotplug, scale-factor, and fractional-scale handling without crashes or off-screen placement.
- Wayland-native pointer, keyboard, click, context-menu, and drag-and-drop input.

**Wayland desktop integration**
- Wayland-native application/window tracking; no X11 window APIs.
- Workspace switching and workspace filtering where the compositor exposes the protocol.
- Window previews on hover where supported, with focus/close controls and graceful fallback when not.
- Restore dock state after restart.

**Preferences and docklets**
- GSettings-backed preferences UI running under Wayland.
- Built-in and GTK themes; indicator, active-item, and badge styles.
- Applications, Battery, Clock, Clippy, Notifications, Separator, and Workspaces docklets.
- Third-party docklets loaded through the Wayland-compatible Plank API where supported.
- Graceful failure when a docklet, notification service, or compositor feature is unavailable.

**Build and tests**
- Meson/Ninja build, library output, pkg-config metadata, and the existing test suite.
- `--version` smoke and a real Wayland startup smoke.

## Out of scope -- the factory must never build this

**X11 and XWayland**
- Any X11 backend, X11 window-manager call, XWayland fallback, X11 compatibility mode, or dual-stack X11+Wayland build.
- Running the dock as an X11 client or depending on an X11 session.

**Non-Linux platforms**
- Windows, macOS, mobile, or other non-Linux ports.

**Hosted and connected services**
- Accounts, sign-in, cloud sync, remote settings, hosted storage, or a docklet store.
- Telemetry, analytics, crash reporting that phones home, ads, or any new runtime network call.

**Product replatforming**
- Rewriting the dock in another toolkit or language beyond what the Wayland port requires.
- Replacing GSettings with a new settings system.
- Building a Wayland compositor, panel, launcher suite, or shell replacement beyond the dock.

**Content and commerce**
- Paid themes, paid docklets, license enforcement, or marketplace moderation.

## Hard invariants -- not tunable by any issue

1. **Pure Wayland.** Every surface, input, monitor, workspace, and window-management path must be Wayland-native. No X11 libraries or X11 window-manager calls in the built product path; no XWayland fallback.
2. **No X11 compatibility path.** Do not add an X11 backend or a dual-stack build to preserve old behavior; Wayland is the product.
3. **Local, single-user data.** Settings stay in GSettings and data stays in XDG user directories. No account, server, cloud sync, or telemetry.
4. **No new runtime network dependence.** The dock must start and function offline.
5. **Settings persistence.** User preferences survive restart; new settings have safe defaults and existing keys remain readable.
6. **Graceful compositor gaps.** When a Wayland protocol is unavailable, the dock fails visibly or degrades without crashing; it must not silently fall back to X11.
7. **The factory cannot modify governance files.** `MISSION.md`, `FACTORY_RULES.md`, `PRD.md`, `engineering.md`, and `harness/**` are human-owned. A PR touching them is an automatic reject.
8. **The factory cannot modify its own judge.** `harness/` and `.factory/holdout/` define what "working" means. Adding an assertion is welcome; removing or loosening one is a human decision.

## Allowed evolutions

- Replacing X11-only dependencies with Wayland-native protocols/libraries (layer-shell, foreign-toplevel, or compositor-supported equivalents) as part of the Wayland port.
- Wayland-native dock surface, input, output, scale, and workspace handling.
- Docklet, theme, preference, and accessibility work that fits the Wayland product.
- Removing X11-only code paths as the Wayland implementation replaces them.
- Bug fixes, regression tests, build/documentation updates, and adding tests; never weakening them.

## Definition of done

Every change the factory ships clears all three gates.

**Gate 1 -- static checks and tests pass.** `meson setup --prefix=/usr build && meson compile -C build` and `meson test -C build --print-errorlogs`.

**Gate 2 -- the product-level quality bar.** The dock builds without an X11-only runtime path, starts under a Wayland session, existing settings remain readable, no new network dependency appears, and changed behavior has test coverage or a documented manual check.

**Gate 3 -- the end-to-end path passes as a real user.** Start the built dock in a Wayland session with a clean test configuration, confirm the dock surface appears, open Preferences, change a setting, restart the dock, and confirm the setting persisted. A human checks visual fit and desktop feel.

This runs on every change that touches runnable code, including ones that "seem unrelated". It is not optional.

## Open questions -- decisions nobody has made yet

These are undecided, not forbidden. The factory may propose an answer, build against it, and record the assumption; the merge is held for a human, so nothing ships on a guess.

- **Q1** Which Wayland desktop/compositor matrix is required for Release 1 (Cinnamon Wayland, KDE Plasma, wlroots-based desktops)? — **Decided 2026-12-20:** Cinnamon Wayland first; other Wayland desktops as protocol support allows.
- **Q2** Should the dock use layer-shell exclusively, or compositor-specific protocol adapters where necessary? — **Decided 2026-12-20:** layer-shell where available, otherwise the compositor's supported Wayland dock/surface protocol; never X11/XWayland.
- **Q3** What replaces X11/Bamf/Wnck window tracking and previews, and which protocol is mandatory versus best-effort? — **Decided 2026-12-20:** Wayland-native provider using foreign-toplevel where available, otherwise a compositor-supported equivalent; graceful fallback.
- **Q4** How should third-party docklet API compatibility be handled when X11 assumptions are removed? — **Decided 2026-12-20:** keep Plank API only where meaningful on Wayland; third-party docklet API work follows Release 1.
- **Q5** Should the project keep the Plank library name/API or introduce a Wayland-only API namespace? — left for the API ticket; keep the existing Plank library name unless a new namespace is required.

**Except these, which do stop the factory** — they are irreversible rather than open in the ordinary sense:

- Changing identity, authentication, or who may act as whom (there are none today; adding accounts is a product decision).
- Migrating or deleting stored user settings or app data.
- Breaking a public library API or third-party docklet contract.
- Any licensing, distribution, or paid-content decision.

## What the factory does NOT own -- permanently human

- Does it FEEL right — dock responsiveness, animation timing, pressure sensitivity, pointer feel.
- Does it LOOK right — visual fit with each Wayland desktop, icon spacing, theme polish.
- Is it UNDERSTANDABLE — whether a first-time user can find and use preferences without docs.

The factory owns the Wayland dock behavior, protocol handling, settings handling, docklet logic, and build/test correctness. That is the layer whose correctness can be asserted. The list above is reviewed by a human, on purpose, forever.
