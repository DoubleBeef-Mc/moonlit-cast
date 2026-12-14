# 🎣 Moonlit Cast

A cozy single-file fishing game. No dependencies, no build step — just open `index.html` in any browser and fish. Works fully offline.

Genre: cozy fishing · Tech: vanilla HTML/CSS/JS · Size: ~42 KB · Zero external requests

## How to play

1. **Cast** — Hold (mouse / touch / `SPACE`) to charge the power meter, release to cast. Farther casts reach rarer fish.
2. **Hook** — Watch the bobber. When **!** pops, tap fast before it slips away.
3. **Reel** — Hold to reel in, release to ease off. Keep the tension needle in the **green zone**: too much tension snaps the line, too little lets the fish shake the hook.
4. **Collect & upgrade** — Fish sell automatically for coins. Buy better rods and bait, unlock new fishing spots, complete the 14-species Dex, and finish quests.

## Features

- 🌅 **Living lake scene** — Canvas-drawn sky, mountains, pine shore, dock, lantern and fisher, with a full **day/night cycle** (4 minutes), sun & moon arcs, stars, fireflies, drifting clouds, fish shadows, ripples and splashes.
- 🌧️ **Weather** — Rain showers roll in; rare fish bite more often while it rains.
- 🐟 **14 species** across 5 rarity tiers (common → legendary), each with weight ranges, trophy sizes and a personal-best record. Two legendary fish **only bite at night**.
- 🎣 **Tension reeling minigame** — Fish fight back with unpredictable pulls; stronger fish pull harder.
- 🛒 **Progression** — 4 rods, 4 baits, 3 unlockable locations (Willow Pond → Pine Lake → Ember Falls), levels & XP, 7 quests with coin rewards.
- 📖 **Fish Dex** — Track every species you've discovered, counts and best weights.
- 🔊 **Synthesized sound** — All effects (cast, splash, bite alarm, reel clicks, catch jingle) are generated with WebAudio. No audio files. Mutable.
- 💾 **Auto-save** — Coins, gear, Dex, quests and settings persist in `localStorage`.
- 📱 **Touch friendly** — Responsive layout, pointer events, works on mobile.

## Controls

| Action | Mouse / Touch | Keyboard |
|---|---|---|
| Charge & cast | Hold & release | Hold & release `SPACE` |
| Hook the bite | Tap | `SPACE` |
| Reel / ease off | Hold / release | Hold / release `SPACE` |
| Pause | ⏸ button | `P` / `Esc` |

## Tips

- Cast far + good bait = much better rare-fish odds.
- The Golden Carp and the Moon Leviathan only bite after dark — wait for nightfall and watch for fireflies.
- Rain is your friend: rare and epic fish get bolder.
- Ease off the moment the needle enters the red; a short release beats a snapped line.

## Tech notes

Pure HTML/CSS/JavaScript in one file (~42 KB). Rendering is 2D Canvas with device-pixel-ratio scaling; audio is oscillator/noise synthesis via WebAudio; state is a small explicit state machine (`idle → charging → casting → waiting → bite → reeling`). No external requests of any kind.
