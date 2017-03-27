# User Guide

This article provides information on how to use the model. Please note that you must have Netlogo (at least v 5.3.1) to open and use the model.

## Using the Interface

Before beginning the simulation, you'll notice that there are several input fields and controls that allow you to customize the parameters for the simulation. You can see their uses below:

![UI Labels Page 1 Image](https://github.com/vincentfiestada/mangroves_thesis/blob/master/model/ui_labels1.gif)

1. This is a 2D representation of the simulation. The brown areas are land, the blue areas are sea, the gray areas are residential, the green dots are native mangrove species, and the cyan dots are non-native mangroves. (Larger dots with darker colors represent more mature mangroves) On the lower left corner, the current population is displayed.
2. The number of native species mangroves to begin with. They will start with random maturities.
3. The number of non-native (planted) mangroves to begin. They will all start as seedlings.
4. Controls how varied the allometric constants *alpha, beta,* and *gamma* will be from individual to individual.
5. Reset simulation. Click this before clicking "Go".
6. Begin the simulation. Click again to pause.
7. Activate Terrain View. This will show the default view of the map on [1].
8. Activate Salinity View. This will show salinity hotspots on the map [1].
9. Number of days to simulate. (Not equal to the number of steps)
10. Correlation Time. Parameter for generating spatiotemporally coloured noise.
11. Diffusion Rate. Parameter for generating spatiotemporally coloured noise.
12. Storms are scheduled as Poisson events (with Exponentially distributed number of days in between). This is the average number of days between storms
13. Activate Inundation View. This will show tidal inundation hotspots on the map [1].
14. The number of blocks that will be affected by storms. The higher this is, the more devestating storms will be.
15. Activate Recruitment Chance View. This will show the recruitment chance of each patch on the map [1]. (Cyan = higher recruitment chance)
16. Activate Big Patch View. This will show how the map [1] is divided into "big patches". regions.
17. Activate Mortality View. This will show which occupied patches have plants with higher chances of dying from natural causes (Darker = higher probability of dying)
18. Relative filename of the features file, which should contain information about the features on the map.
19. Relative filename of the distances file, which should contain information about the distance of each patch from the ocean/sea.
20. Switches to control which allometric parameters to vary among individual agents.
21. Number of days simulated
22. When the next storm will occur
23. Switch to control whether storms occur or not
24. Population Graph. It shows the number of mangroves of each species over time. The red dots are when storms happen.
25. Determines how much the chances of dying from a storm is mitigated by the number of neighbors a tree has.
26. How big mangroves are drawn on the map [1]. This has nothing to do with the internals of the simulation.
27. Graph of population, broken down by maturity levels (seedling, sapling, tree)
28. Graph of average tree diameter over time
29. Graph of average tree age over time
30. Graph of recorded regeneration times over time
31. Graph of number of mangroves killed by storms over time

![UI Labels Page 2 Image](https://github.com/vincentfiestada/mangroves_thesis/blob/master/model/ui_labels2.gif)