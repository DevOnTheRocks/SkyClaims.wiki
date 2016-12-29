## General Information

SkyClaims islands uses a standardized layout. Only one island will be generated per [Minecraft Region](http://minecraft.gamepedia.com/Region_file_format). This approach has the benefit of providing a lot of flexibility for changing Island sizes without ever requiring resetting because of incompatible configuration changes. The max island size due to this design is 512x512 (32x32 chunks) minus half of the blocks you want to reserve as a division between adjacent islands. Isolating each island to its own region also help simplify rollbacks and minimizes the effects of most chunk corruption to one island.

## Island Placement

Island placement is planned to be done as an outward spiral from Region 0,0. At time of setup, you will be able to reserve an odd perfect square (1, 9, 25 etc) of regions for a spawn/admin area if you chose to not utilize a separate dimension for this purpose. This creates a cool effect where all the Islands will circle around the spawn in a neat neighborhood.

![Spiral Layout](http://i40.tinypic.com/9thdtc.png)