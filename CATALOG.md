# Dungeon Darts — Sound Catalog

Every sound in the game: where it is used, its source file, its author, and its current volume level. Generated automatically from the game code (`index.html`) and the conversion manifest, so it always matches the deployed game.

Last generated: 2026-12-11 (audio system complete).

## How volumes work

- **Master volumes** (Options menu, defaults): Music 30%, SFX 65%
- **Group gains**: Enemy SFX ×0.80, Hero SFX ×0.80
- **Music**: Master Music × per-track level (table below)
- **One-shot SFX**: Master SFX × group gain × per-sound level (default 1.00)
- **Loops** (ambience, idles): Master SFX × group gain (enemy) × per-sound level

Levels shown in the tables are the per-sound / per-track values; anything not listed is 1.00. Machine-readable copy: `levels.json`.

## Music (13 tracks)

| Key | Used in | Level | Source file | Author |
|---|---|---|---|---|
| `main_title` | Main menu, character select, high scores, world map | 0.74 | Main title.wav | Bit By Bit |
| `world1` | World 1 battles | 0.70 | Coast World.wav | Bit By Bit |
| `world2` | World 2 battles | 0.83 | Forest World2.wav | Bit By Bit |
| `world3` | World 3 battles | 0.80 | Desert World.wav | Bit By Bit |
| `world4` | World 4 battles | 0.81 | Snow World.wav | Bit By Bit |
| `boss` | Boss battles (W1-4) | 0.90 | Boss Level.wav | Bit By Bit |
| `world5` | World 5 — King of Hell | 0.95 | Hell King.wav | Bit By Bit |
| `campfire` | Campfire scene | 0.25 | Forest Night.mp3 | Bit By Bit |
| `merchant` | Merchant shop | 0.80 | Peaceful Village.mp3 | Bit By Bit |
| `curse` | Curse statue | 0.60 | Curse Level.mp3 | Bit By Bit |
| `victory` | World victory | 0.65 | Success.wav | Bit By Bit |
| `game_over` | Game over / defeat name entry | 0.80 | Game over.mp3 | Bit By Bit |
| `credits` | End credits | 0.80 | End Credit.wav | Bit By Bit |

## Hero sounds (4 playable characters)

### Mayan (`Mayan_Female`)

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Dart throw 1 (+100ms) | `h_mayan_1` | 1.00 | face_hit_small_13.wav | Daniel SoundsGood — Deadly Kombat |
| Dart throw 2 (+100ms) | `h_mayan_2` | 1.00 | body_hit_large_76.wav | Daniel SoundsGood — Deadly Kombat |
| Dart throw 3 | `h_mayan_3` | 1.00 | body_hit_finisher_27.wav | Daniel SoundsGood — Deadly Kombat |
| Takes a hit | `hero_hit` | 1.00 | 21_orc_damage_3.wav | Leohpaz — Minifantasy |
| Death | `hero_dead` | 1.00 | lose-9.wav | mOsh — 8-bit SFX Library |

### Assassin (`Assassin_Male`)

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Dart throw 1 | `h_assassin_1` | 1.00 | combat_sword_flesh_04.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Dart throw 2 | `h_assassin_2` | 1.00 | combat_sword_flesh_06.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Dart throw 3 (+-200ms) | `h_assassin_3` | 1.00 | Sword Attack 3.ogg | TomMusic (tommusic.itch.io) |
| Takes a hit | `hero_hit` | 1.00 | 21_orc_damage_3.wav | Leohpaz — Minifantasy |
| Death | `hero_dead` | 1.00 | lose-9.wav | mOsh — 8-bit SFX Library |

### Pirate (`Pirate_Male`)

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Dart throw 1 | `h_pirate_1` | 1.00 | punch_short_whoosh_16.wav | Daniel SoundsGood — Deadly Kombat |
| Dart throw 2 (+50ms) | `h_pirate_2` | 1.00 | punch_short_whoosh_30.wav | Daniel SoundsGood — Deadly Kombat |
| Dart throw 3 | `h_pirate_3` | 1.00 | Pirate Gun.ogg | uncredited |
| Takes a hit | `hero_hit` | 1.00 | 21_orc_damage_3.wav | Leohpaz — Minifantasy |
| Death | `hero_dead` | 1.00 | lose-9.wav | mOsh — 8-bit SFX Library |

### Kings Guard (`Kings_Guard_Male`)

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Dart throw 1 (+150ms) | `h_guard_1` | 1.00 | metal_punch_finisher_07.wav | Daniel SoundsGood — Deadly Kombat |
| Dart throw 2 (+50ms) | `h_guard_2` | 1.00 | metal_punch_06.wav | Daniel SoundsGood — Deadly Kombat |
| Dart throw 3 (+50ms) | `h_guard_3` | 1.00 | blade_hit_07.wav | Daniel SoundsGood — Deadly Kombat |
| Takes a hit | `hero_hit` | 1.00 | 21_orc_damage_3.wav | Leohpaz — Minifantasy |
| Death | `hero_dead` | 1.00 | lose-9.wav | mOsh — 8-bit SFX Library |

## Monsters by world

All 45 enemies. `m_disappear` is the shared death sound for the 10 monsters that fade away instead of playing a death animation (Archer, Bandit, Barbarian, Dark Knight, Fire Hound, Flying Eye, Hound, Jellyfish, Minotaur, Sorcerer) — one level slider covers all of them.

### World 1 — The Coast

