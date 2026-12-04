# AGENT_TASKS.md: Wizard vs. Spiders (v1)

Companion to `GDD.md`. Build everything in a single `index.html` (HTML5 canvas, vanilla JS, no libraries, no external files).

## Rules for the agent
- Do the tasks **in order**. After each task, check every acceptance check before moving on.
- Keep every tuning value in one `const C = {...}` block at the top of the script. No magic numbers in the logic.
- All art is drawn with canvas shapes. No images, no audio, no copyrighted names or characters.
- Something must run after Task 1 and keep running after every later task.

## Task 1: Blank screen with a running game loop
**Goal:** a canvas and a stable loop, so something runs from the first step.
**Steps:**
1. Create `index.html` with a 960x540 canvas, scaled to fit the window with CSS (keep 16:9).
2. Add `requestAnimationFrame` with a delta-time clamp (max 0.05s).
3. Add a `state` variable (`title`, `play`, `end`) and the `C` constants block.
**Checks:**
- Opening the file shows a canvas with no console errors.
- A frame counter or moving test square proves the loop runs.
- Resizing the window keeps the canvas visible and in proportion.

## Task 2: Grass background
**Goal:** a flat, repeating cartoon grass floor with no objects.
**Steps:** pre-render a tiled two-green pattern to an offscreen canvas and draw it each frame.
**Checks:**
- The whole canvas is covered in a repeating green pattern.
- There are no props, flowers or other detail.
- Frame rate does not visibly drop.

## Task 3: Player movement and mirrored sprite
**Goal:** a wizard that moves with WASD and faces its last horizontal direction.
**Steps:**
1. Draw the wizard from canvas shapes (hat, robe, head, wand).
2. Read WASD (key-state map), normalize diagonals, move at `BASE_SPEED * PLAYER_MULT`.
3. Clamp the player inside the arena. Mirror the sprite by `face` (left or right).
**Checks:**
- W, A, S, D each move the wizard. Diagonals are not faster than straight lines.
- The wizard cannot leave the screen.
- Pressing A flips the sprite left, D flips it right, and W or S keeps the last facing.
- Releasing all keys stops movement. Switching windows does not leave a key stuck.

## Task 4: Title, start and restart flow
**Goal:** title screen, start button, game-over screen, restart, all without reloading.
**Steps:**
1. Title screen: game name, best time (or `--:--`), Start button, short blurb ("WASD to move, weapons fire automatically, survive 2 minutes").
2. Start button, Enter or Space begins play and resets all game state.
3. End screen shows a result, time, best time and a Restart button.
**Checks:**
- Opening the page shows the title with the best time as `--:--`.
- Click Start and press Enter both begin a run.
- (Test with a temporary key that forces the end screen) Restart returns to play with a fresh state and no page reload.

## Task 5: Spiders appear and chase
**Goal:** two spider types that chase the player.
**Steps:**
1. Small spider: 20 HP, speed 1.5x base. Big spider: 50 HP, speed 0.5x base. Draw both from shapes, mirrored by facing.
2. Move each in a straight line toward the player.
3. Temporarily spawn one of each every 2 seconds just off-screen to test.
**Checks:**
- Small spiders visibly outrun the wizard. Big spiders are visibly slower.
- Spiders face the direction they are moving.
- Spiders never spawn on top of the player.

## Task 6: Contact damage, invincibility, HP, death
**Goal:** touching a spider hurts the player and can end the run.
**Steps:**
1. Player HP 100. Contact damage: small 8, big 15.
2. After a hit the player is invincible for 0.5s and flickers.
3. Show an HP bar. At 0 HP go to the end screen with the survival time.
**Checks:**
- A touching spider reduces the HP bar once, not every frame.
- The wizard flickers for about half a second after a hit.
- HP reaching 0 shows the "You died" screen with the time survived.

## Task 7: Orbital weapon
**Goal:** one orb circling the player that damages spiders.
**Steps:**
1. Orb position = player position + (cos, sin) of a growing angle on a squashed ellipse (x radius 85, y radius 42).
2. 20 damage on overlap, with a per-enemy hit cooldown of 0.4s.
3. Remove spiders at 0 HP.
**Checks:**
- The orb circles the wizard continuously on an ellipse.
- One orbital hit kills a small spider. Three hits kill a big one.
- The orb does not damage the same spider every frame (about one hit per 0.4s).

## Task 8: Auto-aim zapper
**Goal:** an instant-hit wand that targets the nearest spider.
**Steps:**
1. Every 1.0s pick the nearest on-screen spider and deal 10 damage instantly.
2. Draw a jagged bolt from the wand tip to the target for about 0.1s.
3. No projectile, no chaining, no knockback.
**Checks:**
- A bolt flashes to the closest spider about once per second.
- A small spider dies after 2 zaps, a big spider after 5.
- With no spiders on screen, nothing breaks.

## Task 9: Spawn director (timeline and random patterns)
**Goal:** replace the test spawns with the timed, randomized spawn system.
**Steps:**
1. Timeline: 0:00 to 0:05 nothing. 0:05 to 1:00 big spiders only. At 1:00 a one-time event of 3 to 5 small spiders. 1:00 to 1:30 both types. 1:30 to 2:00 chaos (shorter interval, bigger groups).
2. Pattern pool picked at random each spawn: trickle, cluster, pincer, surround. The same pattern never twice in a row.
3. Guardrails: spawn just off-screen, at least `MIN_SPAWN_DIST` from the player, hard cap of 150 spiders.
**Checks:**
- Nothing spawns in the first 5 seconds.
- No small spiders appear before 1:00. A group of them arrives at 1:00.
- Two runs show different spawn directions and group shapes.
- The spawn rate is clearly higher at 1:45 than at 0:30.

## Task 10: Timer, win and best time
**Goal:** the 2-minute run with a win screen.
**Steps:**
1. Show the timer at the top center, counting up to 2:00.
2. Reaching 2:00 alive shows a "You survived!" screen. Dying shows "You died" with the time.
3. Track the best time in a plain variable (session only, no saving).
**Checks:**
- The timer counts up and stops on the end screen.
- Surviving to 2:00 shows the win screen. Dying earlier shows the lose screen.
- The best time on the title and end screens updates after each run and resets on page refresh.

## Task 11: 2.5D depth (Y-sort and shadows)
**Goal:** the slanted look at low cost.
**Steps:**
1. Draw the wizard, spiders and orb sorted by their y position (lower on screen draws in front).
2. Draw an oval shadow under every character and the orb.
**Checks:**
- A spider below the wizard draws in front of it. A spider above draws behind it.
- Every character and the orb has a soft oval shadow.
- The orb passes behind the wizard on the upper half of its orbit and in front on the lower half.

## Task 12: Constants pass and full-run check
**Goal:** make tuning easy and confirm the whole loop works.
**Steps:**
1. Confirm all of these live in `C`: base speed, speed multipliers, HP values, contact damage, invincibility time, orbital radius, speed and damage, orbital hit cooldown, zapper cooldown and damage, spawn intervals per phase, group size ranges, spawn cap, minimum spawn distance.
2. Run start, die, restart and start, win, restart back to back.
**Checks:**
- Changing one constant (for example the zapper cooldown) changes the game with no other edits.
- Three full runs in a row work with no reload, no leftover spiders and no stuck timer.
- There are no console errors across a full 2-minute run.
