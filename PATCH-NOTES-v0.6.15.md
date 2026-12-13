# v0.6.15 — Army import and deployment
- Full troop deployment is checked by default in Crown Import. Commanders-only remains opt-in. Empty troop exports and incomplete token creation produce explicit errors.
- Import Crown Army, Deploy Units and Create Commander share placement controls: top/bottom/left/right edge, position 0–100%, or around a selected token/existing general.
- Placement uses unoccupied squares within scene bounds and expands inward from the chosen edge. This is not the original formation-template implementation.
- Registry formation sizes remain 100 for standard troops, with existing overrides supported. Existing generals and duplicate troop protection retained.
- No changes to combat or Crown source. Syntax and isolated formation/placement tests passed; live Foundry deployment not tested.
