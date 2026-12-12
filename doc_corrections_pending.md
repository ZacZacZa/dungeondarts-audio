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

---

# Session 15b additions (2026-12-11, evening) — also pending

All timing offsets from the Animation + Sound tester export have been applied to the game
(65 classes, including hero dart throws). The sheet does not track per-sound timing, so only
the source-file changes below need sheet updates:

| Monster | Role | Old source | New source |
|---------|------|-----------|------------|
| Dragon Lord | attack | `Golem attack.ogg` (was `m_dragonlord_atk`) | 3 timed sounds per attack: `07_human_atk_sword_3.wav` (attacks 1+3), `punch90_ogg/ambience/fire_firewall_erupt_02.ogg` (attack 2) |
| Archer | attack | `Bow Attack 2.ogg` | `Free Fantasy SFX Pack/.../Bow Attacks Hits and Blocks/Bow Impact Hit 2.ogg` (NEW key `m_archer_bowhit`, Archer only; Centaur keeps the axe hit) |
| Night Borne | attack | single sound | 2 sounds: current + `Minifantasy_Dungeon_SFX/07_human_atk_sword_1.wav` |
| Cerberus | attack | single sound | 2 sounds: current + `Minifantasy_Dungeon_SFX/07_human_atk_sword_1.wav` |
| King of Hell | death | single death sound | 2 sounds: `punch90_ogg/scifi/scifi_forcefield_zap_02.ogg` at 0ms, then the current death sound at +250ms |
| Mimic | intro (opening) | none | `chest_open` (TomMusic Chest Open 2 — same as loot chest) |
| Sorcerer | intro (appear) | none | `punch90_ogg/magic/magic_summon_01.ogg` (NEW key `m_sorcerer_appear`) |
| Archdemon | death | old source | `Classic Arcade SFX/Explosions/Explosion.wav` |
| Dragon (W1) | attack | old source | `RPG_Essentials_Free/10_Battle_SFX/03_Claw_03.wav` |
| Archer | attack | old source | `punch90_ogg/combat/combat_axe_hit_03.ogg` |
| Cyclop | attack | 1 sound per attack | All 3 attacks have 2 sounds: attacks 1+3 add `Deadly Kombat Free version/body_hit_large_76.wav` (key `m_bodyhit_76`), attack 2 adds `punch90_ogg/moo/moo_beam_phasor_01.ogg` (`m_bodyhit_large`) |
| Demon Slime | death | old source | `Deadly Kombat Free version/fire_punch_finisher_06.wav` |

---

# Session 16 (2026-12-12) — no new audio keys

No new sounds or manifest changes this session. Gameplay/UI improvements only:

- **Sage's Scroll** artifact: behavior changed from "reveal all board tiles at fight start" to "+15 dart damage".
  The `reveal_board` specialEffect removed; artifact now increments `dartBonus` by 15.
- **Difficulty setting**: "Normal" (enemy damage ×0.5) and "Hard" (unchanged) added to Options menu.
  Stored in localStorage `ddDifficulty`, default is "hard".
- **Tile Effects panel**: redesigned to full-screen overlay with bigger fonts (22px chips, 38px title).
- **King of Hell info**: the `?` button now correctly lists all his powers instead of "No special tile effects."
- **Health bar shield**: shield HP now shows proportionally even at full HP (bar scales HP+shield together).
- **Artifact inventory**: combined stats summary at top (Damage/Dodge/Life/Shield).
- **Damage numbers**: red floating number appears on-screen when player takes damage (like combo flash).
- **Dodge flash**: made larger (80px), brighter blue, with "DODGED!" text.
- **Logo flash-in**: title logo fades in at 0.5s with a bright flash animation; music autoplay attempted then.
- **High scores**: bigger fonts (32px top entry, 24px rest) and wider table (95% width).

---

# Session 16 continued (2026-12-12, afternoon) — no new audio keys

Additional fixes applied this session (all gameplay/UI, no new audio):
- Credits iOS crash: scroll animation range reduced (-40000px → -12000px), sprites skipped on mobile, enemy/artifact lists deduplicated and pre-filtered before DOM insertion
- Credits replay crash (second win): fixed credIntroFade animation not restarting (animation='none' + reflow trick), stale IntersectionObserver now properly disconnected
- Debug logger: window.onerror + scene-tracking in localStorage, iOS page-kill detection, fixed Copy button
- HP bars aligned (align-items:flex-start on enemy bar wrapper)
- Curse challenge numbers randomized (1–20)
- Tile effect panel icons, power tooltip icons, shield label font size, gold font size
- Artifact inventory: Combined Stats centered title + single row, scroll-to-top on open
- Damage numbers: player-side left, enemy-side right
- Difficulty Normal/Hard in Options (Normal = ×0.5 incoming damage)
- ui_click level: 1.0 → 0.80 → 0.40 → 0.32 → 0.16 → 0.08 → 0.02
