# v0.6.3 — tactical facing and formation orders (test build)
- Based solely on v0.6.2; retains registry, rush and existing combat actions.
- Tactical facing is tracked independently of token rotation: stationary units face their first melee opponent; moving units are vulnerable according to their last tracked movement; first engagement locks facing until the next round. Ranged attacks do not set facing.
- Adjacent melee modifiers: unsupported additional hostile +1 die, side +1, rear +2, opposing pincer +2; total cap 3 normally or 4 for pincers. Numerical superiority alone drives existing defence and morale penalties (max 3).
- Reform the Line: 1 CP, once per general per round, eligible assigned combat units in command range. Restores readiness once per unit per round. Movement consumes restored readiness.
- Form Up: 1 CP, once per unit per round, +2 defence dice for the round, shared readiness restoration limit. Available proactively from panel or reactively in combat.
- Brace is frontal only. Start the battle turn tracker and keep the movement watcher enabled for facing to work. Administrative placement must use the existing movement bypass options.
- No separate companion module. No manual facing control. No new general-stat or injury system in this release.
- Validation: Node syntax and isolated rule assertions; live Foundry testing pending. This active script does not contain Undo Last Combat or Reset Battle, so integration with any separately supplied macros for those actions is not verified. Adjacent flanking uses existing square-grid token position geometry; multi-square footprint handling and extended-reach flanking are not newly implemented.