#### Dwarf Warrior (Normal) — `DwarfWarrior`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Attack 1 (+250ms) | `m_dwarfwarrior_atk` | 1.00 | 07_human_atk_sword_1.wav | Leohpaz — Minifantasy |
| Hit | `m_dwarfwarrior_hit` | 1.00 | anime_boy_hurt_02.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Death | `m_dwarfwarrior_dead` | 1.00 | voice_dwarf_male_death_02.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

#### Tiny Knight (Normal) — `FullKnight`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Attack 1 (+300ms) | `m_fullknight_atk1` | 1.00 | 07_human_atk_sword_3.wav | Leohpaz — Minifantasy |
| Attack 2 (+400ms) | `m_fullknight_atk2` | 1.00 | 07_human_atk_sword_2.wav | Leohpaz — Minifantasy |
| Attack 3 (+450ms) | `m_dwarfwarrior_atk` | 1.00 | 07_human_atk_sword_1.wav | Leohpaz — Minifantasy |
| Hit | `m_fullknight_hit` | 1.00 | anime_male_hero_hurt_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Death | `m_fullknight_dead` | 1.00 | voice_male_strong_death_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

#### Lizardman (Normal) — `Lizardman`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Attack 1 (+200ms) | `h_assassin_3` | 1.00 | Sword Attack 3.ogg | TomMusic (tommusic.itch.io) |
| Attack 2 | `m_lizardman_atk2` | 1.00 | kaiju_tail_swipe_02.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 3 (+200ms) | `m_lizardman_atk2` | 1.00 | kaiju_tail_swipe_02.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Hit | `m_vikingq_hit` | 1.00 | face_hit_small_01.wav | Daniel SoundsGood — Deadly Kombat |
| Death | `m_lizardman_dead` | 1.00 | creature_snake_death_03.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

#### Hound (Normal) — `hound`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Attack 1 | `m_hound_atk` | 1.00 | animal_dog_bark_04.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 2 (+50ms) | `m_hound_atk` | 1.00 | animal_dog_bark_04.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Hit | `m_hound_hit` | 1.00 | animal_lion_hurt_03.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Death | `m_disappear` | 1.00 | mom_death_animate_dead_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

#### Highlander (Normal) — `Highlander_Male`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Attack 1 (+200ms) | `m_highlander_atk1` | 1.00 | combat_sword_parry_04.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 2 (+200ms) | `m_highlander_atk2` | 1.00 | 17_orc_atk_sword_2.wav | Leohpaz — Minifantasy |
| Attack 3 (+100ms) | `m_highlander_atk3` | 1.00 | 27_sword_miss_3.wav | Leohpaz — Minifantasy |
| Hit | `m_highlander_hit` | 1.00 | 21_orc_damage_1.wav | Leohpaz — Minifantasy |
| Death | `m_highlander_dead` | 1.00 | creature_giant_death_04.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

#### Storm Jellyfish (Normal) — `Jellyfish`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Attack 1 (+50ms) | `m_jellyfish_atk` | 1.00 | scifi_energy_sword_swing_04.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Hit | `m_jellyfish_hit` | 1.00 | creature_elem_air_hurt_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Death | `m_disappear` | 1.00 | mom_death_animate_dead_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

#### Viking (Normal) — `Viking_Male`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Attack 1 (+-50ms) | `m_viking_atk1` | 1.00 | combat_sword_flesh_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 2 | `m_viking_atk2` | 1.00 | 07_human_atk_sword_2.wav | Leohpaz — Minifantasy |
| Attack 3 (+100ms) | `m_viking_atk3` | 1.00 | 17_orc_atk_sword_2.wav | Leohpaz — Minifantasy |
| Hit | `m_viking_hit` | 1.00 | face_hit_small_01.wav | Daniel SoundsGood — Deadly Kombat |
| Death | `m_viking_dead` | 1.00 | creature_djinn_death_03.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

#### Viking Queen (Normal) — `Viking_Female`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Attack 1 (+-100ms) | `m_vikingq_atk1` | 1.00 | 07_human_atk_sword_2.wav | Leohpaz — Minifantasy |
| Attack 2 | `m_vikingq_atk2` | 1.00 | anime_sword_shing_02.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 3 (+50ms) | `m_vikingq_atk3` | 1.00 | 07_human_atk_sword_2.wav | Leohpaz — Minifantasy |
| Hit | `m_vikingq_hit` | 1.00 | face_hit_small_01.wav | Daniel SoundsGood — Deadly Kombat |
| Death | `m_vikingq_dead` | 1.00 | voice_dwarf_female_death_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

#### Witch (Normal) — `Witch`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Attack 1 (+100ms) | `m_witch_atk` | 1.00 | mom_chaos_fireball_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 2 (+50ms) | `m_witch_atk` | 1.00 | mom_chaos_fireball_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 3 (+150ms) | `m_witch_atk` | 1.00 | mom_chaos_fireball_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Hit | `m_witch_hit` | 1.00 | creature_goblin_hurt_05.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Death | `m_witch_dead` | 1.00 | creature_vampire_death_02.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

#### Skeleton Soldier (Normal) — `SkeletonSoldier`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Attack 1 (+50ms) | `m_skeletonsoldier_atk1` | 1.00 | 17_orc_atk_sword_1.wav | Leohpaz — Minifantasy |
| Attack 2 | `m_skeletonsoldier_atk2` | 1.00 | Sword Attack 1.ogg | TomMusic (tommusic.itch.io) |
| Hit | `m_vikingq_hit` | 1.00 | face_hit_small_01.wav | Daniel SoundsGood — Deadly Kombat |
| Death | `m_skeletonsoldier_dead` | 1.00 | creature_chimera_death_02.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

