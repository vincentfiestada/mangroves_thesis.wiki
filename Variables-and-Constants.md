# Variables and Constants

This section lists and describes variables and constants used in the model. These are used both in the internal simulation and for data collection.

### A Note on Units

For the variables and parameters below, the following units of measurement are used:

- centimeters (length)
- days (time)

## Mangrove Variables

- **diameter:** The diameter of the mangrove at breast height; also determines maturity
- **age:** How long the mangrove has been alive (in days) The age has no direct relationship with the plant's maturity (see diameter). It updates during each step of the simulation depending on the random time increment
- **alpha:** agent-specific allometric constant relating diameter to height
- **beta:** agent-specific allometric constant relating diameter to crown radius
- **gamma:** agent-specific allometric constant that modifies growth based on maximum diameter
- **omega:** growth equation harmonizing constant
- **buffSalinity:** sensitivity to salinity
- **buffInundation:** sensitivity to tidal inundation
- **buffCompetition:** sensitivity to competition from neighbors


## Patch Variables

- **fertility:** If False, plants cannot grow on the patch (e.g. sea, rocks, residential). In future, this can be modified to be a multiplier that modifies how fast plants on the patch grow.
- **salinity:** Salinity effect on this patch
- **inundation:** Tidal inundation effect on this patch
- **recruitmentChance:** Probability (0-1) that this patch will grow a new seedling (Spatio-temporally coloured noise)
- **whiteNoise:** Current white noise term for recruitmentChance of this patch (Gaussian white noise)
- **bigPatch:** Identifies a local group/region that the patch belongs to. Used in block disturbance.
- **features:** Internal data from map which identifies features of the patch, i.e. if it is part of a residential area or which species are planted on initially planted on the patch

## Global Variables

- **deltaT:** Random time increment for the current step of the simulation. (See Salmo & Juanico's paper for more information on scheduling)
- **days:** Number of days simulated
- **nextStorm:** schedule for when the next storm hits. It is calculated as a sample from an Exponential distribution (since storms are assumed to Poisson events)
- **stormOccurred:** True if a storm occurred during the previous step
- **stormKilled:** Number of plants killed by the storm during the previous step
- **popBeforeStormNative:** Native species population before the previous storm occurred
- **popBeforeStormPlanted:** Planted species population before the previous storm occurred
- **regenerationTimeNative:** Time since the previous storm and before the native population has recovered
- **regenerationTimePlanted:** Time since the previous storm and before the planted population has recovered
- **avgRegTimeNative:** Current average regeneration time for the native species
- **avgRegTimePlanted:** Current average regeneration time for the planted species
- **regTimeNativeCount:** Number of recovery times recorded for the native species
- **regTimePlantedCount:** Number of recovery times recorded for the planted species
- **avgLifespan:** Average lifespan of mature mangrove trees