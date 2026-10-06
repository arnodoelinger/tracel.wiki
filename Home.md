# Tracel

Welcome to the Tracel wiki!

Tracel is a fast, modern logging and rollback system for Minecraft servers — built to handle everything from small servers to massive worlds. 

Track changes, investigate what happened, and roll back exactly what you need, with high performance, safe concurrency, and reliable storage built in.

> [!NOTE]
> This wiki was written for the 1.0.x alpha versions. If something here disagrees with what you see in game, the game is right and the wiki is late — please [open an issue](https://github.com/arnodoelinger/tracel/issues).

> [!WARNING]
> Tracel is in an early alpha: it's safe to use, but unexpected things can happen. Keep backups of your worlds.

<img alt="Tracel 1.0.0" src="https://github.com/user-attachments/assets/8ecfa1be-1c8e-48c3-9ad0-15bdc6fe99fb" />

# What it does

| You ask                            | Tracel answers                                               |
|------------------------------------|--------------------------------------------------------------|
| "Who broke this?"                  | [Inspector and lookup]() — click a block or run a search     |
| "Put it back"                      | [Rollback]() — scoped by player, time, radius, block, action |
| "Wrong player. Put that back"      | [Rollback undo]() — undo your rollback                       |
| "What has this person been up to?" | [Player]() — blocks, items, chat, joins, deaths, hotspots    |
| "We used CoreProtect before"       | [Migration]() — check about how to migrate your database     |

# What it records

- Blocks — placing, breaking, explosions, fluids, fire, growth, redstone-driven moves, and the many small things Minecraft does on its own
- Items and containers — who took, put, dropped, crafted or lost what, and what a chest held at any moment
- Entities — spawns, kills, item frames, armor stands, leashes, vehicles, and damage dealt
- Events — chat, commands, joins and leaves, deaths, projectiles
- WorldEdit / FastAsyncWorldEdit edits, if either is installed

Each kind can be switched off in the [config]().