#### Archdemon (Elite) — `Archdemon_Male`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Idle loop | `m_archdemon_idle` | 0.22 | creature_dragon_wing_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 1 (+50ms) | `m_archdemon_atk1` | 1.00 | combat_sword_parry_04.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 2 (+250ms) | `m_archdemon_atk2` | 1.00 | anime_sword_shing_02.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 3 | `m_archdemon_atk3` | 1.00 | 07_human_atk_sword_2.wav | Leohpaz — Minifantasy |
| Hit | `m_archdemon_hit` | 1.00 | 21_orc_damage_1.wav | Leohpaz — Minifantasy |
| Death (+50ms) | `m_archdemon_dead` | 1.00 | Explosion.wav | uncredited |

#### Dragon (Elite) — `Dragon2D`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Attack 1 (+800ms) | `m_dragon_atk` | 1.00 | 03_Claw_03.wav | Leohpaz — RPG Essentials |
| Attack 2 (+550ms) | `m_dragon_atk` | 1.00 | 03_Claw_03.wav | Leohpaz — RPG Essentials |
| Hit | `m_dragon_hit` | 1.00 | creature_basilisk_hurt_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Death | `m_dragon_dead` | 1.00 | creature_kraken_death_02.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

#### Medusa (Elite) — `Medusa`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Attack 1 (+150ms) | `m_medusa_atk1` | 1.00 | creature_basilisk_attack_02.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 2 | `m_medusa_atk2` | 1.00 | creature_basilisk_attack_04.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 3 (+200ms) | `m_medusa_atk2` | 1.00 | creature_basilisk_attack_04.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Hit | `m_medusa_hit` | 1.00 | animal_fox_hurt_03.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Death | `m_medusa_dead` | 1.00 | creature_hydra_death_02.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

#### Minotaur (Elite) — `Minotaur`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Attack 1 sound 1 (+600ms) | `h_assassin_1` | 1.00 | combat_sword_flesh_04.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 1 sound 2 (+1250ms) | `h_assassin_1` | 1.00 | combat_sword_flesh_04.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 2 sound 1 (+600ms) | `h_assassin_1` | 1.00 | combat_sword_flesh_04.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 2 sound 2 (+1300ms) | `h_assassin_1` | 1.00 | combat_sword_flesh_04.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 3 sound 1 (+600ms) | `h_assassin_1` | 1.00 | combat_sword_flesh_04.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 3 sound 2 (+1150ms) | `h_assassin_1` | 1.00 | combat_sword_flesh_04.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Hit | `m_minotaur_hit` | 1.00 | creature_griffin_hurt_02.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Death | `m_disappear` | 1.00 | mom_death_animate_dead_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

#### Golem (Boss) — `StoneGolem`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Attack 1 sound 1 (+250ms) | `m_golem_crack` | 1.00 | mat_stone_crack_04.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 1 sound 2 (+700ms) | `m_golem_roar` | 1.00 | mom_nature_stone_giant_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Hit | `m_stonegolem_hit` | 1.00 | Stone Run 1.ogg | TomMusic (tommusic.itch.io) |
| Death (+450ms) | `m_stonegolem_dead` | 1.00 | Rock Wall 2.ogg | TomMusic (tommusic.itch.io) |

### World 2 — The Cursed Forest

#### Archer (Normal) — `Archer`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Attack 1 (+50ms) | `m_archer_bowhit` | 1.00 | Bow Impact Hit 2.ogg | TomMusic (tommusic.itch.io) |
| Hit | `m_archer_hit` | 1.00 | voice_dwarf_male_hurt_04.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Death | `m_disappear` | 1.00 | mom_death_animate_dead_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

#### Bandit (Normal) — `bandit`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Attack 1 (+50ms) | `m_bandit_atk1` | 1.00 | combat_knife_throw_04.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 2 (+-50ms) | `m_bandit_atk2` | 1.00 | scifi_energy_sword_clash_04.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 3 (+250ms) | `m_bandit_atk2` | 1.00 | scifi_energy_sword_clash_04.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Hit | `m_bandit_hit` | 1.00 | voice_dwarf_male_hurt_02.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Death | `m_disappear` | 1.00 | mom_death_animate_dead_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

#### Centaur (Normal) — `Centaur`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Attack 1 (+300ms) | `m_archer_atk` | 1.00 | combat_axe_hit_03.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Hit | `m_centaur_hit` | 1.00 | creature_centaur_hurt_05.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Death | `m_centaur_dead` | 1.00 | creature_centaur_death_03.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

#### Fungal Beast (Normal) — `ForestMushroom`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Attack 1 (+650ms) | `m_forestmushroom_atk` | 1.00 | magic_poison_impact_03.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Hit | `m_forestmushroom_hit` | 1.00 | creature_gnoll_hurt_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Death | `m_forestmushroom_dead` | 1.00 | creature_basilisk_death_05.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

#### Goblin (Normal) — `Goblin2D`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Attack 1 (+50ms) | `m_goblin_atk1` | 1.00 | Sword Attack 1.wav | TomMusic (tommusic.itch.io) |
| Attack 2 | `m_goblin_atk2` | 1.00 | Sword Attack 2.ogg | TomMusic (tommusic.itch.io) |
| Attack 3 (+200ms) | `m_goblin_atk2` | 1.00 | Sword Attack 2.ogg | TomMusic (tommusic.itch.io) |
| Hit | `m_goblin_hit` | 1.00 | creature_giantmantis_hurt_03.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Death | `m_goblin_dead` | 1.00 | creature_goblin_death_05.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

