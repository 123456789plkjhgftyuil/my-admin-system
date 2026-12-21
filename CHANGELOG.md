# Changelog

## F3X visual refresh and configurable Admin UI corners

- Refreshed the embedded F3X dock, tool palette, selection controls, tooltips, About pane, manual window, and export dialog with more spacious layouts, a consistent dark palette, clearer hierarchy, and hover/active feedback while preserving tool actions and behavior.
- Added a F3X Misc settings panel for visible tool rows, tool size, RGB selection color input, and selection highlighting animations; single-number color input expands to equal RGB channels. Restored the compact vertical dock with widened tool buttons and vertical scrolling, and applied custom RGB colors to selection outlines and surfaces.
- Added Group and Ungroup quick actions to the F3X tool dock, made selection controls accurately enable and invoke their actions, corrected Shift-based multi-selection in Explorer, and restyled the Explorer window and rows.
- Added a saved Admin Settings corner-radius control (0–20 px, default 8 px), sanitized on the server and applied to fixed-pixel `UICorner`s throughout the Admin UI. F3X corner styling remains independent.

## Core initialization, security, and cleanup fixes

1. **Client initialization readiness:** `AdminClientBootstrap` now marks controllers initialized only after successful loading and initialization, and marks the client APIs loaded only when the core and controllers are ready.
2. **State-remote rate limiting:** `GetAdminStateRemote` now enforces a per-player 50 ms cooldown and clears the player's rate-limit state when they leave.
3. **Player data cleanup:** `AdminServer` clears `warnCache`, `staffNotesCache`, and `customDisplayNames` entries for departing players.
4. **Duplicate player initialization guard:** A shared initializer and `processedPlayers` table prevent a joining player from being initialized both by `PlayerAdded` and the initial `Players:GetPlayers()` scan.

## Configurable JR TopbarPlus icon

- Added saved Topbar icon image and label settings, defaulting to asset ID `125528809814484` and label `JR`.
- Numeric image IDs are normalized to `rbxassetid://<id>`; supported full asset URI forms are retained, with invalid or blank values falling back to the defaults.
- Added live Settings controls that update the active TopbarPlus icon immediately, plus server-side sanitization and persistence for both values.
- If TopbarPlus rejects an image or label update, the client restores the default value instead of leaving the saved setting out of sync with the active icon.
- Rejects non-finite numeric IDs and overlong numeric ID strings before they reach TopbarPlus or persisted settings.

## Additional script audit fixes

- Made the F3X FreeDragging surface-alignment basis-vector initialization explicit, removing an unbalanced-assignment warning while retaining the existing branch calculations.
- Corrected the bundled Roact reconciler's invalid-element errors to pass the stack level to `error()` rather than mistakenly passing it to `string.format()`.
- Fixed the `Themes.getCurrentPalette()` wrapper to read the theme controller from the shared Logic context after Startup initializes it, so dynamic Settings/theme consumers receive the live palette.
