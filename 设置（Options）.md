# 设置
设置类似于配置信息，但是它们需要权限管理插件并且可以自定义参数给玩家或者队伍。
当权限管理插件支持时候，设置也可以在不同世界中配置不同参数。

## 可选设置

| 设置 | 参数 | 描述 |
| ------ | ----- | ----------- |
| `skyclaims.default-schematic` | **默认值：** _island_<br />接受任意空岛模板名称 | 当`is create`指令参数为空时候的默认值 |
| `skyclaims.default-biome` | **默认值：** _空_<br />Accepts a [生物群落类别](/DevOnTheRocks/SkyClaims/wiki/生物群落类别（Biome-Types）) | 设置[生物群落类别](/DevOnTheRocks/SkyClaims/wiki/生物群落类别（Biome-Types）)，只有设置了此项，您才能在您的空岛修改相应的生物类别 |
| `skyclaims.initial-size` | **默认值：** _48_<br />取值范围：8-256 | 二分之一的两空岛间距离 _默认建立一个范围为 96 x 96 的空岛_ |
| `skyclaims.max-size` | **默认值：** _64_<br />取值范围： `最大值`-256 | 二分之一空岛最大宽度。本项取值限制的是`/is expand`命令的取值范围 |

###例子(以LuckPerms为例)
- `lp group default meta set skyclaims.default-schematic sf3` **->** 空岛模板默认使用sf3.schematic
- `lp group default meta set skyclaims.default-biome plains` **->** 空岛以plains生物群系生成
- `lp group default meta set skyclaims.initial-size 128` **->** 空岛初始范围为 256 x 256 个区块
- `lp group default meta set skyclaims.max-size 240` **->** 空岛最大为 480 x 480 个区块