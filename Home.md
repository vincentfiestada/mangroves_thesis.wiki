# Mangroves Thesis Wiki

This is a proposed stochastic spatially-explicit agent-based model of mangrove forest regrowth. In the Philippine coastal areas, mangrove plots are often severely damaged by frequent storms. To effectively guide conservation efforts, data regarding the regeneration behavior of mangrove forests is crucial. This model aims to simulate forest growth and regrowth after storms and supports the simulation of a multi-species mangrove forest in a fragmented habitat.

## Fundamentals

Mangrove growth is tracked using a single state variable--the *diameter at breast height* of each mangrove agent. This alone determines the maturity of the plant. Growth (or change in the diameter) occurs according to the equation proposed by [Salmo & Juanico](http://philscitech.org/2015/1/2/019.html), and is primarily influenced by salinity, tidal inundation, competition, and species traits.

Seed dispersal is simulated similar to diffusion, where each patch has a chance of recruiting a new plant. The chance of recruitment is a spatiotemporally colored random variable that "spreads out" from patches with mature trees.

Plants randomly die (from natural causes), with a probability that scales down as the plant reaches greater maturity. In this case, seedlings are most vulnerable. Plants can also die from storms. Storms occur as Poisson events and affect a wide area at once. In this case, trees with few neighbors are most vulnerable.

## Prerequisites

- Netlogo

## Wiki Articles

1. What Type of Model is this? (WIP)
2. How the Model Works (WIP)
3. [Variables and Constants](Variables-and-Constants)
4. [User Guide](User-Guide)

## Contact Us

For any questions, please email [vincent@vincent.click](mailto:vincent@vincent.click) or [andrew_lorbis@yahoo.com](andrew_lorbis@yahoo.com).