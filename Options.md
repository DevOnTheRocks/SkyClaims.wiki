# Options
Options are like configs but they are set using a permissions plugin and support custom values for players and/or groups.
Options can also be defined in specific contexts (_server, world, claim, etc_) when supported by your permissions plugin.

## Available Options

| Option | Value | Description |
| ------ | ----- | ----------- |
| `skyclaims.default-schematic` | **Default:** _island_<br />Accepts a schematic name | The schematic that will be used when `is create` is used without a supplied schematic. |
| `skyclaims.default-biome` | **Default:** _none_<br />Accepts a [Biome Type](/DevOnTheRocks/SkyClaims/wiki/Biome-Types) | The [Biome Type](/DevOnTheRocks/SkyClaims/wiki/Biome-Types) to use, if any, to set an island to on creation. |
| `skyclaims.initial-size` | **Default:** _48_<br />Accepts 8-256 | Half of the width of an island in blocks used to claim the player's usable space. _Default value creates 96x96 claims._ |
| `skyclaims.max-size` | **Default:** _64_<br />Accepts `initial-size`-256 | Half of the max width of an island. Limits use of `/is expand` beyond this value. |

### Examples (LuckPerms)
- `lp group default meta set skyclaims.default-schematic sf3` **->** islands will be made using sf3.schematic
- `lp group default meta set skyclaims.default-biome plains` **->** islands will be created as plains
- `lp group default meta set skyclaims.initial-size 128` **->** Initial islands will be 256x256 blocks
- `lp group default meta set skyclaims.max-size 240` **->** Max islands size will be 480x480 blocks