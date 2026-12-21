# Changelog

## Commands panel and Studio script inspection

- Fixed command lists by assigning fallback sections for command levels when rank metadata is incomplete, and grouping catalog commands by their actual minimum-rank key so custom ranks (for example, овнер at GodAdmin level) get their own sub-rank section.
- Removed the “Read only” title suffix while preserving read-only command behavior for the `cmds` command.
- Routed Explorer double-click source requests through validated server-side Explorer node IDs for Script, LocalScript, and ModuleScript entries; added explicit server/client labels and a clear fallback when Roblox runtime security blocks source access.

## F3X tool dock and panel refinements

- Removed the added Q/E quick-action entries and their action-only button handling; all dock buttons now represent selectable F3X tools.
- Added a Horizontal rows layout toggle in Misc settings, alongside the existing row-count and tool-size controls.
- Added a palette button next to Selection RGB that opens the same Studio color dialog and applies the selected color to F3X selection highlighting. Manual RGB entry remains supported, including single-number grayscale input.
- Applied a shared compact dark visual style across all F3X tool panels (Move, Resize, Rotate, Paint, Surface, Material, Mesh, Texture, Weld, Lighting, New Part, Decorate, Anchor, and Collision), aligning headers, fields, action buttons, status areas, and accent treatments without changing their tool behaviors.
- Refreshed the Mesh Tool panel details with clear Type/Scale/Offset controls and a prominent remove action.

## F3X visual refresh and configurable Admin UI corners

- Refreshed the embedded F3X dock, tool palette, selection controls, tooltips, About pane, manual window, and export dialog with more spacious layouts, a consistent dark palette, clearer hierarchy, and hover/active feedback while preserving tool actions and behavior.
- Added a F3X Misc settings panel for visible tool rows, tool size, RGB selection color input, and selection highlighting animations; single-number color input expands to equal RGB channels. Repositioned F3X into a side-by-side dock with a tall tool palette on the screen-right and vertically stacked Actions/Misc cards on the left. The responsive tool grid fills rows left-to-right, defaults to eight visible rows, and adapts its column count to the viewport; the left action grid is a compact modern two-row layout. Custom RGB colors now apply to selection outlines and surfaces.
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
