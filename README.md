# Dungeon Darts — Audio

All sound effects and music for **Dungeon Darts**, hosted here and served to the game via GitHub Pages.

- **Live CDN base:** `https://zaczacza.github.io/dungeondarts-audio`
- **Game:** https://zacozaco.neocities.org/DungeonDarts/
- **Contents:** 246 SFX in `sfx/` + 13 music tracks in `music/` (normalized MP3, two-pass EBU R128 loudnorm: SFX -16 LUFS / 112k, music -18 LUFS / 128k)

## Documentation in this repo

| File | What it is |
|---|---|
| [CATALOG.md](CATALOG.md) | Every sound: key, where it is used in the game (monster / character / scene / tile / UI), role (attack 1-3, hit, death, idle, ...), source file, author, and current volume level. Generated from the game code, so it always matches what is deployed. |
| [levels.json](levels.json) | Machine-readable copy of the deployed volume levels: masters, Enemy/Hero group gains, per-track music levels, per-sound SFX levels. |
| [credits.md](credits.md) | Sound & music attribution, as shown on the game's Credits screen. |
| [manifest.tsv](manifest.tsv) | Conversion manifest: every game sound key, its group (music/sfx), and the original source file it was converted from. |

## How the game uses these files

- One-shot SFX are fetched as `sfx/<key>.mp3` and played through Web Audio.
- Music streams as `music/<key>.mp3` (one track per scene).
- Loops (world ambience, bonfire, monster idle wings) stream as looping `sfx/<key>.mp3`.
- The game's service worker caches these URLs so sounds also work offline after the in-game "Download for Offline".

## Updating sounds

1. Add or replace MP3s in `sfx/` or `music/` (same normalization as above; conversion scripts live in the game repo at `deploy/audio/`).
2. Update `manifest.tsv` if sources changed, and regenerate `CATALOG.md` / `levels.json` after any game-side audio change.
3. Commit and push to `main`. GitHub Pages serves the new files within a couple of minutes.
4. If the game's `assets.json` changed (new sound URLs), rebuild and re-upload the game so offline downloads pick them up.

## Credits summary

PUNCH90 by Nancy Sadkov · Free Fantasy SFX Pack by TomMusic · Minifantasy (Dungeon + Forgotten Plains) and RPG Essentials by Leohpaz · Deadly Kombat by Daniel SoundsGood · 8-bit SFX Library by mOsh · all music by Bit By Bit. Full details and per-sound attribution in [credits.md](credits.md) and [CATALOG.md](CATALOG.md).
