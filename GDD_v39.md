# GDD: Wizard vs. Spiders (v39, final)

*Supersedes the v1 GDD (`GDD.md`). Written from the final source file, so numbers match the code.*

**Platform:** single `index.html`, HTML5 canvas (two stacked canvases, the second only for menu spiders), vanilla JS, no libraries, no image or audio files. Keyboard only.
**Audience:** casual players, one run is about 2 to 3 minutes. **Credit:** "Made with Claude AI : Art and Code" shown on the end screen.

## Core Loop
Move around a walled single-screen arena while two auto-weapons fire. Dodge spider swarms and scripted waves, kill spiders to unlock stronger weapons, survive the retreat at 1:55, then defeat the boss spider.

## Controls
- **WASD or arrow keys:** move (diagonals normalized). **Enter / Space:** start or restart. **Esc:** quit a run to the menu.
- Weapons are automatic.
- **Dev tools (hidden):** K+L on the title or end screen toggles "No death mode". O+L skips to 1:56 with 150 kills. Both show a toast. Remove or document these before sharing widely.

## Win / Lose
- **Lose:** HP reaches 0 (unless No death mode is on).
- **Win:** the boss reaches 0 HP. The end screen says "Boss defeated!" with your time.
- **Best time:** fastest boss kill this session (plain variable, resets on refresh, never saved).

## Screens
1. **Title:** name, controls blurb, best time (or "--:--"), Start. Idle spiders stand around the menu card.
2. **Gameplay:** HP bar, kill counter with the next unlock, timer (reads "Survive!" after 2:00), warning text, boss HP bar once the boss is in.
3. **End:** "Boss defeated!" or "You died", time, best time, Restart, credit line.

## Entities

| Entity | HP | Speed (x BASE 184 px/s) | Contact damage |
|---|---|---|---|
| Wizard | 100 | 1.0 | n/a (0.5s invincibility after a hit) |
| Small spider (black, orange-red stripes) | 20 | 1.1 | 8 |
| Big spider (dark gray) | 50 | 0.4 | 15 |
| Boss spider (black, glowing red eyes) | 3000 | 0.15 | 25 |

When a normal spider hits the wizard, it also takes 10 damage and is stunned for 1s (frozen, light blue, cannot hurt you). The boss takes the 10 but is never stunned. No knockback. Hard cap of 150 spiders.

## Weapons
- **Orbital:** orb on a squashed ellipse, 30 damage, hit radius 18, 0.4s per-enemy cooldown. At 100 kills a second orb is added opposite the first (own cooldowns).
- **Zapper:** every 0.5s hits the nearest on-screen spider instantly with a jagged bolt. At 150 kills a second wand (purple bolt) fires on its own timer and starts on a different spider than wand 1 where possible. Chains may overlap. Neither wand fires while the boss is sliding in.

### Kill unlocks
| Kills | Unlock |
|---|---|
| 10 | Chain to 2 spiders |
| 30 | 2x zap damage (one-shots smalls) |
| 50 | Chain to 3 spiders |
| 100 | Second orb |
| 150 | Second wand |
| 300 | 3x zap damage |

## Spawn Timeline
- **0:00 to 0:05:** grace, nothing spawns.
- **Normal spawns:** random pattern each time (trickle, cluster, pincer, surround), never the same twice in a row, off-screen and at least 260px from the player. Bigs only until 1:00. Both types 1:00 to 1:30. Interval eases from 4s down to 0.8s by 2:00, with group sizes growing in the chaos phase.
- **Waves at 0:30, 1:00 and 1:30:** 3s of silence with "Wave incoming..." text, then the wave (split into random groups of 4 to 6), then 5s with no normal spawns.

| Wave | Bigs | Smalls |
|---|---|---|
| 0:30 | 12 to 19 | 0 |
| 1:00 | 14 to 22 | 4 to 7 |
| 1:30 | 13 to 18 | 15 to 22 |

- **After the 1:30 wave:** bigs spawn at 2x and 10% of smalls are dropped.
- **1:55 retreat:** every spider runs off the nearest edge of the screen at double speed.
- **1:57:** "Boss incoming... Get to the center!" warning.
- **2:00 final entrance:** the boss and a full ring of spiders slide in from off-screen over 1s (a random side for the boss, small clusters in two corners, bigs along edges, and flank rows of 10 bigs on the adjacent sides). Landings produce dust puffs, and the boss lands with a shockwave ring and screen shake.

## Boss Fight
- Summons every 4.5s (first summon at 4.5s): 4 to 6 bigs plus 2 to 3 smalls in a ring around it. A summon bar above the boss fills fast just before each summon.
- **At 70% HP** (shown at the 66% mark on the bar): one big wave at 1:30 scale. Boss legs glow orange.
- **At 40% HP** (shown at the 33% mark): everything glows red, an hourglass appears on its back, summons every 3.5s, and repeating waves every 2s with bigs at 1.8x and smalls at 1.35x.
- Boss HP bar is remapped so the two phase marks line up with the bar ticks.

## Art & Sound
- **Ground:** seeded, detailed grass (mottled patches, dirt spots, tufts, pebbles, tiny flowers) inside a cobblestone wall border. The player cannot enter the border.
- **2.5D look:** Y-sorted drawing, oval shadows, squashed orbit, sprites drawn with canvas shapes and mirrored by facing.
- **Sound:** none.

## Tuning Values
All live in the `C` constants block and the `WAVES` list at the top of the script. First ones to touch when balancing:
1. Wave sizes and the post-wave quiet period.
2. Boss HP and summon timing.
3. Kill unlock thresholds.

## Scope
**Built beyond the original MVP:** kill-based power-ups, scripted waves, the boss fight and retreat, detailed art, arrow keys, quit-to-menu, dev tools.
**Not built:** knockback, spawn-edge warning flashes, saved best time, sound effects, touch controls, health pickups, more enemy types.

## Known Risks / Open Questions
- Difficulty at the 1:30 wave and the boss phase 2 (earlier testers got stuck around 1:37).
- 150 and 300 kills may rarely be reached.
- The dev shortcuts are discoverable by accident.
