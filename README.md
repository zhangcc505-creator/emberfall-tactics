[![make.fun · best-turn-based-tactics-game-20261213-1600](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/zhangcc505-creator/emberfall-tactics/rank.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/zhangcc505-creator/emberfall-tactics/reward.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)

Entered in [Make the best turn-based tactics game](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600) on make.fun. Run it: open `game/index.html` in a desktop browser, or `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts` to hand it in.

# 🔥 Emberfall Tactics ❄

A turn-based tactics game: the **Ember Guard** (orange) against the **Frost Horde** (ice blue).
Command 5 heroes across 3 missions, use terrain, predict counterattacks, and melt the **FROST TITAN**.

## How to play

Open `game/index.html` in a desktop browser. No install, no network.

- **Move** — click a hero (orange ring), then a blue tile. Movement respects terrain cost.
- **Attack** — after moving, red foes are in range. Hover a foe to see the damage
  forecast (damage, crit chance, counterattack), click to strike.
- **Cleric** — click a wounded ally in range to heal 14 HP instead of attacking.
- **End turn** — the END TURN button, or press `E`. `Tab` cycles heroes, `Esc` cancels, `M` mutes.

## Tactics

| Terrain | Effect |
|---|---|
| 🌲 Pinewood | +2 DEF |
| ⛰ Highland | +2 ATK, archers +1 range |
| 🏰 Fort | +3 DEF, heals 4 HP each turn |
| 🔥 Ember Shrine | +3 ATK |
| 🌊 River | impassable |

- Survivors **counterattack** if you end in their range — check the forecast first.
- **Crits** deal 1.5× damage. Pyromancer fire ignores half DEF and may **Burn**;
  Frost Shamans may **Freeze** you (skip a turn); Dire Wolves may **Poison**.
- Heroes gain XP and level up; between missions choose a squad **perk**
  (Ember Blades, Swift Boots, Dragonscale, …).
- Earn up to **3 stars** per mission: win, keep 4+ heroes standing, beat the par turn count.

## The squad

- **Knight** — sturdy frontline, high DEF
- **Archer** — range 2–3, high crit
- **Pyromancer** — fire magic, burn
- **Cleric** — healer
- **Cavalier** — MOV 6 lance charge

Enemies: Frost Goblins, Ice Orcs, Frost Shamans, Dire Wolves — and the **FROST TITAN** boss.

## Tech

Single self-contained HTML file. Canvas rendering with procedural sprites,
particles and floating damage numbers; WebAudio synth sound effects.
Zero external resources — works fully offline.
