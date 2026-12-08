---
title: "Where People Are, Not Where They Sleep: Our Hourly Population Data in a Spatial Criminology Course"
date: '2026-12-08T08:00:00-05:00'
summary: "Dr. Jyotishka Datta, a statistics professor at Virginia Tech, added our nationwide hourly population paper to his spatial criminology reading course and called it a methodologically important paper for crime analysis."
image: media/post/hourly-population-crime/hourly-population-map.webp
tags:
- Human Mobility
- Population
- Spatial Statistics
- Crime Analysis
---

We were glad to find that Dr. Jyotishka Datta, Associate Professor in the Department of Statistics at Virginia Tech, has included our paper in his [Spatial Criminology reading course](https://github.com/DattaHub/dattahub.github.io/blob/master/analysis/spatial_criminology_reading_list.md). The course is an independent study for advanced undergraduates. It teaches spatial data science in R and applies it to questions about crime. Our paper, [Nationwide Hourly Population Estimating at the Neighborhood Scale in the United States Using Stable-Attendance Anchor Calibration](https://arxiv.org/abs/2602.12291), has its own section in the reading list, "Dynamic Population as a Covariate." He introduces it as:

> A methodologically important paper for crime analysis.

He asks students to read the abstract and the methods section carefully, and he schedules the paper for week 5 of the course.

![Section 1.5 of the Spatial Criminology reading list, which introduces our hourly population paper and its data on Hugging Face](media/post/hourly-population-crime/reading-list-dynamic-population.webp)

## Why crime analysis needs hourly population

A crime rate needs a denominator. Most studies divide the number of incidents in an area by the number of residents from the Census. The Census counts people at their homes. Many incidents, however, happen where people work, shop, travel, or go out at night.

This mismatch can mislead. A downtown block with few residents but thousands of workers and visitors can look extremely dangerous per resident. A commuter suburb that empties out each morning can look safer than it is during the day. Hourly population fixes the mismatch: incidents in a place and hour are divided by the people present in that place and hour. In a statistical count model, the hourly population can enter as the exposure term. This helps separate a high count caused by a large crowd from a place where the risk per person is truly high.

## A student project on alcohol-related crashes

The course also suggests a student project on alcohol-related crashes in Virginia. Public crash records from the Virginia Department of Transportation include the location, the time, and whether alcohol was involved. One step in the project is to test whether our hourly population data are a better exposure denominator than residential population. This is a natural test: a nightlife district at 1 a.m. or a busy travel corridor at rush hour holds far more people than its residential count suggests.

![Project B of the reading list, alcohol-related crash clustering in Virginia, which suggests testing the hourly population data as an exposure denominator](media/post/hourly-population-crime/reading-list-crash-project.webp)

## How the method works, in plain words

Smartphone mobility data see only part of the population, and the part they see changes over the day. At night, people stay home and their phones report few location events. If we simply multiply device counts by one fixed number, we undercount people at night and distort other hours.

Our method, Stable-Attendance Anchor Calibration (SAAC), borrows an old idea from ecology called capture-recapture. Suppose you want to know how many deer live on a mountain. You mark 10 deer and release them. Later, if marked deer make up about 10% of the deer you see, there are about 100 deer. You learn the size of the population by learning how well you observe it.

Our version uses places where we already know how many people are present: high schools. Enrollment is known, and students attend at regular hours on school days. Comparing this known attendance with the device events recorded at the schools tells us how much the mobility data under-record people, and how that changes by hour. With these anchors in hand, we start from the residential population from the American Community Survey. Then, hour by hour, we add the people arriving in each neighborhood and subtract the people leaving, using the calibrated mobility flows. A fast approximate algorithm makes this possible for about 220,000 Census block groups and all 8,760 hours of 2022. We also checked the estimates against reported visitor counts at well-known events and places, and they track those numbers closely.

![The interactive U.S. hourly population map, showing hourly population in Manhattan in 3D and a month of hourly totals with clear daily cycles](media/post/hourly-population-crime/hourly-population-map.webp)

## Open for anyone to use

The estimates are free to download on [Hugging Face](https://huggingface.co/datasets/gladcolor/hourly_population_US), and the [interactive map](https://gladcolor.github.io/hourly_population/) lets anyone pick neighborhoods and play the hours. Because the data use standard Census block groups, students and researchers can join them with their own incident records without asking us first. This open design is what makes a course like Dr. Datta's possible. Beyond crime, the same data can support studies of traffic safety, emergency medical demand, crowd safety, environmental exposure, and public health.

Thank you, Dr. Datta, for reading our work closely and sharing it with your students. We look forward to seeing what the students find, and we welcome more tests of the data in other cities and fields. Many thanks also to the research team: Zhenlong Li, Manzhu Yu, Xiao Huang, Shiyan Zhang, and Shan Qiao. More about the project is on the [hourly population project page](../../project/hourly-population/).
