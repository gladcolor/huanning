---
title: "Y-finder: A Conversational Guide to Geospatial Data"
date: 2026-12-07T11:00:00-05:00
area: GeoAI, data discovery, AI agents
summary: "Describe a research question in plain words. Y-finder maps the factors behind it, agrees on a study scope with you, searches about 1.4 million public datasets, and labels how well each one fits."
image: media/projects/y-finder/cover.webp
tags:
- GeoAI
- Data Discovery
- AI Agents
- Geospatial Data
---

Finding the right data is often the hardest first step of a study. A question such as "How does extreme heat affect Arizona?" needs temperature, health records, demographics, and housing data, and these sit in dozens of portals, each with its own search box, file format, and fine print. Researchers and students can spend weeks on this before any analysis begins.

**Y-finder** is a conversational guide to geospatial data. You describe a research question in plain words. Y-finder maps the factors behind it, agrees on a study scope with you, finds datasets, tools, and methods, and labels how well each dataset fits that scope. It is free to use: **[researcharchitect.ai/y](https://researcharchitect.ai/y)**. Start with one of the recorded demo cases, or ask your own question.

## Who it is for

- **Researchers and students without a geospatial background.** You do not need to know which agency publishes which data, what a map service is, or what "spatial resolution" means. Y-finder asks plain questions, explains each choice, and shows every dataset on a map so you can see what it covers.
- **Geospatial professionals.** Y-finder searches far more catalogs than one person can check, draws map services and data files directly, opens the same layers in a full GIS, and exports access notes and a starter Python notebook, so a data search that took days can start in minutes.

## Features

- **Tri-projection.** Following [Research Architect](../research-architect/), each consult moves from the real world to an influence graph, then to a study scope, then to the data. The graph shows the outcome and the factors that drive, mediate, or confound it. The scope sets the place, years, level of detail, and unit of analysis; assumed values are marked and can be edited.
- **About 1.4 million datasets.** Records collected from ArcGIS Hub and ArcGIS Online, 54 university map libraries, NASA Earthdata, the Humanitarian Data Exchange, STAC catalogs, open data portals, and more, updated every night. Live searches of data repositories add newer records.
- **Semantic search.** Y-finder searches by meaning as well as by keywords, so "urban heat islands" also finds land surface temperature, even when the words differ.
- **Web search.** One web search, run on a low-cost model, looks for sources the catalogs lack. Dead links are dropped, and a web lead is marked as such.
- **Question refinement.** A rough question can be sharpened before or after the data search: narrower, broader, more measurable, or reshaped as a study design or a case study. Each version is checked against the catalog and labelled Ready, Partial, or Gaps.
- **Similar studies.** On request, Y-finder finds published studies close to your question, from OpenAlex and the web, and reads from each abstract which data it used, at which unit, place, and years. The data used most often come with a button to find them in Y-finder. Links and citation details come from the records, never from the AI model.
- **Honest fit labels.** Rules, not the AI model, check every dataset against the scope for area, time, detail, and access, with plain reasons. Every recommendation must come from a search result in the same conversation; anything else is marked "Not verified".
- **Map previews and insights.** Every recommended dataset is previewed on the map or as a table. While you look, Y-finder explores the previews and reports findings computed by code, such as where values cluster and how two factors in the graph move together.
- **Paid and licensed data on request.** Open data come first. When a licensed dataset measures a core factor more directly, it is offered beside the open one, and a wider search for paid data runs only when you ask.
- **Built for GIS work.** Map buttons draw ArcGIS services, WMS, WFS, OGC API Features, NASA imagery by date, GeoJSON, shapefiles, and CSV files. Layers can be restyled and opened, in the same style, in GeoLibre for full GIS work. Access handbooks give the endpoint, a Python example, and common pitfalls for each source.
- **Share without an account.** Save a project to a small file or a share link, print a data guide, and export the datasets (CSV), studies (RIS), a starter notebook, or the graph. No data files are stored, and each answer shows its time and cost, usually a few cents.

## Case 1: How does extreme heat affect Arizona?

A public health student (a fictional user in the demo) starts with a broad question. Y-finder draws an influence graph with eight factors leading to heat-related illness and deaths: neighborhood heat, built surfaces and vegetation, the people who live there, housing and cooling access, unsheltered homelessness, age and health conditions, and outdoor work. It then asks which impact matters most.

![Y-finder's Frame tab for extreme heat in Arizona: an influence graph of eight factors leading to heat-related illness and deaths, next to a map of daily maximum temperature by county](media/projects/y-finder/arizona-heat-graph.webp)

*The influence graph for extreme heat in Arizona, with July 2023 daily maximum temperature by county on the map.*

She narrows the question to heat-related illness and deaths in Maricopa County: which neighborhoods are hottest, and who lives there? Y-finder sets the scope to census tracts from 2020 to 2023 and finds eight datasets, including heat-related deaths by census tract from Mesa's open data, Maricopa County's surface temperature and heat vulnerability layers on ArcGIS Hub, the American Community Survey, and the CDC/ATSDR Social Vulnerability Index. The rules flag NOAA's daily climate grid and the CDC Heat and Health Tracker as poor fits, because they report by county and are too coarse for tracts. The answer also warns that surface temperature is not air temperature.

![Y-finder's Data tab for the Maricopa County heat question: eight datasets with green, orange, and red fit marks for area, time, and detail, and their access labels](media/projects/y-finder/arizona-heat-data.webp)

*Eight datasets checked against the scope. Green, orange, and red marks show the fit for area, time, and detail.*

## Case 2: Do daily mobility routines relate to health?

An epidemiology student asks a question that names no place. Y-finder starts with the whole United States, offers narrower choices, and settles on counties from 2019 to 2022. The graph links time away from home, physical activity, social interaction, the built environment, and the COVID-19 pandemic to obesity, diabetes, and depression.

The open data include CDC PLACES health estimates by county, CDC data on nutrition and physical activity, the EPA Walkability Index, the Bureau of Transportation Statistics' daily mobility counts, and open time-at-home measures that end in April 2021. Because the open mobility data stop early, Y-finder offers a licensed source beside them: Advan's foot traffic data through Dewey, which Yale subscribes to.

![Y-finder's Data tab for the mobility and health question: twelve datasets labelled Open, Request, or Yale access, and county health estimates mapped across the United States](media/projects/y-finder/mobility-health-data.webp)

*Twelve datasets for mobility and health, each labelled Open, Request, or Yale access.*

The student then asks for a paid data search. It adds Medicare chronic-condition files, which researchers can request from CMS, and reports that no licensed measure of time away from home for 2022 could be confirmed. Y-finder also reminds the user that county patterns do not describe individual behavior.

![The paid data search in Y-finder: open data stay the first choice, Medicare condition files are added by request, and Advan's licensed visit data are noted as a good fit but not a measure of total time away](media/projects/y-finder/mobility-health-paid.webp)

*A paid data search started by the user. Open data stay the first choice where they fit.*

## Try it

Y-finder is free at **[researcharchitect.ai/y](https://researcharchitect.ai/y)**, with 54 recorded demo cases to start from. It extends [LLM-Find](../llm-find/), our geospatial data retrieval agent, and uses the influence graph of [Research Architect](../research-architect/). It is an open research prototype, not an official service of any institution.
