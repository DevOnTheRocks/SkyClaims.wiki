# SkyClaims Commands

## User Commands
| Command (Alias) | Description | Permission |
| --------------- | ----------- | ---------- |
| `skyclaims`<br />`island`<br />`is` | Main command used to run other commands or display help | `none` |
| `is help` | Displays info on command usage, if player has permission to use a command | `skyclaims.command.help` |
| `is create [schematic]` | Used by a Player to create an Island | `skyclaims.command.create`<br />_*may require [argument perms](#command-arguments)_ |
| `is expand [blocks]` | Used by a Player to expand their Island's size | `skyclaims.command.expand` |
| `is list` | Display a list of Islands | `skyclaims.command.list`<br />others: `skyclaims.admin.list` |
| `is lock`<br />`is unlock` | used to lock/unlock an island from visitors | `skyclaims.command.lock` |
| `is info [player]` | Displays information about your island or the designated player's island | `skyclaims.command.info`<br />others: `skyclaims.admin.info` |
| `is setspawn` | Used by a Player to set the spawn of the current Island | `skyclaims.command.setspawn` |
| `is setbiome <biome> [target]` | Used by a Player to set the biome of a block, chunk, or island (default: island) | `skyclaims.command.setbiome`<br />_*may require [argument perms](#command-arguments)_ |
| `is spawn [player]`<br />`is tp [player]` | Used to telport to the spawn of your or the player specified's island | `skyclaims.command.spawn`<br />others: `skyclaims.admin.spawn` |

## Command Arguments
**Command argument permission checking can be turned on via the SkyClaims config for the following:**

| Command Argument | Description | Permission |
| --------------- | ----------- | ---------- |
| _create_ - `[schematic]` | use to give access to specific schematics beyond the default | `skyclaims.arguments.schematics.<schematic>` |
| _setbiome_ - `<biome>` | use to limit access to specific biome types | `skyclaims.arguments.biomes.<biome>` |
| _setbiome_ - `[target]` | use to limit access to different sized targets | `skyclaims.arguments.block`<br />`skyclaims.arguments.chunk` |

## Admin Commands
| Command (Alias) | Description | Permission |
| --------------- | ----------- | ---------- |
| `isa`<br />`is admin` | Used to run admin commands or display admin help | `skyclaims.admin.base` |
| `isa cs <name>`| Used to create a schematic to use with is create<br />(Use a Golden Axe as a selection tool) | `skyclaims.admin.schematic.create` |
| `isa transfer [owner] <newowner>` | Transfer an island to another player | `skyclaims.admin.transfer` |
| `isa delete <player> [regen]` | Used to delete the specified player's island, accepts optional true/false to disable region regeneration | `skyclaims.admin.delete` |
| `isa reload` | Used to reload the config, schematics directory, & database  | `skyclaims.admin.reload` |