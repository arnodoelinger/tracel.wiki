# Tracel

Welcome to the Tracel wiki!

Tracel is a fast, modern logging and rollback system for Minecraft servers — built to handle everything from small servers to massive worlds. 

Track changes, investigate what happened, and roll back exactly what you need, with high performance, safe concurrency, and reliable storage built in.

> [!NOTE]
> This wiki was written for the 1.0.x preview versions. If something here disagrees with what you see in game, the game is right and the wiki is late — please [open an issue](https://github.com/arnodoelinger/tracel/issues).

> [!WARNING]
> Tracel is in a preview phase: it's safe to use, but unexpected things can happen. Keep backups of your worlds.

<img alt="Tracel 1.0.0" src="https://github.com/user-attachments/assets/8ecfa1be-1c8e-48c3-9ad0-15bdc6fe99fb" />

# What it does

| You ask                            | Tracel answers                                               |
|------------------------------------|--------------------------------------------------------------|
| "Who broke this?"                  | [Inspector and lookup](https://github.com/arnodoelinger/tracel/wiki/%C2%A72.-Features#22-looking-things-up) — click a block with the inspector to see its full history, or run a search to find who changed an area, when, and how     |
| "How did this look yesterday?"     | [Scrub](https://github.com/arnodoelinger/tracel/wiki/%C2%A72.-Features#225-scrub) — scroll the mouse wheel and the blocks around you go back and forth through their history                                                    |
| "Put it back"                      | [Rollback](https://github.com/arnodoelinger/tracel/wiki/%C2%A72.-Features#23-rollback) — restore what was changed, narrowed by player, time, radius, block type, or action, so you only undo what you need to |
| "Wrong player. Put that back"      | [Rollback undo](https://github.com/arnodoelinger/tracel/wiki/%C2%A72.-Features#23-rollback) — cancel your last rollback and return the world to how it was before                       |
| "What has this person been up to?" | [Player](https://github.com/arnodoelinger/tracel/wiki/%C2%A72.-Features#224-player) — one report with their block changes, items, chat, joins, deaths, and hotspots, including offline players    |
| "We used CoreProtect before"       | [Migration](https://github.com/arnodoelinger/tracel/wiki/%C2%A72.-Features#253-migration) — import your CoreProtect history so it stays searchable next to what Tracel recorded     |

# What it records

- Blocks — placing, breaking, explosions, fluids, fire, growth, redstone-driven moves, and the many small things Minecraft does on its own
- Items and containers — who took, put, dropped, crafted or lost what, and what a chest held at any moment
- Entities — spawns, kills, item frames, armor stands, leashes, vehicles, and damage dealt
- Events — chat, commands, joins and leaves, deaths, projectiles, teleports, trades, and more
- WorldEdit / FastAsyncWorldEdit edits, if either is installed
- Block changes the server never reported — other plugins, datapacks, command blocks are noticed
- Blocks changed before Tracel was installed, found when someone looks at the area

Each kind can be switched off in the [config](https://github.com/arnodoelinger/tracel/wiki/%C2%A73.-Configuration#31-plugin-configuration).
