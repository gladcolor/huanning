---
title: "SIM: Measuring the Built Environment from Street View Images"
date: 2026-12-08T10:00:00-05:00
area: Street view, built environment, GeoAI
summary: "An open-source framework that turns street view panoramas into map measurements: road and sidewalk widths, the locations of stop signs and doors, and the diameters of street trees."
image: media/projects/sim/cover.webp
paper_url: https://doi.org/10.1080/17538947.2026.2678084
repo_url: https://github.com/gladcolor/street_image_mapping_v2
tags:
- Street View
- Built Environment
- GeoAI
- Urban Trees
---

Cities need to know how wide their roads and sidewalks are, where every traffic sign stands, and how big their street trees have grown. These built environment audits have long been done by field crews with tape measures and clipboards, which is slow and costly. Street view images now cover most streets, and AI models can find roads, signs, and trees in them. Finding an object in a photo, however, is not the same as measuring it. A city needs a location on the map and a size in meters.

SIM (Street Image Mapping) adds this measuring step. It is an open-source framework that converts what an AI model sees in a street view panorama into coordinates and real-world sizes. The paper, [SIM: a framework for geometric measurement of built environment features using street view imagery](https://doi.org/10.1080/17538947.2026.2678084), appeared in the *International Journal of Digital Earth* in 2026 and is open access.

## How it works

A street view panorama stores the full sphere around the camera in one flat image. Each pixel's column gives a compass direction from the camera, and each row gives an angle above or below the horizon. Combined with the camera's location and height from the panorama's metadata, these angles become measurements on the ground. SIM provides three pipelines built on this idea.

## 1. Width of roads and sidewalks

SIM labels each panorama pixel as road, sidewalk, vehicle, and so on, then projects it into a top-down map around the camera. It draws scan lines across the street every 0.25 m. Each scan line that crosses the road surface gives one width measurement. Lines that touch a parked car or run into a side street are removed automatically. In Washington, D.C., SIM produced 8 million valid road width measurements. Checked against hand measurements, the median error was about half a meter on roads averaging close to 10 m wide.

![Left: a top-down land cover map made from a panorama, with scan lines across the road; lines that touch vehicles or extend into a side street are removed. Right: road width measurements in Washington, D.C., shown in green against the true road edges in pink](media/projects/sim/road-width.webp)

*Left: scan lines on a top-down map made from one panorama. Right: width measurements (green) against the true road edges (pink) in Washington, D.C.*

## 2. Locations of objects with a known size

Many street objects come in standard sizes. A stop sign, for example, has a standard height, and so does a door. When the real height of an object is known, the angles to its top and bottom tell how far it is from the camera, much as a surveyor measures distance with a leveling rod. With that distance and direction, SIM places the object on the map. In Maryland, SIM located more than 10,000 stop signs, and most of them landed within 2 m of their true positions.

![Left: the camera, the object, and the angles to its top and bottom that give the distance. Right: stop signs located by SIM in Maryland, in green, next to their true positions, in red](media/projects/sim/stop-sign.webp)

*Left: the angles to an object's top and bottom give its distance from the camera. Right: stop signs located by SIM (green) and their true positions (red) in Maryland.*

## 3. Diameter of street trees

For a tree trunk, neither the location nor the size is known in advance. SIM finds the trunk with an AI segmentation model, locates it by triangulation from two panoramas taken at different spots, and then converts the trunk's width in the photo into meters using its distance from the camera. Two separate views of the same trunk should give the same diameter, which provides a built-in check.

![The same street tree seen from two street view panoramas; both views measure a trunk diameter of 0.78 m, marked with a red line above the tree's base](media/projects/sim/tree-diameter.webp)

*The same trunk measured from two panoramas. Both views give a diameter of 0.78 m.*

This pipeline is the starting point of our [Global Street Tree Diameter Growth Monitoring](../street-tree-diameter/) project, which follows city trees year after year in historical street view images.

## Code

- [gladcolor/street_image_mapping_v2](https://github.com/gladcolor/street_image_mapping_v2): the current version, with all three pipelines, a tree diameter notebook, the street view image library that SIM is built on, and a field-by-field reference for Google Street View requests and responses.
- [gladcolor/street_image_mapping](https://github.com/gladcolor/street_image_mapping): the first release, with the road width and stop sign pipelines and an [example notebook on Google Colab](https://colab.research.google.com/drive/1sS1HmovMwxjax_0e8uqZm3Xtk-Xd-pef?usp=sharing).

SIM builds on two of our earlier studies: [estimating the lowest floor elevation of houses from street view images](https://doi.org/10.1080/13658816.2021.1981334) (*International Journal of Geographical Information Science*, 2021), which introduced the distance measurement used in pipeline 2, and [converting street view images to land cover maps to map sidewalks](https://doi.org/10.1016/j.compenvurbsys.2022.101808) (*Computers, Environment and Urban Systems*, 2022), which led to pipeline 1.

**Citation:** Ning, H., Li, Z., Yu, M., & Yin, W. (2026). SIM: a framework for geometric measurement of built environment features using street view imagery. *International Journal of Digital Earth*, 19(1), 2678084. <https://doi.org/10.1080/17538947.2026.2678084>
