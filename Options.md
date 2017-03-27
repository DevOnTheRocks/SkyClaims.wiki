# Options
Options are like configs but they are set using a permissions plugin and support custom values for players and/or groups.
Options can also be defined in specific contexts (_server, world, claim, etc_) when supported by your permissions plugin.

## Available Options

| Option | Description |
| ------ | ----------- |
| `skyclaims.default-schematic` | The schematic that will be used when `is create` is used without a supplied schematic. |
| `skyclaims.default-biome` | The [Biome Type](/DevOnTheRocks/SkyClaims/wiki/Biome-Types) to use, if any, to set an island to on creation. |
| `skyclaims.min-size` | **Half** of the width of an island in blocks used to claim the player's usable space. _Accepts 8 - 256_ |
| `skyclaims.max-size` | **Half** of the max width of an island. Limits use of `/is expand` beyond this value. _Accepts min-size - 256_ |

### Default Values
Options may have their default values set in the SkyClaims config. If you intend to have the same options set for all players/groups, you only need to change the option values in the config.

### Examples (LuckPerms)
- `lp group default meta set skyclaims.default-schematic sf3` **->** islands will be made using sf3.schematic
- `lp group default meta set skyclaims.default-biome plains` **->** islands will be created as plains
- `lp group default meta set skyclaims.min-size 128` **->** Initial islands will be 256x256 blocks
- `lp group default meta set skyclaims.max-size 240` **->** Max islands size will be 480x480 blocks