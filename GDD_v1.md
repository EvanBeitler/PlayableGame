# GDD: Wizard vs. Spiders (working title)

**Platform:** single `index.html`, HTML5 canvas, vanilla JS, no libraries, no assets. Keyboard only.
**Audience:** casual players, 3-minute sessions. **Goal of v1:** playable start to end, restartable. Balance comes later.

## Core Loop
Move around a single-screen arena while two weapons fire automatically. Dodge spider swarms, kill what you can, and survive 2:00.

## Controls
- **WASD:** move (8-direction, diagonals normalized)
- Weapons are automatic. No aiming, no buttons.
- **Enter / Space:** start and restart (also clickable buttons)

## Win / Lose
- **Win:** timer reaches 2:00 while alive
- **Lose:** HP reaches 0. Show survival time.
- Session-only best time (plain variable, resets on refresh, no saving)

## Screens
1. **Title:** game name, best time (or "--:--"), Start button, blurb: "WASD to move. Weapons fire automatically. Survive 2 minutes."
2. **Gameplay:** Start drops straight into the arena. HUD: timer (top center), HP bar (top left).
3. **End:** "You survived!" or "You died", survival time, best time, Restart button.

## Entities

| Entity | HP | Speed (x BASE_SPEED) | Notes |
|---|---|---|---|
| Wizard (player) | 100 | 1.0 | Sprite mirrors left/right with last horizontal direction |
| Small spider | 20 | 1.5 | Faster than the player, fragile |
| Big spider | 50 | 0.5 | Slow, tanky |

Enemies chase the player in a straight line. Contact damage with ~0.5s player invincibility after a hit (flicker). No knockback.

## Weapons (no upgrades, no level-ups)
- **Orbital:** one orb circles the player on a squashed ellipse. 20 damage. Per-enemy hit cooldown ~0.4s so it doesn't tick every frame. Drawn behind the player on the upper half of the orbit, in front on the lower half.
- **Zapper:** every ~1s, targets the nearest enemy, deals 10 damage instantly (never misses), and draws a jagged bolt from the wand to the target for ~0.1s. No projectile, no chaining.

Kill math: small = 1 orbital hit or 2 zaps. Big = 3 orbital hits or 5 zaps.

## Spawn Timeline

| Time | Spawns |
|---|---|
| 0:00-0:05 | Nothing (grace period) |
| 0:05-0:30 | Big spiders only, gentle trickle |
| 0:30-1:00 | Big spiders only, rate begins to climb |
| 1:00 | Event: one random group pattern of 3-5 small spiders |
| 1:00-1:30 | Both types, steady rate |
| 1:30-2:00 | Chaos: interval shrinks and group sizes grow at a noticeable pace |
| 2:00 | Win |

### Random pattern pool
Each time the spawn timer fires, pick a pattern at random (weights vary by phase, same pattern never twice in a row):
- **Trickle:** 1-2 spiders at random edge points
- **Cluster:** 3-5 spiders bunched at one random edge point
- **Pincer:** two smaller groups from opposite sides
- **Surround:** spiders spread evenly around the screen edge

Guardrails: spawn just off-screen, never closer than `MIN_SPAWN_DIST` to the player, hard cap of `MAX_ENEMIES` on screen.

## Three Numbers to Tune First
Everything below lives as a constant at the top of the code.
1. **Spawn interval** per phase (and how fast it shrinks in the chaos phase)
2. **Zapper cooldown** (default 1.0s; try 0.7s if the late game is hopeless)
3. **Player HP / contact damage**

Other constants: `BASE_SPEED = 160`, speed multipliers (1 / 1.5 / 0.5), orbital radius, rotation speed, hit cooldown, weapon damages, group size ranges, pattern weights, `MAX_ENEMIES = 150`, `MIN_SPAWN_DIST`, invincibility time.

## Art & Sound
- **Background:** flat, tiled cartoon grass drawn in code (two greens, subtle repeating pattern). No props or detail.
- **2.5D look:** Y-sorted drawing (lower on screen draws in front), oval drop shadows under everything, squashed orbital ellipse.
- **Sprites:** drawn with canvas shapes, no image files. Wizard (hat, robe, wand), small spider (small, light), big spider (large, dark). Mirrored horizontally by facing.
- **Sound:** none in v1.

## MVP vs. Stretch

**MVP (v1):** everything above.

**Stretch (not in v1):**
- Knockback
- Upgrades / level-ups
- Spawn warning flash at the screen edge
- Saving best time to the browser
- Synthesized sound effects (WebAudio)
- Touch controls
- More enemy types or weapons
