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
