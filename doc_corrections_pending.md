# Sound Catalog Doc — Pending Corrections

Google Sheet: https://docs.google.com/spreadsheets/d/1irpppfcke55sxGfSCd0TNyf6UT9ThQjfdaElmebznMU

✅ ALL CORRECTIONS BELOW APPLIED 2026-12-14 (Session 17)
- 5 cell corrections applied (G73, G82, G87, G138, G139)
- 2 rows inserted (Flying Eye hit row 165, King of Hell special row 261)
- Section header updated (row 263)
- Headless Knight attack sound corrected (row 257)
- "Artist / Pack" column I added with ARRAYFORMULA auto-detection
- New "Artifacts" sheet added with all 142 artifacts and their powers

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

---

# Session 17 (2026-12-14) — no new audio keys

No new sounds or manifest changes this session. Gameplay/UI improvements only:

## Credits iOS memory fix (mobile crash prevention)
- Fight scene parallax layers (cbl1–5) and sprite boxes cleared before credits loads to free GPU textures
- Game board state (board, boardEffects) nulled before building credits DOM
- Background image (EndTitle.jpeg) delayed 1s after scene switch to prevent simultaneous memory spike
- Victory.png intro logo delayed 400ms
- All sprite images in credits now use `data-bg` lazy loading via IntersectionObserver (root: credits-wrap)
  — sprites load only as they scroll into view, not all at once
- Mobile JS scroll: replaced CSS `scrollUp` animation with `requestAnimationFrame` top-animation
  — avoids the browser compositing all 12 000px content into a single GPU texture layer
- End logo (DungeonDartTitle.png) loads at 85% scroll progress (timer on mobile, sentinel on desktop)
- Victory assets preloaded during name-entry screen (while user types, before credits opens)
- Credits DOM cleared on returnToMenu() to free memory on return

## Critical Hit system
- Base 2% crit chance for all players from game start
- When crit triggers: +50 bonus damage only (no explicit gold, no gold_per_dmg inflation)
- `⚡ CRITICAL HIT! +50` text flashes at top:18% of screen (above combo/dodge flash at 38%)
- Uses `artSum('crit')` — new specialEffect type `{type:'crit', value:N}`

## 20 new Critical Hit artifacts (IDs 123–142)
All use new `{type:'crit', value:N}` specialEffect, compatible with artSum().

**Common (12) — 1–3% crit:**
- ID:123 Jagged Blade: +1% crit, +3 dmg (Weapon_05)
- ID:124 Marrow Pick: +1% crit, first dart +4 bonus (Weapon_10)
- ID:125 Rusty Flail: +2% crit (Weapon_13)
- ID:126 Glass Dagger: +1% crit, +3g/fight (Misc_03)
- ID:127 Cracked Mirror: +2% crit, heal 1HP/dart (Misc_05)
- ID:128 Iron Brand: +2% crit, +2 dmg (Misc_07)
- ID:129 Crow Token: +1% crit, 6% dodge attacks (Misc_13)
- ID:130 Bone Ring: +2% crit, heal 1HP/dart (Accessory_03)
- ID:131 Fang Necklace: +1% crit, +2 dmg (Accessory_17)
- ID:132 Cracked Targe: +3% crit, +2 starting shield (Shield_13)
- ID:133 Iron Pauldron: +2% crit, +3 starting shield (Shield_18)
- ID:134 Scout's Plate: +3% crit, 6% dodge traps (Accessory_18)

**Rare (6) — 3–5% crit:**
- ID:135 Precision Blade: +3% crit, +5 dmg (Weapon_14)
- ID:136 Eagle Eye: +5% crit (Weapon_16)
- ID:137 Void Edge: +4% crit, 2 random numbers +12 bonus (Shield_21)
- ID:138 Storm Rune: +4% crit, +6 dmg (Misc_21)
- ID:139 Predator's Eye: +5% crit, +3 dmg (Misc_22)
- ID:140 Blood Pendant: +4% crit, 10% dodge attacks (Accessory_19)

**Legendary (2) — 10% crit:**
- ID:141 Titan's Sigil: +10% crit, +10 dmg (Weapon_18)
- ID:142 Void Crystal: +10% crit, heal 20HP on win (Misc_24)

## Dodge reduction across all existing artifacts (−20%)
All `{type:'dodge'}` and `{type:'trap_dodge'}` specialEffect values reduced by 20%:
25%→20%, 20%→16%, 15%→12%, 10%→8%, 8%→6%, 5%→4%
Effect description strings updated to match.
23 artifacts affected across Shields, Armor, Accessory, Misc sections.

## New Easy difficulty
- Three difficulties now: Easy / Normal / Hard
- Easy: enemy HP ×0.75 at fight start + player gets flat +15 dmg per dart
- Normal: unchanged (enemy incoming damage ×0.5)
- Hard: unchanged (default)
- renderDiffButtons handles 3 buttons; optDiffEasy button added to Options HTML

---

# Session 17 continued (2026-12-14, afternoon)

## Demon Slime — animation frame reorder + sound timing update
Custom frame sequence engine added to both index.html and test.html:
- New `attackFrameSeq` / `deadFrameSeq` arrays on CLASS_ANIMS config
- `playAnim` and `playAnimation` resolve custom sequence before playing
- `preloadFrames` accepts array (deduped) or count

**DemonSlime attack** — new frame sequence: `[7,6,5,4,3,2,1]` (7 frames, reverse sweep)
**DemonSlime death** — new frame sequence: `[1,16,17,18,19,20,21,22,2,3,4,5,6,7,8,9,10,11]` (18 frames)

**DemonSlime sound timing** (from tester export 2026-12-14T17:29:14Z):
- `m_demonslime_atk` (attack): t=50ms → t=300ms
- `m_demonslime_dead` (death): t=-100ms → t=200ms

## Frame Sequence Editor added to test.html
- Opens automatically when Attack or Death animation is selected
- Draggable sprite-preview tiles (HTML5 drag-and-drop reorder)
- Left-click tile = frame +1, right-click = frame −1, ✕ = remove
- Editable text field (comma-separated) with ✓ Apply
- ▶ Play, ↺ Default, ⧉ Dup last buttons
- Changes live-update CLASS_ANIMS so Export JSON captures them

## Credits scene fixes
- Background (EndTitle.jpeg) now visible: `background:''` now clears gradient
  BEFORE setting backgroundImage (previous order wiped JPEG immediately)
- Scroll speed: 300s → 180s (CSS), 240s → 150s (mobile JS)
- Scroll range extended: −12000px → −16000px to accommodate taller content
- Sprite rows: 3-per-row → 2-per-row, gap 40px → 80px, row margin 40px
- End logo confirmed fixed-centered over scene (not inside scroll wrap)

## Artifact Combined Stats
- Crit % added: `⚡ Crit: X%` (shows 2% base + artifact bonuses)
- Order: Damage | Crit | Dodge | Life | Shield

## Crit system note (for sheet)
Critical Hit base = 2%. Each crit artifact adds via artSum('crit').
No audio key — purely visual (critFlashAnim at top:18% of screen).
