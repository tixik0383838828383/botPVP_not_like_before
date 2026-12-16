# Credits

**PVP Bot** was created by **Stepan1411** — https://github.com/Stepan1411/pvp-bot-fabric
(Modrinth: https://modrinth.com/mod/pvp-bot-fabric)

This repository is an **unofficial backport of PVP Bot v0.0.15 to Minecraft 1.21.1**.
All of the combat AI, factions, kits, paths and commands are the original author's work.

Backport changes:
- Minecraft 1.21.11 -> 1.21.1 (Yarn 1.21.1+build.3, Fabric API 0.116.19+1.21.1)
- Fake-player backend changed from HeroBot (1.21.11 only) to Carpet (`/player ...`)
- Carpet (fabric-carpet 1.4.147, MIT License, by gnembon: https://github.com/gnembon/fabric-carpet) is **bundled**
  inside the mod jar (META-INF/jars) and provides the fake players. License text: `LICENSES/fabric-carpet-MIT.txt`.
- Added: in-game menu (default key **K**), bot-leave-on-death works again (bots respawn when it is off),
  GUI/network actions now require OP and validate names.
