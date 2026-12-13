# 0.6.20
- Import Crown Army, Deploy Units and Create Commander offer named team choices. New tokens use team tint while keeping artwork. Manage Commanders and Assign Selected Units apply tint when changing teams.
- Assign Selected Units supports independent team, alliance, commander and ownership choices, including inheritance from a commander.
- Assign Routed Pool designates selected drawings for a team or shared use. Legacy named Routed Pool token remains a fallback; team-specific token names also recognized. Routing disables sight and tries an unoccupied in-bounds square, with warning if no pool/space available.
- Restore Health / Unroute is a GM-only selected-unit action; heal and reactivate independently, optionally return to recorded pre-routing square if free. No CP, ammo, attack or movement reset. Zero-HP units require healing before reactivation.
- Combat/start snapshots preserve sight and tint for undo/reset. No Crown records changed.
- Live Foundry testing required. Team colors are fixed standard palette (Neutral/White untinted); old tokens acquire tint when assigned or roster saved. Pool drawing placement uses square-grid geometry, tests token center within drawing.
