# Changelog

## Core initialization, security, and cleanup fixes

1. **Client initialization readiness:** `AdminClientBootstrap` now marks controllers initialized only after successful loading and initialization, and marks the client APIs loaded only when the core and controllers are ready.
2. **State-remote rate limiting:** `GetAdminStateRemote` now enforces a per-player 50 ms cooldown and clears the player's rate-limit state when they leave.
3. **Player data cleanup:** `AdminServer` clears `warnCache`, `staffNotesCache`, and `customDisplayNames` entries for departing players.
4. **Duplicate player initialization guard:** A shared initializer and `processedPlayers` table prevent a joining player from being initialized both by `PlayerAdded` and the initial `Players:GetPlayers()` scan.