#### Gryphon (Normal) — `Gryphon`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Idle loop | `m_gryphon_idle` | 0.50 | creature_dragon_wing_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 1 (+350ms) | `h_guard_2` | 1.00 | metal_punch_06.wav | Daniel SoundsGood — Deadly Kombat |
| Attack 2 (+50ms) | `m_gryphon_atk2` | 1.00 | baseball_hit_2.wav | uncredited |
| Attack 3 (+400ms) | `m_gryphon_atk2` | 1.00 | baseball_hit_2.wav | uncredited |
| Hit | `m_gryphon_hit` | 1.00 | creature_giantbat_hurt_02.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Death | `m_gryphon_dead` | 1.00 | creature_griffin_death_02.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

#### Ninja (Normal) — `Ninja_Male`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Attack 1 (+300ms) | `m_ninja_atk1` | 1.00 | 07_human_atk_sword_2.wav | Leohpaz — Minifantasy |
| Attack 2 | `m_ninja_atk2` | 1.00 | 27_sword_miss_3.wav | Leohpaz — Minifantasy |
| Attack 3 | `m_ninja_atk3` | 1.00 | combat_sword_flesh_05.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Hit | `m_ninja_hit` | 1.00 | 11_human_damage_2.wav | Leohpaz — Minifantasy |
| Death | `m_ninja_dead` | 1.00 | foley_body_fall_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

#### Poison Skull (Normal) — `PoisonSkull`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Attack 1 (+550ms) | `m_poisonskull_atk` | 1.00 | magic_poison_impact_04.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Hit | `m_poisonskull_hit` | 1.00 | creature_imp_hurt_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Death | `m_poisonskull_dead` | 1.00 | creature_djinn_death_02.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

#### Samurai (Normal) — `Samurai_Male`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Attack 1 | `m_samurai_atk1` | 1.00 | 07_human_atk_sword_1.wav | Leohpaz — Minifantasy |
| Attack 2 (+100ms) | `m_samurai_atk2` | 1.00 | combat_sword_flesh_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 3 | `m_samurai_atk3` | 1.00 | 17_orc_atk_sword_2.wav | Leohpaz — Minifantasy |
| Hit | `m_samurai_hit` | 1.00 | 11_human_damage_2.wav | Leohpaz — Minifantasy |
| Death | `m_samurai_dead` | 1.00 | foley_body_fall_02.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

#### Satyr (Normal) — `Satyr`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Attack 1 | `m_satyr_atk` | 1.00 | Bow Attack 2.wav | TomMusic (tommusic.itch.io) |
| Hit | `m_satyr_hit` | 1.00 | combat_spear_hit_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Death | `m_satyr_dead` | 1.00 | creature_djinn_death_05.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

#### Archangel (Elite) — `Archangel_Male`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Idle loop | `m_archangel_idle` | 0.40 | creature_dragon_wing_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 1 (+150ms) | `m_archangel_atk1` | 1.00 | 27_sword_miss_3.wav | Leohpaz — Minifantasy |
| Attack 2 | `m_archangel_atk2` | 1.00 | anime_sword_shing_02.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 3 (+-50ms) | `m_archangel_atk3` | 1.00 | combat_sword_flesh_05.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Hit | `m_archangel_hit` | 1.00 | Sword Impact Hit 3.ogg | TomMusic (tommusic.itch.io) |
| Death | `m_archangel_dead` | 1.00 | 24_orc_death_spin.wav | Leohpaz — Minifantasy |

#### Cyclop (Elite) — `Cyclops`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Attack 1 sound 1 | `m_cyclops_atk1` | 1.00 | creature_cyclops_attack_04.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 1 sound 2 (+900ms) | `m_bodyhit_76` | 1.00 | body_hit_large_76.wav | Daniel SoundsGood — Deadly Kombat |
| Attack 2 sound 1 | `m_cyclops_atk2` | 1.00 | creature_cyclops_attack_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 2 sound 2 (+850ms) | `m_bodyhit_large` | 1.00 | moo_beam_phasor_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 3 sound 1 (+50ms) | `m_cyclops_atk2` | 1.00 | creature_cyclops_attack_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 3 sound 2 (+900ms) | `m_bodyhit_76` | 1.00 | body_hit_large_76.wav | Daniel SoundsGood — Deadly Kombat |
| Hit | `m_cyclops_hit` | 1.00 | creature_cyclops_hurt_05.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Death | `m_cyclops_dead` | 1.00 | creature_giant_death_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

#### Executioner (Elite) — `Executioner_Male`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Attack 1 (+150ms) | `m_executioner_atk1` | 1.00 | combat_warhammer_hit_02.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 2 | `m_executioner_atk2` | 1.00 | combat_warhammer_hit_03.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 3 | `m_executioner_atk3` | 1.00 | 15_human_dash_1.wav | Leohpaz — Minifantasy |
| Hit | `m_executioner_hit` | 1.00 | Sword Impact Hit 1.ogg | TomMusic (tommusic.itch.io) |
| Death | `m_executioner_dead` | 1.00 | creature_giant_death_02.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

#### Gargoyle (Elite) — `Gargoyle`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Idle loop | `m_gryphon_idle` | 0.50 | creature_dragon_wing_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 1 (+600ms) | `m_gargoyle_atk1` | 1.00 | creature_dragon_wing_04.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 2 (+400ms) | `m_gargoyle_atk2` | 1.00 | creature_phoenix_wing_05.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 3 (+500ms) | `m_gargoyle_atk2` | 1.00 | creature_phoenix_wing_05.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Hit | `m_gargoyle_hit` | 1.00 | creature_djinn_hurt_04.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Death | `m_gargoyle_dead` | 1.00 | creature_elem_earth_death_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

