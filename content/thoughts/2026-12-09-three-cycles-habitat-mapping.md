---
title: "The Three Cycles of Vector Habitat Mapping"
date: '2026-12-09T08:00:00-05:00'
summary: "A satellite image is a snapshot. To map where mosquitoes and ticks can breed, three cycles must line up: the sensor's acquisition cycle, the habitat's life cycle, and the vector's life cycle. A habitat counts only if it lasts longer than the vector's life cycle. The idea grew out of my postdoctoral project on an invasive urban malaria mosquito, and a peer reviewer singled it out as one of the strongest parts of a review paper I co-wrote."
---

This post shares an idea from the section I originally wrote for a co-authored review paper on Earth observation for vector habitat mapping. One reviewer singled out the discussion of matching satellite acquisitions with habitat dynamics and vector life cycles as one of the strongest parts of the manuscript, so I would like to share it here.

The idea came from my [postdoctoral project at Emory](../../project/mosquito-habitat/), a Gates Foundation-supported study of *Anopheles stephensi*. This urban malaria mosquito from Asia has invaded East Africa, including Ethiopia, and breeds in man-made water containers, especially construction pits. When we map its habitats from satellite images, the same questions keep coming up: does the pit in the image still hold water, and has it held water long enough to produce mosquitoes? Those questions are about timing, and timing turns out to matter for vector habitat mapping in general.

## The vector, the place, and the cycle

Across the studies we reviewed, there is no single remote sensing product that works for every disease. The products that dominate the literature are not chosen because they are the best in general. They are chosen because they must fit three things at once.

- **The vector** sets what must be observed. Malaria mosquitoes (*Anopheles*) follow water, so malaria mapping leans on rainfall, surface water, and terrain wetness. Dengue and Zika mosquitoes (*Aedes*) breed in containers around homes, so those studies need very-high-resolution, street view, and drone imagery of the urban fabric. Lyme disease ticks (*Ixodes*) depend on forests, hosts, and woodland microclimate, so those studies rely on land-cover and forest-structure products.
- **The place** sets what can actually be acquired. The regions with the highest malaria burden are often the least able to afford fine-scale imagery, so detailed mapping is scarce exactly where the need is greatest.
- **The cycle** is the deepest constraint, and no platform fully solves it.

## Three cycles that rarely line up

Habitat mapping has to reconcile three cycles:

1. **The sensor's acquisition cycle.** A satellite passes over a place every few days or weeks, and clouds remove some of those images. Each image is a snapshot of one moment.
2. **The habitat's life cycle.** A rain-fed pool may hold water for only a few days. A construction pit may hold water for weeks or months, until it is filled in or built over. Rivers and ponds shrink in the dry season.
3. **The vector's life cycle.** A mosquito needs standing water long enough to develop from egg to adult, and that time depends on temperature.

From these three cycles comes a simple rule: **a habitat is viable only if it persists longer than the life cycle of the vector.** A pool that dries within a few days cannot produce adult mosquitoes, even if mosquitoes lay eggs in it. A meaningful habitat map therefore needs images taken at the right time within the life cycles of both the habitat and the vector.

![Three timelines. Sensor: images at regular intervals, one of them cloudy. Habitat: a short-lived rain-fed pool that falls between two images, and a construction pit that holds water much longer. Vector: development in the pool stops when the water is gone, while the pit supports repeated generations.](media/thoughts/three-cycles/three-cycles.webp)

*The three cycles. No image sees the short-lived pool, and the pool dries before larvae become adults. Several images see the construction pit, which outlasts the mosquito's life cycle and supports repeated generations.*

## Where comes from terrain, when comes from climate

Remote sensing delivers two largely stable factors very well. Terrain controls where water collects and stays; a single elevation dataset such as SRTM serves most studies. Land cover labels candidate breeding sites, shelters, hosts, and food sources across large areas. Together they describe **where** a habitat can exist.

