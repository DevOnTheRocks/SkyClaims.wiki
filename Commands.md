# SkyClaims Commands

## User Commands
| Command (Alias) | Description | Permission |
| --------------- | ----------- | ---------- |
| `skyclaims`<br />`island`<br />`is` | Main command used to run other commands or display help | `none` |
| `is help` | Displays info on command usage, if player has permission to use a command | `skyclaims.command.help` |
| `is create` | Used by a Player to create an Island | `skyclaims.command.create`<br />`skyclaims.arguments.schematics.<schematic>` |
| `is info [player]` | Displays information about your island or the designated player's island | `skyclaims.command.info`<br />`skyclaims.admin.info` |
| `is setspawn` | Used by a Player to set the spawn of the current Island | `skyclaims.command.setspawn` |
| `is setbiome <biome> [-b|-c|-i]` | Used by a Player to set the biome of a block, chunk, or island | `skyclaims.command.setbiome.base`<br />`skyclaims.arguments.block`<br />`skyclaims.arguments.chunk`<br />`skyclaims.arguments.island`<br />`skyclaims.arguments.biomes.<biome>` |
| `is spawn [player]`<br />`is tp [player]` | Used to telport to the spawn of your or the player specified's island | `skyclaims.command.spawn`<br />`skyclaims.admin.spawn` |