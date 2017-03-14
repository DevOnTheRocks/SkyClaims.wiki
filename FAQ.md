# Frequently Asked Questions

## How Do I prevent a player from building outside their island?
> By default GriefPrevention allows players to build in the wilderness (unclaimed areas). To limit players from building outside their island (claimed area) permission to `place-block` must be denied in the wilderness using [GP flags](https://github.com/MinecraftPortCentral/GriefPrevention/wiki/Flags). _At this time it is not possible for plugins to set flag using the GP API so it must be done manually._

> To do this stand/fly in the wilderness (verify with /claiminfo) and run the command `/cf block-break any false`.

## How do I create a void world?
> SkyClaims does not affect world generation in anyway. You must use Sponge, another plugin or a mod to control world generation. Sponge offers the `sponge:void` world generation modifier that can be using in the world.conf or with world management plugins such as Nucleus or Project Worlds. The Forge mods YUNoMakeGoodMap or Garden of Glass may also be used to configure void generation.