#### Dragon Lord (Boss) — `DragonLord`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Attack 1 sound 1 (+350ms) | `m_sword_3` | 1.00 | 07_human_atk_sword_3.wav | Leohpaz — Minifantasy |
| Attack 1 sound 2 (+650ms) | `m_sword_3` | 1.00 | 07_human_atk_sword_3.wav | Leohpaz — Minifantasy |
| Attack 1 sound 3 (+1050ms) | `m_sword_3` | 1.00 | 07_human_atk_sword_3.wav | Leohpaz — Minifantasy |
| Attack 2 sound 1 (+250ms) | `m_dragonlord_fire` | 1.00 | fire_firewall_erupt_02.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 2 sound 2 (+500ms) | `m_dragonlord_fire` | 1.00 | fire_firewall_erupt_02.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 2 sound 3 (+900ms) | `m_dragonlord_fire` | 1.00 | fire_firewall_erupt_02.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 3 sound 1 (+350ms) | `m_sword_3` | 1.00 | 07_human_atk_sword_3.wav | Leohpaz — Minifantasy |
| Attack 3 sound 2 (+500ms) | `m_sword_3` | 1.00 | 07_human_atk_sword_3.wav | Leohpaz — Minifantasy |
| Attack 3 sound 3 (+900ms) | `m_sword_3` | 1.00 | 07_human_atk_sword_3.wav | Leohpaz — Minifantasy |
| Hit (+-100ms) | `m_dragonlord_hit` | 1.00 | creature_demon_hurt_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Death (+500ms) | `m_dragonlord_dead` | 1.00 | creature_minotaur_death_02.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

### World 3 — The Desert Canyon

#### Vampire Bat (Normal) — `Bat`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Idle loop | `m_bat_idle` | 0.22 | creature_dragon_wing_05.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 1 (+500ms) | `m_bat_atk` | 1.00 | animal_bat_screech_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Hit | `m_bat_hit` | 1.00 | creature_giantbeetle_hurt_03.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Death | `m_bat_dead` | 1.00 | creature_giantmosquito_death_02.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

#### Dark Knight (Normal) — `dark_knight`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Attack 1 (+200ms) | `m_darkknight_atk1` | 1.00 | combat_axe_hit_02.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 2 | `m_darkknight_atk2` | 1.00 | combat_axe_hit_04.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Hit | `m_darkknight_hit` | 1.00 | voice_male_strong_hurt_02.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Death | `m_disappear` | 1.00 | mom_death_animate_dead_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

#### Flying Eye (Normal) — `FlyingEye`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Idle loop | `m_flyingeye_idle` | 0.13 | creature_phoenix_wing_03.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 1 (+500ms) | `m_gargoyle_atk1` | 1.00 | creature_dragon_wing_04.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 2 (+350ms) | `m_gargoyle_atk1` | 1.00 | creature_dragon_wing_04.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 3 (+400ms) | `m_gargoyle_atk1` | 1.00 | creature_dragon_wing_04.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Hit | `m_vikingq_hit` | 1.00 | face_hit_small_01.wav | Daniel SoundsGood — Deadly Kombat |
| Death | `m_disappear` | 1.00 | mom_death_animate_dead_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

#### Harpy (Normal) — `Harpy`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Idle loop | `m_bat_idle` | 0.22 | creature_dragon_wing_05.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 1 (+400ms) | `m_harpy_atk` | 1.00 | creature_cockatrice_attack_05.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 2 (+500ms) | `m_harpy_atk` | 1.00 | creature_cockatrice_attack_05.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 3 (+500ms) | `m_harpy_atk` | 1.00 | creature_cockatrice_attack_05.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Hit | `m_harpy_hit` | 1.00 | creature_cockatrice_hurt_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Death | `m_harpy_dead` | 1.00 | creature_harpy_death_03.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

#### Fire Hound (Normal) — `hound_variant`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Attack 1 | `m_hound_atk` | 1.00 | animal_dog_bark_04.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 2 (+150ms) | `m_hound_atk` | 1.00 | animal_dog_bark_04.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Hit | `m_firehound_hit` | 1.00 | creature_hellhound_hurt_02.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Death | `m_disappear` | 1.00 | mom_death_animate_dead_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

#### Mimic (Normal) — `Mimic2D`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Attack 1 (+1000ms) | `m_mimic_atk` | 1.00 | combat_punch_heavy_02.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 2 (+950ms) | `m_mimic_atk` | 1.00 | combat_punch_heavy_02.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 3 (+950ms) | `m_mimic_atk` | 1.00 | combat_punch_heavy_02.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Hit | `m_mimic_hit` | 1.00 | creature_elem_water_hurt_05.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Death | `m_mimic_dead` | 1.00 | creature_golem_death_02.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Intro (startAnim) (+1400ms) | `chest_open` | 0.70 | Chest Open 2.wav | TomMusic (tommusic.itch.io) |

#### Skeleton Guard (Normal) — `SkeletonMage`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Attack 1 (+-250ms) | `m_skeletonmage_atk` | 1.00 | creature_skeleton_death_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 2 (+-150ms) | `m_skeletonmage_atk` | 1.00 | creature_skeleton_death_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Hit (+-250ms) | `m_skeletonmage_hit` | 1.00 | creature_gargoyle_hurt_02.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Death (+600ms) | `m_skeletonmage_dead` | 1.00 | creature_skeleton_death_05.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

#### Slime (Normal) — `Slime`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Attack 1 (+850ms) | `m_slime_atk` | 1.00 | liq_slime_splash_02.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Hit (+-350ms) | `m_slime_hit` | 1.00 | creature_giantbee_hurt_02.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Death | `m_slime_dead` | 1.00 | creature_slime_death_02.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

