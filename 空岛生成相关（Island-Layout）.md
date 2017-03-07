## 简介

SkyClaims空岛使用标准生成方式生成。
每一个[Minecraft 区域](http://minecraft.gamepedia.com/Region_file_format)仅生成一个空岛。
这种方法的好处是提供了很大的灵活性，当改变岛大小时不需要重置或者更改那些因为不兼容的配置。
最大空岛尺寸为 512 x 512 (32 x 32) - [一半你想要保留]
The max island size due to this design is 512 x 512 (32 x 32 chunks) minus half of the blocks you want to reserve as a division between adjacent islands.
Isolating each island to its own region also help simplify rollbacks and minimizes the effects of most chunk corruption to one island.

## Island Placement

Island placement is done as an outward spiral from region 0,0.
At time of setup, you will be able to reserve a square number of regions for a spawn/admin area.
If you choose utilize a separate dimension for this purpose, region 0,0 will still be reserved for world spawn!
This creates an effect where all the islands circle around the spawn in an awesome neighborhood!
Regions with deleted islands will be reutilized by the island generator upon the next island creation.

![Spiral Layout](images/SpiralLayout.png)