But this spatial template is not the habitat itself. Temperature, rainfall, humidity, hydrology, and human water use decide **when** the template becomes usable by mosquitoes, and imagery captures them only indirectly ([Bomblies et al., 2008](https://doi.org/10.1029/2008WR006917); [Dieng et al., 2024](https://doi.org/10.1029/2023WR034975)). Because every image is a snapshot, a single image cannot represent influences that build up over longer periods, and it can easily miss a short-lived habitat that appears and vanishes between two acquisitions. Field observations used to train and test models are also often recorded days or weeks apart from the image they are matched to.

## Seasons help, but only for broad maps

Seasons offer a partial way out. Seasonal climate is fairly stable from year to year, and a mosquito's life cycle is short compared with year-to-year change, so the conditions a population experiences rarely shift within one cycle. Long-term climate averages and multi-year image composites are therefore enough to map broad, recurring suitability ([Kiang et al., 2006](https://doi.org/10.4081/gh.2006.282); [Kulkarni et al., 2010](https://doi.org/10.1371/journal.pone.0009396)). Tight timing becomes essential when the goal is operational: finding the short-lived pools and filled containers that are producing mosquitoes right now ([Marston et al., 2023](https://doi.org/10.3390/rs15010043)).

Spatial resolution raises a parallel question. The same landscape looks like continuous suitable habitat in coarse imagery and like scattered micro-habitats in fine imagery. Whether a habitat reads as continuous or patchy depends on the vector's ecological grain, and also on study extent, cost, cloud cover, and processing capacity.

This is why no single sensor is enough. Coarse, frequently repeated archives give the seasonal backbone; very-high-resolution and drone imagery resolve micro-habitats ([Carrasco-Escobar et al., 2019](https://doi.org/10.1371/journal.pntd.0007105); [Knoblauch et al., 2024](https://doi.org/10.1038/s41598-024-67914-w)); climate products supply the timing that imagery cannot; and field surveillance anchors the whole to what is actually on the ground.

## Back to the postdoctoral project

In the project, construction pits, a major breeding site type for *An. stephensi*, are detected from satellite imagery.

![Satellite image of a neighborhood with detected construction pits outlined in yellow boxes](media/google-sites/projects/amxu72tmlsbxbe1ip0wpjlv81gptovvlmjat63ck21mjn0ob044w98h-1cab0d552.png)

*Construction pits detected from satellite imagery.*

Each of the three cycles shows up in this work.

- **The habitat cycle.** A construction pit is dug, collects water, and is later filled in or built over. A satellite image shows that a pit existed on the image date, not whether it holds water and larvae today. In the project, satellite detection is paired with an online map for field larval surveys, so survey teams can check what one image cannot.
- **The vector cycle.** In the mosquito influence network in [Research Architect](../../project/research-architect/), the link from water-holding duration to larval productivity is marked as a necessary link, with a literature review attached. That link is the viability rule above, written as a relation that field data can test. The evidence behind such links comes from a [research graph of dry-season *An. stephensi* larval productivity](https://gladcolor.github.io/Ethiopia_larva/lore_reports/dry_season_anopheles_stephensi_larval_productivity_factors.html), built from the mosquito research literature.
- **The sensor cycle.** Rain-fed pools come and go between images, while pits and stored water can remain through the dry season. The date of the image we use therefore decides which habitats a map can show.

The reviewer's comment told me that this way of thinking, starting from the timing of the sensor, the habitat, and the vector before choosing a product, is useful to the wider field and not only to our project.

Related thoughts: [Spatial Knowledge Stores as Infrastructure](../2026-12-08-spatial-knowledge-infrastructure/), which uses the same mosquito example to show how evidence about habitats can be stored with its place, time, and conditions.

## References

Bomblies, A., Duchemin, J.-B., & Eltahir, E. A. B. (2008). Hydrology of malaria: Model development and application to a Sahelian village. *Water Resources Research*, 44(12), W12445. <https://doi.org/10.1029/2008WR006917>

Carrasco-Escobar, G., Manrique, E., Ruiz-Cabrejos, J., et al. (2019). High-accuracy detection of malaria vector larval habitats using drone-based multispectral imagery. *PLOS Neglected Tropical Diseases*, 13(1), e0007105. <https://doi.org/10.1371/journal.pntd.0007105>

Dieng, M. D. B., Tompkins, A. M., Arnault, J., et al. (2024). Process-based atmosphere-hydrology-malaria modeling: Performance for spatio-temporal malaria transmission dynamics in sub-Saharan Africa. *Water Resources Research*, 60(6), e2023WR034975. <https://doi.org/10.1029/2023WR034975>

Kiang, R., Adimi, F., Soika, V., et al. (2006). Meteorological, environmental remote sensing and neural network analysis of the epidemiology of malaria transmission in Thailand. *Geospatial Health*, 1(1), 71-84. <https://doi.org/10.4081/gh.2006.282>

Knoblauch, S., Su Yin, M., Chatrinan, K., et al. (2024). High-resolution mapping of urban *Aedes aegypti* immature abundance through breeding site detection based on satellite and street view imagery. *Scientific Reports*, 14(1), 18227. <https://doi.org/10.1038/s41598-024-67914-w>

Kulkarni, M. A., Desrochers, R. E., & Kerr, J. T. (2010). High resolution niche models of malaria vectors in northern Tanzania: A new capacity to predict malaria risk? *PLOS ONE*, 5(2), e9396. <https://doi.org/10.1371/journal.pone.0009396>

Marston, C., Rowland, C., O'Neil, A., et al. (2023). Developing the role of Earth observation in spatio-temporal mosquito modelling to identify malaria hot-spots. *Remote Sensing*, 15(1), 43. <https://doi.org/10.3390/rs15010043>
