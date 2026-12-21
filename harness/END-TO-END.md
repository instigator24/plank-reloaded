# Runtime journeys

These are the observable journeys a real Plank Reloaded user takes on an X11
desktop. They describe what the product does; shared runtime verification owns
execution and evidence.

## A user starts a dock and sees it

1. Start the built `plank` binary on an X11 display with a clean test configuration.
2. The dock window appears on the selected monitor with the configured position,
   size, and theme.
3. The dock reports `--version` successfully and exits cleanly on SIGTERM.

**What would make this fail:** the process exits before creating a dock, the dock
is invisible or off-screen, or the application writes errors to stderr on startup.

## A preference changes and survives a restart

1. Open the dock's Preferences dialog.
2. Change a visible setting, for example the icon size or theme.
3. Close Preferences and confirm the dock applies the change.
4. Restart the dock.
5. Open Preferences again; the changed value is still selected and the dock uses it.

**What would make this fail:** the setting is not persisted, the dock reverts to a
default after restart, or a missing/invalid value crashes the dock.

## A docklet loads and degrades safely

1. Enable the Applications or Clock docklet on the dock.
2. Confirm the docklet renders and its configured behavior works.
3. Remove or stop the service it depends on, then restart the dock.
4. The dock still starts and shows the remaining items; the affected docklet does
   not crash the whole dock.

**What would make this fail:** one unavailable docklet prevents the dock from
starting, or the dock exits with an unhandled error.
