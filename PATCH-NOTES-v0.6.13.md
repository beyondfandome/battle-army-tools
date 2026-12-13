# v0.6.13 — GM workflow audit

Baseline: v0.6.12; compared with the user's re-uploaded v0.5.28 archive (identical SHA-256 to their first upload) and its historical patch notes. The archive's active JavaScript does not contain the original full management panel, so the restored controls are new native implementations, not byte-for-byte recovery.

- Manage Commanders: scene-local active roster; CP editing; team/alliance and player assignment; activate absent commander by spawning a General using registry stats; end battle / all inactive. Inactive generals cannot move/fight normally or supply CP. Existing units, wounds and assignments remain intact. Commander actors are not deleted by this menu.
- Active roster filters HUD, CP spending, round refresh and commander-mode turn validation. Defeated generals cannot supply CP. Tracker dialog refreshes suggested order when changing mode; reopen and configure tracker after changing roster.
- Assign Selected Units: player ownership transfer using linked BAT controller actors, plus optional commander reassignment. Selected/Team/Alliance/Commander/Formation scope. Ownership changes on a general modify its existing commander actor. Deployment supports commander owner inheritance or explicit override.
- Battle Strength: counts estimated surviving soldiers by army/commander, separates routed survivors, generals, and special pieces. Standard formations at half HP or less halve base attack/defense, rounded up, following v0.4.0 historical notes. Damage updates currentManpower from HP.
- GM-only ammunition reset; player panel no longer exposes administrative reset actions.
- Manual deployment supports selected anchor or board edge. Crown-imported troops have sight enabled. Existing general formulas, registry defaults, 100-man formations, 1 CP abilities, flanking caps, wound penalties and manual duels retained.
- All GM buttons are native handlers; no world macro fallback. Existing v0.6.12 implementations retained for drawing visibility, terrain drawing tagging, movement pause, ability selection, Crown import, undo, edit/route, reset positions/battle and registry.

## Known differences / unverified behavior
- Old player tactical drawing broker (arrows/lines/shapes/text) not restored; GM Draw Tactical still uses Foundry native Drawing tools and terrain tagging. Old board-edge percentage placement and formation templates not recovered. No destructive commander delete control. Fog reset not restored. Existing Crown import is commanders-first; check the full army option when needed. General actor CP/ownership edits still apply to that actor globally, so do not reuse a single commander actor concurrently in separate battles. The scene roster itself is local.
- The historical v0.5.0 special abilities Hit & Run, Trample, Incinerate are not implemented in this build. Existing player Rally remains; Form Up and Brace reaction ownership workflow still requires testing. The source archives do not establish the original implementations of these features.
- Native reset/undo are snapshot based and do not undo strategic Crown synchronization. Token ownership and controller relinking, roster activation/spawning, and combat require live Foundry multiplayer testing.
- JavaScript syntax and archive integrity checked. No live Foundry runtime available.
