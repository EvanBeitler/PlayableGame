# Build Prompt (v1): RECONSTRUCTED

> **Read before submitting.** This is a clean one-shot prompt written *after* the fact. It captures the v1 design we settled on in chat. It is **not** the message that was actually sent. The real trigger was a chat message, "can you just jump straight to the one shot", sent after the GDD had been written. The first build file was also overwritten by later edits.
>
> Suggested honest wording for the submission: *"This is a reconstructed prompt that matches the spec v1 was built from. The original was a conversational request in a chat after GDD.md was written, and the original v1 file was overwritten during iteration, so I could not keep a copy."* The rubric gives credit for honest notes like this, so label it as reconstructed.

---

## Route A: coding agent (folder contains GDD.md and AGENT_TASKS.md)

```
You are building a small original browser game. Read GDD.md and AGENT_TASKS.md in this folder first.

Build the whole game as ONE file, index.html: HTML5 canvas, vanilla JavaScript, no libraries, no build step, no external images or audio. All art is drawn with canvas shapes.

Do the tasks in AGENT_TASKS.md in order, 1 through 12. After each task, check every acceptance check before moving to the next one. If a check fails, fix it before continuing. Task 1 must produce something that runs.

Rules:
- Put every tuning number in a single const C = {...} block at the top of the script.
- Describe mechanics only. Do not use any copyrighted names, characters, logos or music. No real-money mechanics.
- The game must go title -> play -> game over -> restart without reloading the page.
- Do not add features that are not in the GDD (no upgrades, no level-ups, no knockback, no projectiles, no saving).

When finished, reply with: (1) the list of tasks and whether each check passed, (2) anything you could not do, (3) how to run the game.
```

## Route B: chat variant (no coding agent; paste GDD.md and AGENT_TASKS.md above this)

```
Using the GDD and task list above, write the complete game as one self-contained index.html (HTML5 canvas, vanilla JS, no libraries, no external assets, all art drawn with canvas shapes).

Implement tasks 1 through 12 in order and make sure each acceptance check would pass. Keep all tuning numbers in one const C = {...} block at the top of the script. Use no copyrighted names, characters, logos or music, and no real-money mechanics. Do not add anything the GDD does not list.

The game must go title -> play -> game over -> restart without a page reload. Return only the complete index.html in one code block, then a short list of the tasks you completed and anything you skipped.
```

## What v1 should contain (for the "what v1 got right and wrong" note)
Spec at v1: wizard, WASD, one orbital (20 damage), auto-aim zapper (10 damage, 1s), small spider (20 HP, 1.5x speed), big spider (50 HP, 0.5x speed), 2-minute run, spawn timeline with random patterns, session-only best time.

Fill in honestly after your own testing. Known issues from the first playtests that you can cite as what v1 got wrong:
- Small spiders were faster than the player and stuck to them, draining HP continuously.
- Standing in the center was safe early on.
- Testers could not get past about 1:40.
