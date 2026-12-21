# Plank Reloaded — Engineering Conventions (Wayland fork)

Plank Reloaded is a Wayland-native application dock. The fork targets Wayland only: no X11 backend, no XWayland fallback, no dual-stack X11+Wayland build.

The codebase is Vala/GTK3 today. The Wayland port replaces X11-only window-management and surface logic with Wayland-native protocols and libraries; keep existing GSettings keys and user data compatible while doing so.

## Build

```bash
meson setup --prefix=/usr build
meson compile -C build
```

Runtime and development dependencies are listed in `README.md` and `HACKING.md`. Install them through the distribution package manager; do not vendor or replace system libraries in the source tree. The build must not require X11 window-management libraries in the dock's runtime path once the Wayland port replaces them.

## Tests

```bash
meson test -C build --print-errorlogs
```

The test suite lives under `tests/`. Use the existing Meson test environment. Add regression tests beside the behavior they cover. Wayland-specific behavior should be exercised in a Wayland session (or a headless Wayland test compositor where available).

## Source layout

- `lib/` — dock library: controllers, renderers, geometry, DBus, preferences, managers, and the Plank API. Replace X11-specific managers with Wayland-native implementations; keep the exported API stable only where it remains meaningful in Wayland.
- `src/` — the `plank` executable entry point.
- `docklets/` — built-in docklets; each docklet follows the existing docklet contract and must not assume X11.
- `data/` — GSettings schemas, desktop metadata, resources, and icons.
- `tests/` — unit/widget tests.
- `po/` — translations (gettext). Do not rewrite translations by hand.

## Conventions

- **Wayland first and only.** Do not add an X11 fallback, XWayland dependency, or X11 compatibility branch. Protocol availability gaps must degrade gracefully and visibly, never by invoking X11.
- Prefer Wayland-native protocol libraries (for example layer-shell, foreign-toplevel, or compositor-supported equivalents) and GTK's Wayland backend.
- Keep changes focused; do not reformat unrelated code. Follow existing Vala style.
- Settings belong in the existing GSettings schema with defaults; never delete a user's existing settings.
- New user-visible strings use gettext and follow existing conventions.
- No runtime network calls, telemetry, or account dependencies.
- Handle missing compositor protocols and unavailable docklets without crashing.
- Prefer a regression test for bug fixes; tests must pass from a clean build directory.

See [factory workflow policy](factory/WORKFLOW_POLICY.md) for factory-specific shared-workflow requirements.
