# 月下垂钓 · Moonlit Cast

> 孤舟蓑笠翁，独钓寒江雪 — a Chinese ink-wash （水墨） fishing game on rice paper （宣纸）.

**Gu-feng art direction:** layered ink mountains with 皴法 texture strokes and drifting 留白 mist,
青绿山水 (blue-green landscape) palette, vermilion sun / jade-rabbit moon, pavilion with flying eaves （飞檐）,
arch bridge, weeping willow, bamboo groves, lotus pond （荷花/莲蓬）, a drifting 乌篷船， distant pagoda,
red-white koi under the surface, falling petals, rice-paper grain and a mounting frame （装裱）.
The fisherman wears 蓑衣斗笠 (straw raincoat & bamboo hat) with a wine gourd （酒葫芦） by his creel.
UI is a handscroll （卷轴） with wooden rollers, a vermilion seal （印章）, vertical calligraphy title,
and rarity tiers 凡品/良品/珍品/极品/传说. Locations: 柳塘 Willow Pond · 松江 Pine Lake · 枫桥夜泊 Ember Falls.
Sound: synthesized guqin （古琴） pentatonic plucks over water ambience.

## How to play

1. **Cast** — Hold (mouse / touch / `SPACE`) to charge the power meter, release to cast. Farther casts reach rarer fish.
2. **Hook** — Watch the bobber. When **!** pops, tap fast. A lightning tap scores a **⚡ Perfect Hook** and builds a **🔥 combo** worth up to +80% value.
3. **Reel** — Hold to reel in, release to ease off. Keep the tension needle in the **green zone**: too much tension snaps the line, too little lets the fish shake the hook.
4. **Collect & upgrade** — Fish sell automatically for coins. Buy better rods and bait, unlock new fishing spots, complete the 14-species Dex, and finish daily quests + achievements.

## Features

- 🌅 **Living painted lake** — Keyframed palette interpolates **dawn → midday → golden hour → dusk → deep night** (4-min cycle): glowing sun, cratered moon, twinkling stars, **meteors**, dusk-tinted clouds, 3 parallax ridges with snow caps + mist, 2 depths of pine forest, wobbly mountain reflections, sun/moon **glitter path**, underwater light rays, bubbles, fish schools wagging tails.
- 🌦️ **Weather** — Clear / cloudy / **rain** (rare fish stir) / **fog** (epic fish closer) / occasional **rainbow**.
- 🧣 **Fisher with character** — Straw hat, beard, flowing cloak, fluttering scarf, cast lean, cranking reel, bending rod; dock with plank grain, rope, barrel, creel, flickering lantern.
- 🐟 **14 species** across 5 rarity tiers (common → legendary), each with weight ranges, trophy sizes and a personal-best record. Plus **👑 King fish** (value ×2.2) and **✨ Shiny variants** (×3). Two legendaries **only bite at night**.
- 🍀 **Lucky Hours** — Dawn, dusk & deep night boost rare odds; clock pill shows the phase.
- 🎣 **Tension reeling minigame** — Fish **dash, dive, and thrash side to side**; stronger fish pull harder.
- 🛒 **Progression** — 4 rods, 4 baits (**consumable charges**, refillable), 3 locations (Willow Pond → Pine Lake → Ember Falls), levels & XP, **3 daily quests** + 11 achievements.
- 📖 **Fish Dex** — Track every species you've discovered, counts and best weights.
- 🔊 **Synthesized sound** — Ambient water, birdsong by day, crickets by night, plus effects and rarity-scaled catch jingles — all WebAudio. No audio files. Mutable.
- 💾 **Auto-save** — Coins, gear, Dex, quests, daily progress and settings persist in `localStorage`.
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

Pure HTML/CSS/JavaScript in one file (~70 KB). Rendering is 2D Canvas with device-pixel-ratio scaling; audio is oscillator/noise synthesis via WebAudio; state is a small explicit state machine (`idle → charging → casting → waiting → bite → reeling → landed`). No external requests of any kind.
