# 0.6.2 — Formation support and Double Flanking
- Based solely on v0.6.1. Adjacent active friendly combat units cancel extra adjacent hostile units one-for-one; attacker is excluded from extra-hostile count. Diagonals count.
- Ordinary flanking = max(0, hostile count - 1 - friendly count), capped at 3. Existing defense and morale modifiers retain this ordinary value.
- Double Flanking doubles only the attack bonus if an active allied combat unit occupies the exact opposite adjacent direction from the attacking unit. Maximum +6 attack dice. No bonus when formation support cancels ordinary flanking. No token rotation or previous attack required.
- No flanking on ranged or extended reach attacks. Generals, siege engines, fortifications, routed and destroyed units cannot contribute. Passive; no CP cost.
- Combat chat includes friendly support, unsupported enemies and pincer status. Friendly fire adjacency unchanged.
- All previous activated ability CP costs and registry features preserved. Requires live Foundry testing.
