# Mangroves Thesis Wiki

This is a proposed stochastic spatially-explicit agent-based model of mangrove forest regrowth. In the Philippine coastal areas, mangrove plots are often severely damaged by frequent storms. To effectively guide conservation efforts, data regarding the regeneration behavior of mangrove forests is crucial. This model aims to simulate forest growth and regrowth after storms and supports the simulation of a multi-species mangrove forest in a fragmented habitat.

## Fundamentals

Mangrove growth is tracked using a single state variable--the *diameter at breast height* ![D](http://www.sciweavers.org/tex2img.php?eq=%25%25%25%0AD%0A%25%25%25&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0) of each mangrove agent. This alone determines the maturity of the plant. Growth (or change in the diameter) occurs according to the equation proposed by [Salmo & Juanico](http://philscitech.org/2015/1/2/019.html), and is primarily influenced by salinity, tidal inundation, competition, and species traits.

Seed dispersal is simulated similar to diffusion, where each patch has a chance of recruiting a new plant. The chance of recruitment is a spatiotemporally colored random variable that "spreads out" from patches with mature trees.

Plants randomly die (from natural causes), with a probability that scales down as the plant reaches greater maturity. In this case, seedlings are most vulnerable. Plants can also die from storms. Storms occur as Poisson events and affect a wide area at once. In this case, trees with few neighbors are most vulnerable.

## Prerequisites

- Netlogo

## Wiki Articles

1. What Type of Model is this?
2. How the Model Works
3. Variables and Parameters
4. User Guide

## Contact Us

For any questions, please email [vffiestada@up.edu.ph](mailto:vffiestada@up.edu.ph).