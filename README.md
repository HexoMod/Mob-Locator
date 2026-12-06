![Mob Locator](https://raw.githubusercontent.com/HexoMod/Mob-Locator/master/img/mod.png)

**Mob Locator** highlights the mobs around you, even through walls: hostile mobs in red, the others in yellow, with a shade that depends on their distance. Good for spotting the creeper waiting behind a wall, or for finding the horse you lost in the forest.

![Mob Locator](https://raw.githubusercontent.com/HexoMod/Mob-Locator/master/img/screenshot01.png)

## Features

- Every living mob, vanilla or modded
- Hostile mobs in red, passive and neutral mobs in yellow by default
- Each mob type gets its own entry the first time you meet it, so you can give it its own colors or hide it
- Mobs stay visible through blocks
- 3 distance tiers (short, close, far), each with its own colors
- Edge, outline and fill colors (with transparency) and line width are configurable
- A small notification tells you when a new version is available

![Mob Locator](https://raw.githubusercontent.com/HexoMod/Mob-Locator/master/img/screenshot02.png)

![Mob Locator](https://raw.githubusercontent.com/HexoMod/Mob-Locator/master/img/screenshot03.png)

## How to use

Nothing to set up: open a world and the mobs are highlighted.

| Key / command | Action |
|---|---|
| **L** | Open the options screen |
| *(no default key)* | Show / hide the overlay, bind it in *Options > Controls* |
| `/moblocator toggle` | Show / hide the overlay |
| `/moblocator enable <mob>` / `disable <mob>` | Show or hide one mob type (e.g. `bat`) |
| `/moblocator color <mob> <tier> <edge/outline/fill> <#RRGGBBAA>` | Change a color |
| `/moblocator color reset` | Restore the default colors |

## Installation

| | |
|---|---|
| **Minecraft** | 1.21.1 to 26.3 (except 1.21.9) |
| **Loaders** | Fabric, Quilt, NeoForge, Forge |
| **Dependencies** | [Fabric API](https://www.curseforge.com/minecraft/mc-mods/fabric-api) on Fabric / Quilt, none on NeoForge / Forge |
| **Side** | Client only |

Put the jar for your Minecraft version and loader in your `mods` folder.

## Single player only

Mob Locator is not meant for cheating: it only works in single player and stays disabled on servers.

## Other mods by HexoMod

- [Chest Locator](https://www.curseforge.com/minecraft/mc-mods/chest-locator): highlights chests, barrels and shulker boxes
- [Spawner Locator](https://www.curseforge.com/minecraft/mc-mods/spawner-locator): highlights spawners and trial spawners
- [WorldEditCUI Forge Edition 3](https://www.curseforge.com/minecraft/mc-mods/worldeditcui-forge-edition-3): shows your WorldEdit selections in-game