#### Spartan (Normal) — `Spartan_Male`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Attack 1 (+50ms) | `m_spartan_atk1` | 1.00 | 07_human_atk_sword_1.wav | Leohpaz — Minifantasy |
| Attack 2 (+-100ms) | `m_spartan_atk2` | 1.00 | combat_spear_hit_05.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 3 | `m_spartan_atk3` | 1.00 | combat_spear_hit_04.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Hit | `m_spartan_hit` | 1.00 | Sword Impact Hit 3.ogg | TomMusic (tommusic.itch.io) |
| Death | `m_spartan_dead` | 1.00 | foley_body_fall_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

#### Werewolf (Normal) — `Werewolf`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Attack 1 (+50ms) | `m_werewolf_atk1` | 1.00 | Bow Impact Hit 2.ogg | TomMusic (tommusic.itch.io) |
| Attack 2 | `h_mayan_3` | 1.00 | body_hit_finisher_27.wav | Daniel SoundsGood — Deadly Kombat |
| Attack 3 (+100ms) | `h_mayan_3` | 1.00 | body_hit_finisher_27.wav | Daniel SoundsGood — Deadly Kombat |
| Hit (+-200ms) | `m_werewolf_hit` | 1.00 | creature_hellhound_hurt_03.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Death | `m_werewolf_dead` | 1.00 | animal_wolf_aware_04.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

#### Demon Slime (Elite) — `DemonSlime`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Attack 1 (+50ms) | `m_demonslime_atk` | 1.00 | liq_acid_burn_03.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Hit | `m_demonslime_hit` | 1.00 | creature_giant_hurt_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Death (+-100ms) | `m_demonslime_dead` | 1.00 | fire_punch_finisher_06.wav | Daniel SoundsGood — Deadly Kombat |

#### Fire Knight (Elite) — `Fire_Knight_Male`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Attack 1 (+-350ms) | `m_fireknight_atk1` | 1.00 | fire_punch_02.wav | Daniel SoundsGood — Deadly Kombat |
| Attack 2 (+-150ms) | `m_fireknight_atk2` | 1.00 | fire_ignite_02.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 3 (+100ms) | `m_fireknight_atk3` | 1.00 | magic_fireball_cast_04.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Hit (+-50ms) | `m_fireknight_hit` | 1.00 | face_hit_small_01.wav | Daniel SoundsGood — Deadly Kombat |
| Death (+-50ms) | `m_fireknight_dead` | 1.00 | creature_elem_fire_death_02.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

#### Flying Demon (Elite) — `FlyingDemon`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Idle loop | `m_bat_idle` | 0.22 | creature_dragon_wing_05.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 1 | `m_flyingdemon_atk` | 1.00 | 52_Dive_02.wav | Leohpaz — RPG Essentials |
| Attack 2 (+50ms) | `m_flyingdemon_atk` | 1.00 | 52_Dive_02.wav | Leohpaz — RPG Essentials |
| Attack 3 (+300ms) | `m_flyingdemon_atk` | 1.00 | 52_Dive_02.wav | Leohpaz — RPG Essentials |
| Hit (+-100ms) | `m_gargoyle_hit` | 1.00 | creature_djinn_hurt_04.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Death | `m_flyingdemon_dead` | 1.00 | creature_slime_death_03.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

#### Giant Knight (Elite) — `HugeKnight`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Attack 1 (+600ms) | `m_hugeknight_atk` | 1.00 | combat_axe_hit_03.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 2 (+450ms) | `m_hugeknight_atk` | 1.00 | combat_axe_hit_03.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 3 (+450ms) | `m_hugeknight_atk` | 1.00 | combat_axe_hit_03.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Hit (+100ms) | `m_hugeknight_hit` | 1.00 | creature_elem_earth_hurt_05.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Death | `m_hugeknight_dead` | 1.00 | creature_ogre_death_04.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

#### Demon Boss (Boss) — `DemonBoss`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Attack 1 (+50ms) | `m_demonboss_atk` | 1.00 | fire_punch_02.wav | Daniel SoundsGood — Deadly Kombat |
| Hit (+-100ms) | `m_demonboss_hit` | 1.00 | animal_bear_hurt_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Death | `m_demonboss_dead` | 1.00 | creature_vampire_death_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

### World 4 — The Frozen Valley

#### Barbarian (Normal) — `barbarian`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Attack 1 (+-50ms) | `m_darkknight_atk1` | 1.00 | combat_axe_hit_02.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Hit (+-200ms) | `m_barbarian_hit` | 1.00 | creature_giant_hurt_05.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Death | `m_disappear` | 1.00 | mom_death_animate_dead_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

#### Imp (Normal) — `Imp`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Attack 1 (+50ms) | `m_imp_atk` | 1.00 | 03_Claw_03.wav | Leohpaz — RPG Essentials |
| Hit | `m_poisonskull_hit` | 1.00 | creature_imp_hurt_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Death (+-100ms) | `m_imp_dead` | 1.00 | creature_naga_death_02.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

#### Orc (Normal) — `MaskedOrc`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Attack 1 (+50ms) | `m_maskedorc_atk` | 1.00 | foley_land_heavy_04.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Hit (+-100ms) | `m_maskedorc_hit` | 1.00 | creature_ogre_hurt_04.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Death (+-50ms) | `m_maskedorc_dead` | 1.00 | creature_mummy_death_03.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

