# Plank Reloaded — Engineering Conventions

Plank Reloaded is a Vala/GTK3 dock for X11 desktops, built with Meson and Ninja.

## Build

```bash
meson setup --prefix=/usr build
meson compile -C build
```

Runtime and development dependencies are listed in `README.md` and `HACKING.md` (Vala >= 0.48.18, GTK 3 development packages, libwnck, libbamf, libgee, etc.). Install them through the distribution package manager; do not vendor or replace system libraries in the source tree.

## Tests

```bash
meson test -C build --print-errorlogs
```

The test suite lives under `tests/`. It is a GTK/X11 test binary; use the existing Meson test environment rather than invoking tests directly. Add regression tests beside the behavior they cover.

## Source layout

- `lib/` — dock library: controllers, renderers, geometry, DBus, preferences, managers, and the Plank API. Keep the exported API and `lib/plank.abi` / symbol list compatible.
- `src/` — the `plank` executable entry point.
- `docklets/` — built-in docklets; each docklet follows the existing docklet contract.
- `data/` — GSettings schemas, desktop metadata, resources, and icons.
- `tests/` — unit/widget tests.
- `po/` — translations (gettext). Do not rewrite translations by hand.

## Conventions

- Keep changes focused; do not reformat unrelated code.
- Follow the existing Vala style in the surrounding files.
- Settings belong in the existing GSettings schema with defaults; never delete a user's existing settings.
- New user-visible strings should use gettext and follow existing translatable conventions.
- Do not add runtime network calls, telemetry, or account dependencies.
- Preserve X11 behavior and Plank API compatibility; Wayland support is out of scope.
- Prefer a regression test for bug fixes; tests must pass from a clean build directory.

See [factory workflow policy](factory/WORKFLOW_POLICY.md) for factory-specific shared-workflow requirements.
