# Sound Catalog Doc — Pending Corrections

These corrections need to be applied to the Google Sheet
(https://docs.google.com/spreadsheets/d/1irpppfcke55sxGfSCd0TNyf6UT9ThQjfdaElmebznMU)
when write access is available. The game, manifest, and GitHub catalog are already correct.

## Cell updates (no row insert needed)

| Sheet Row | Column | Monster | Role | Old value | Correct value |
|-----------|--------|---------|------|-----------|---------------|
| G73 | Sound File | Lizardman | hit | None | `/Users/zrenault/Downloads/Sounds & Music/Sound Effects/Deadly Kombat Free version/face_hit_small_01.wav` |
| G82 | Sound File | Skeleton Soldier | hit | None | `/Users/zrenault/Downloads/Sounds & Music/Sound Effects/Deadly Kombat Free version/face_hit_small_01.wav` |
| G87 | Sound File | Hound | dead | `animal_wolf_hurt_04.ogg` | `/Users/zrenault/Downloads/Sounds & Music/Sound Effects/punch90_ogg/mom_spells/mom_death_animate_dead_01.ogg` (shared fade sound — same as the other 9 fade monsters) |
| G138 | Sound File | Satyr | attack | `combat_spear_hit_01.ogg` | `/Users/zrenault/Downloads/Sounds & Music/Sound Effects/Free Fantasy SFX Pack By TomMusic/WAV Files/SFX/Attacks/Bow Attacks Hits and Blocks/Bow Attack 2.wav` |
| G139 | Sound File | Satyr | hit | `Bow Attack 2.wav` | `/Users/zrenault/Downloads/Sounds & Music/Sound Effects/punch90_ogg/combat/combat_spear_hit_01.ogg` |

## Row insertions needed

### Flying Eye — missing hit row
Insert after row 164 (the Flying Eye attack/frame row):

| A | B | C | D | E | F | G |
|---|---|---|---|---|---|---|
| 3-Desert | Normal | FlyingEye | Flying Eye | Contracts from impact | hit | `/Users/zrenault/Downloads/Sounds & Music/Sound Effects/Deadly Kombat Free version/face_hit_small_01.wav` |

### King of Hell — missing special row
Insert after row 259 (the AbyssalKing idle row):

| A | B | C | D | E | F | G |
|---|---|---|---|---|---|---|
| 5-Volcano | Final Boss | AbyssalKing | King of Hell | Portal / curse summon | special | `/Users/zrenault/Downloads/Sounds & Music/Sound Effects/punch90_ogg/magic/magic_portal_open_04.ogg` |

## Section header update
Row 261 currently reads "SILENT ENEMIES - SOUNDS TO ASSIGN (added 2026-12-11)".
All 64 sounds are now assigned and implemented. Update to:
"SILENT ENEMIES - SOUNDS ASSIGNED & IMPLEMENTED (2026-12-11)"

---

# Session 15 additions (2026-12-11, later) — also pending

## Golem (StoneGolem, W1 Boss) — attack is now TWO sounds
| Sheet Row | Column | Monster | Role | Old value | Correct value |
|-----------|--------|---------|------|-----------|---------------|
| (W1 Boss section, Golem attack row) | Sound File | Golem | attack | `Golem attack.ogg` (FX folder) | Two sounds, timed: `/Users/zrenault/Downloads/Sounds & Music/Sound Effects/punch90_ogg/materials/mat_stone_crack_04.ogg` at 0ms, then `/Users/zrenault/Downloads/Sounds & Music/Sound Effects/punch90_ogg/mom_spells/mom_nature_stone_giant_01.ogg` at +700ms |

## Cyclops (W2 Elite) — attack is now TWO sounds
| Sheet Row | Column | Monster | Role | Old value | Correct value |
|-----------|--------|---------|------|-----------|---------------|
| (W2 Elite section, Cyclop attack rows) | Sound File | Cyclop | attack | `creature_cyclops_attack_04.ogg` / `_01.ogg` | Current sound at 0ms, then `/Users/zrenault/Downloads/Sounds & Music/Sound Effects/Deadly Kombat Free version/body_hit_large_76.wav` at +600ms |

## Headless Knight (HeadlessHorseman, W4 Boss) — attack sound replaced
| Sheet Row | Column | Monster | Role | Old value | Correct value |
|-----------|--------|---------|------|-----------|---------------|
| (W4 Boss section, Headless Knight attack row) | Sound File | Headless Knight | attack | `mom_chaos_flame_strike_01.ogg` | `/Users/zrenault/Downloads/Sounds & Music/Sound Effects/Deadly Kombat Free version/blade_hit_07.wav` |

## King of Hell (AbyssalKing, W5 Final Boss) — attack sound timing
Attack sounds 1-3 now play +400ms after the attack animation starts (they were firing instantly).
Attack 4 (the laser, `moo_beam_stellar_converter_01.ogg`) stays at 0ms.
Timings are adjustable in the combined Animation + Sound tester (test.html) and will be refined from its JSON export.

## Volume level changes (if the doc tracks levels)
- `defeat` (Enemy Defeated Chime): 1.00 → 0.70
- `ui_click` (UI button click): 1.00 → 0.80
- World Victory music no longer loops (plays once)
