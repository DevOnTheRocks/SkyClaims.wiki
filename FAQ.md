# Frequently Asked Questions

## How do I prevent players from building outside their islands?
## 我如何阻止玩家在岛外放置方块
> By default GriefPrevention allows players to build in the wilderness (unclaimed areas). To limit players from building outside their island, (claimed area) permission to `place-block`s must be denied in the wilderness using [GP flags](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Flags). _At this time it is not possible for plugins to set flags using the GP API so it must be done manually._

> 在GriefPrevention（后文用GP代替）权限管理中，默认玩家可以在野外（即领地外）放置方块。所以如果要防止玩家在领地外放置方块，你需要用[GP flags](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Flags)来设置玩家在领地外的`place-block`权限为`denied`
并且由于这个不是GP插件API的设置，你需要手动来完成这个设定。

> To manually set the flag, stand/fly in the wilderness _(verify claim type using /claiminfo)_ and run the command `/cf block-break any false`.

> 具体操作如下：站在领地外（用`/claiminfo`确认是否在领地外），使用命令：`/cf block-break any false`。

## How do I create a void world?
## 我如何来创建一个完全空白的世界？
> SkyClaims does not affect world generation in any way. You must use Sponge, another plugin or a mod to control world generation. Sponge offers the `sponge:void` world generation modifier that can be used in the world.conf Sponge config of that world or with world management plugins such as Nucleus or Project Worlds. The Forge mods YUNoMakeGoodMap or Garden of Glass may also be used to configure void generation.

> （译者：个人建议使用sponge的设置或者Minecraft里面自带的那个空白世界设定）

> SkyClaims不能够影响世界生成，所以你需要利用sponge或者其他世界管理插件或者mod来生成世界。如：
> 1.sponge提供了一个`sponge:void`的选项在world.conf文件配置里面。
> 2.其他世界管理插件如 Nucleus 或者 Project Worlds。forge mod如 YUNoMakeGoodMap 或者 Garden of Glass 也可以生成空白世界。