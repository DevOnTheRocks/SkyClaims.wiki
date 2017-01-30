# Options
Options are like configs but they are set using your permissions plugin and can be set per player/group or in any context
 supported by your permissions plugin.

###Example Usage 
**LuckPerms:** `lp group default meta setskyclaims.initial-size 240`

## Available Options

| Option | Value | Description |
| ------ | ----- | ----------- |
| `skyclaims.default-schematic` | **Default:** _island_<br />Accepts a schematic name | The schematic that will be used when `is create` is used without a supplied schematic |
| `skyclaims.default-biome` | **Default:** _none_<br />Accepts a [Biome Type](/DevOnTheRocks/SkyClaims/wiki/Biome-Types) | The [Biome Type](/DevOnTheRocks/SkyClaims/wiki/Biome-Types) to use, if any, to set an island to on creation |
| `skyclaims.initial-size` | **Default:** _32_<br />Accepts 8-255 | Half of the starting width of an island used to claim the player's usable space  |