#### Kobold (Normal) — `KoboldWarrior`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Attack 1 (+50ms) | `m_kobold_atk1` | 1.00 | combat_sword_stone_02.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 2 (+-100ms) | `m_kobold_atk2` | 1.00 | combat_sword_whoosh_02.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 3 (+100ms) | `m_kobold_atk3` | 1.00 | combat_sword_whoosh_06.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Hit | `m_hugeknight_hit` | 1.00 | creature_elem_earth_hurt_05.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Death | `m_kobold_dead` | 1.00 | creature_spider_death_05.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

#### Wizard (Normal) — `Wizard`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Attack 1 (+150ms) | `m_wizard_atk1` | 1.00 | Fireball 3.ogg | TomMusic (tommusic.itch.io) |
| Attack 2 (+-50ms) | `m_wizard_atk2` | 1.00 | liq_freeze_flash_05.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Hit (+-100ms) | `m_wizard_hit` | 1.00 | magic_fireball_impact_02.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Death | `m_wizard_dead` | 1.00 | creature_vampire_death_05.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

#### Night Borne (Normal) — `NightBorne`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Attack 1 sound 1 (+400ms) | `m_nightborne_atk` | 1.00 | magic_electricity_arc_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 1 sound 2 (+900ms) | `m_sword_1` | 1.00 | 07_human_atk_sword_1.wav | Leohpaz — Minifantasy |
| Attack 2 sound 1 (+400ms) | `m_nightborne_atk` | 1.00 | magic_electricity_arc_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 2 sound 2 (+900ms) | `m_sword_1` | 1.00 | 07_human_atk_sword_1.wav | Leohpaz — Minifantasy |
| Attack 3 sound 1 (+400ms) | `m_nightborne_atk` | 1.00 | magic_electricity_arc_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 3 sound 2 (+900ms) | `m_sword_1` | 1.00 | 07_human_atk_sword_1.wav | Leohpaz — Minifantasy |
| Hit (+-100ms) | `m_nightborne_hit` | 1.00 | mom_death_animate_dead_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Death (+350ms) | `m_nightborne_dead` | 1.00 | Explosion_6.wav | uncredited |

#### Pyromancer (Normal) — `Pyromancer`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Attack 1 | `m_pyromancer_atk` | 1.00 | Torch Attack Strike 1.wav | TomMusic (tommusic.itch.io) |
| Hit (+-450ms) | `m_pyromancer_hit` | 1.00 | Fireball 2.ogg | TomMusic (tommusic.itch.io) |
| Death | `m_pyromancer_dead` | 1.00 | creature_elem_fire_aware_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

#### Rat (Normal) — `Rat`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Attack 1 (+350ms) | `m_rat_atk` | 1.00 | creature_skeleton_aware_04.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 2 (+400ms) | `m_rat_atk` | 1.00 | creature_skeleton_aware_04.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 3 (+550ms) | `m_rat_atk` | 1.00 | creature_skeleton_aware_04.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Hit (+-300ms) | `m_rat_hit` | 1.00 | creature_shadow_hurt_04.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Death | `m_rat_dead` | 1.00 | creature_wyvern_death_02.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

#### Skeleton Mage (Normal) — `SkeletonMage2D`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Attack 1 | `m_skeletonmage2_atk` | 1.00 | mom_death_skeletons_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Hit (+-250ms) | `m_skeletonmage2_hit` | 1.00 | creature_gargoyle_hurt_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Death | `m_skeletonmage_atk` | 1.00 | creature_skeleton_death_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

#### Sorcerer (Normal) — `mage`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Attack 1 (+-150ms) | `m_sorcerer_atk1` | 1.00 | magic_fireball_cast_03.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 2 (+-100ms) | `m_sorcerer_atk2` | 1.00 | magic_fireball_cast_05.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Hit (+-200ms) | `m_sorcerer_hit` | 1.00 | creature_efreet_hurt_04.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Death | `m_disappear` | 1.00 | mom_death_animate_dead_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Intro (startAnim) (+-50ms) | `m_sorcerer_appear` | 1.00 | magic_summon_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

#### Archangel Queen (Elite) — `Archangel_Female`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Idle loop | `m_archangelq_idle` | 0.22 | creature_dragon_wing_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 1 (+-50ms) | `m_archangelq_atk1` | 1.00 | 15_human_dash_1.wav | Leohpaz — Minifantasy |
| Attack 2 (+-100ms) | `m_archangelq_atk2` | 1.00 | metal_punch_06.wav | Daniel SoundsGood — Deadly Kombat |
| Attack 3 | `m_archangelq_atk3` | 1.00 | metal_punch_finisher_07.wav | Daniel SoundsGood — Deadly Kombat |
| Hit (+-150ms) | `m_archangelq_hit` | 1.00 | Sword Impact Hit 1.wav | TomMusic (tommusic.itch.io) |
| Death | `m_archangelq_dead` | 1.00 | foley_body_fall_02.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

#### Cerberus (Elite) — `Cerberus`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Attack 1 sound 1 (+-200ms) | `m_cerberus_atk` | 1.00 | creature_chimera_attack_02.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 1 sound 2 (+950ms) | `m_sword_1` | 1.00 | 07_human_atk_sword_1.wav | Leohpaz — Minifantasy |
| Hit | `m_hugeknight_hit` | 1.00 | creature_elem_earth_hurt_05.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Death | `m_cerberus_dead` | 1.00 | creature_hellhound_death_04.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

