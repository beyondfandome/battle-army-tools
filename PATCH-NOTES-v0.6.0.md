# Battle Army Tools v0.6.0

Built solely from the supplied battle-army-tools-main (1).zip; no newer release code imported. Existing module ID and manifest script list retained. Active battle script, manifest and action-panel CSS changed; bundled inactive scripts retained byte-for-byte.

- GM Unit Registry: editable global defaults, capture selected unit, optional auto-apply on new GM-created battle tokens.
- GM Unit Balance (Scene): per-scene field overrides; blank fields inherit global defaults. Save Only or Save & Apply to This Scene. Max HP changes to existing units are opt-in; partial formations with no known baseline should not be treated as full formations. Manpower reference does not rewrite existing formations. Existing damage, spent ammunition and movement preserved (new movement allowance calculated from spent movement).
- General order: select linked General, target friendly active mobile unit, press Use Selected Ability — Move! Move! Move!; 1 CP, +2 movement for current battle round, no stacking. Uses existing commander flags; default range 8 spaces unless commandRange exists. Player must own both tokens and commander actor, otherwise GM issues order.
- Charge free +3d10 (+4 Lancer); stationary Volley +3d10; Form Up +2d10; Brace counterattack before Charge. Spearman +1d10 vs cavalry; crossbow base 5 and +1d10 against heavy infantry/cavalry on ranged attacks.
- Focus Fire uses uploaded v0.5.18 notes: +1d10 for each prior distinct allied qualifying ranged attacker against same target this round, capped +3, no friendly fire.
- Mob movement 7, Heavy Infantry movement 4, Pikeman attack 7. Ballista/Catapult/Trebuchet reload following round; existing 5-ammo default. Heavy siege half attack against regular units, ballista half attack against walls/palisades.
- Special unit stats not confirmed in baseline registry left blank for GM capture; no new Trample/Incinerate/Hit & Run ability implementation. Existing inactive scripts unchanged.

Limitations: this archive's manifest loads the original compact four-action panel, not the expanded panel shown in the live screenshot. The patch adds buttons to that existing panel only, not a reconstruction of other management actions or third-party macros. Auto-apply only applies when battleUnit flags are present at GM preCreateToken; use Save & Apply for tokens assigned flags later. No live Foundry testing.