#### Electric Knight (Elite) — `Electric_Knight_Male`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Attack 1 (+100ms) | `m_electricknight_atk1` | 1.00 | 07_human_atk_sword_2.wav | Leohpaz — Minifantasy |
| Attack 2 (+150ms) | `m_electricknight_atk2` | 1.00 | magic_lightning_strike_02.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 3 (+-150ms) | `m_electricknight_atk3` | 1.00 | magic_lightning_strike_03.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Hit (+-50ms) | `m_electricknight_hit` | 1.00 | Sword Impact Hit 1.ogg | TomMusic (tommusic.itch.io) |
| Death | `m_electricknight_dead` | 1.00 | mom_death_drain_power_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

#### Frost Guardian (Elite) — `FrostGuardian`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Attack 1 | `m_frostguardian_atk` | 1.00 | Ice Barrage 2.ogg | TomMusic (tommusic.itch.io) |
| Hit | `m_frostguardian_hit` | 1.00 | creature_demon_hurt_03.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Death (+200ms) | `m_frostguardian_dead` | 1.00 | mom_death_black_wind_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

#### Headless Knight (Boss) — `HeadlessHorseman`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Attack 1 (+150ms) | `m_headlesshorseman_atk` | 1.00 | blade_hit_07.wav | Daniel SoundsGood — Deadly Kombat |
| Hit (+-100ms) | `m_sorcerer_hit` | 1.00 | creature_efreet_hurt_04.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Death | `m_headlesshorseman_dead` | 1.00 | mom_death_cruel_unminding_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

### World 5 — King of Hell

#### King of Hell (Final Boss) — `AbyssalKing`

| Role | Key | Level | Source file | Author |
|---|---|---|---|---|
| Idle loop | `m_koh_idle` | 0.10 | creature_golem_idle_loop_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 1 (+550ms) | `m_koh_atk1` | 1.00 | creature_golem_attack_05.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 2 (+450ms) | `m_koh_atk2` | 1.00 | creature_golem_attack_02.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 3 (+450ms) | `m_koh_atk3` | 1.00 | mom_sorcery_storm_giant_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Attack 4 (+450ms) | `m_koh_atk4` | 1.00 | moo_beam_stellar_converter_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Hit (+-350ms) | `m_koh_hit` | 1.00 | creature_golem_hurt_02.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Death (+-100ms) | `m_koh_zap` | 1.00 | scifi_forcefield_zap_02.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Death (+450ms) | `m_koh_dead` | 1.00 | creature_elem_earth_hurt_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Special (+-150ms) | `m_koh_special` | 1.00 | magic_portal_open_04.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

## Tile triggers

| Tile | Key | Level | Source file | Author |
|---|---|---|---|---|
| Water tile | `t_water` | 1.00 | 14_Step_water_02.wav | Leohpaz — RPG Essentials |
| Tempest tile | `t_tempest` | 1.00 | 25_Wind_01.wav | Leohpaz — RPG Essentials |
| Poison tile | `t_poison` | 1.00 | 46_Poison_01.wav | Leohpaz — RPG Essentials |
| Vines tile | `t_vines` | 1.00 | ambience_forest_branch_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Fire tile | `t_fire` | 1.00 | 04_Fire_explosion_04_medium.wav | Leohpaz — RPG Essentials |
| Sand tile | `t_sand` | 1.00 | pow_sand_scatter_04.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Snow tile | `t_snow` | 1.00 | foley_step_snow_06.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Spike tile | `t_spike` | 1.00 | mom_chaos_doom_bat_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Reflect tile | `t_reflect` | 1.00 | cue_arabic_sig_desert_drum_02.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

## UI & system

| Used for | Key | Level | Source file | Author |
|---|---|---|---|---|
| All UI buttons + merchant purchases | `ui_click` | 0.32 | gun_aim_click_02.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Merchant: not enough gold | `ui_cancel` | 1.00 | ui_cancel_04.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Curse statue: Success clicked | `curse_success` | 1.00 | ui_extra_life_04.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Curse statue: Failed clicked | `curse_fail` | 1.00 | ui_menu_close_02.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Chest opening | `chest_open` | 0.70 | Chest Open 2.wav | TomMusic (tommusic.itch.io) |
| Enemy defeated chime | `defeat` | 0.45 | win-8.wav | mOsh — 8-bit SFX Library |
| Hero takes a hit (all characters) | `hero_hit` | 1.00 | 21_orc_damage_3.wav | Leohpaz — Minifantasy |
| Hero death (all characters) | `hero_dead` | 1.00 | lose-9.wav | mOsh — 8-bit SFX Library |

## Ambience & loops

| Used for | Key | Level | Source file | Author |
|---|---|---|---|---|
| World 1 fight ambience (sea rain) | `amb_w1` | 0.05 | Sea Rain.mp3 | uncredited |
| World 2 fight ambience (forest) | `amb_w2` | 0.02 | 11_Crickets_3_loop.wav | Leohpaz — Minifantasy |
| World 3 fight ambience (cave) | `amb_w3` | 0.04 | 14_Wind_loop.wav | Leohpaz — Minifantasy |
| World 4 fight ambience (ice) | `amb_w4` | 0.04 | ambience_bed_blizzard_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| World 5 fight ambience (fire) | `amb_w5` | 0.20 | fire_inferno_loop_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Campfire crackle loop | `bonfire` | 0.07 | fire_bonfire_loop_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |

## Thunder (World 5)

| Used for | Key | Level | Source file | Author |
|---|---|---|---|---|
| Random rumble over W5 fire ambience | `thunder_1` | 0.90 | thunder_close_01.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Random rumble over W5 fire ambience | `thunder_2` | 0.90 | thunder_close_02.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
| Random rumble over W5 fire ambience | `thunder_3` | 0.90 | thunder_close_03.ogg | Nancy Sadkov — PUNCH90 (nancygold.itch.io) |
