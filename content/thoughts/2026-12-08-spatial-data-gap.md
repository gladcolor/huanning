---
title: "The Spatial Data Gap in Current AI Systems"
date: '2026-12-08T20:30:00-05:00'
summary: "Large language models work well with language, and GIScience researchers are trying to carry that success into geospatial analysis. No single representation has yet been shown to work across all spatial data forms. A more practical path is to build intermediate layers, such as geovisualization and graphs, with natural language as the coordinating interface."
---

*This is the raw paragraph I drafted for one section of a multi-author vision paper on GeoAI and autonomous spatial analysis, now in preparation. It contains only my own text; the final section, written with co-authors, may differ.*

Large language models have proven effective at processing and generating natural language, which carries much of human knowledge and reasoning. GIScience researchers are now trying to transfer this success reliably to geospatial analysis and geographic systems.

## No single representation fits all spatial data

A central gap is that no geographic representation has yet been shown to work reliably across all major spatial data forms and settings:

- Rasters store values on grids.
- Vectors describe features through geometry and, when present, the connections among features.
- Point clouds and 3D models represent surfaces and volumes.
- Trajectories and time series record change.

Across all these forms, analysts must account for scale, uncertainty, and relationships among observations across space and time.

AlphaEarth Foundations shows that a compact representation learned from several Earth observation sources can support many mapping tasks ([Brown et al., 2025](https://doi.org/10.48550/arXiv.2507.22291)). This is important progress. However, the representation has not been shown to cover parcel boundaries, transport networks, movement records, 3D scenes, local knowledge about place, or coupled human and environmental processes. Research on GeoAI foundation models also finds it difficult to combine data types and to transfer models across scales and places ([Mai et al., 2024](https://doi.org/10.1145/3653070)). Evaluations of representative language models show that they handle geometry and spatial relations inconsistently ([Ji et al., 2025](https://doi.org/10.1080/13658816.2025.2511227)).

## Intermediate layers: a more practical path

Whether GIScience needs a single universal representation remains an open question, and searching exhaustively for one would be very costly. A more practical path is to develop intermediate layers that connect people, AI agents, data, and analytical tools:

- **Geovisualization** makes spatial patterns and uncertainty easier for people to inspect.
- **Graphs** organize geographic entities, relationships, evidence, scope, and data origins in forms that both people and agents can query.

Rather than forcing every type of geographic information into one encoding, these layers keep the structure of each data form while offering shared ways to access, compare, and validate information. Natural language can then serve as the coordinating interface to spatial data, tools, and knowledge, rather than replacing geographic representation and validation.

One example of such a graph layer is described in [Spatial Knowledge Stores as Infrastructure](../2026-12-08-spatial-knowledge-infrastructure/). For an earlier take on what a large spatial model could be, see [Building Large Spatial Models](../2025-04-01-building-large-spatial-models/).

My other raw paragraphs for the same paper: [Spatial Knowledge Stores as Infrastructure](../2026-12-08-spatial-knowledge-infrastructure/), [Human Oversight as a Future Professional Role](../2026-12-08-human-oversight-role/), and [World Modeling: A Strategic Opportunity for Geography](../2026-12-08-world-modeling-geography/).

## References

Brown, C. F., Kazmierski, M. R., Pasquarella, V. J., Rucklidge, W. J., Samsikova, M., Zhang, C., Shelhamer, E., Lahera, E., Wiles, O., Ilyushchenko, S., Gorelick, N., Zhang, L. L., Alj, S., Schechter, E., Askay, S., Guinan, O., Moore, R., Boukouvalas, A., & Kohli, P. (2025). AlphaEarth Foundations: An embedding field model for accurate and efficient global mapping from sparse label data [Preprint]. arXiv. <https://doi.org/10.48550/arXiv.2507.22291>

Ji, Y., Gao, S., Nie, Y., Majić, I., & Janowicz, K. (2025). Foundation models for geospatial reasoning: Assessing the capabilities of large language models in understanding geometries and topological spatial relations. *International Journal of Geographical Information Science*, 39(9), 1866-1903. <https://doi.org/10.1080/13658816.2025.2511227>

Mai, G., Huang, W., Sun, J., Song, S., Mishra, D., Liu, N., Gao, S., Liu, T., Cong, G., Hu, Y., Cundy, C., Li, Z., Zhu, R., & Lao, N. (2024). On the opportunities and challenges of foundation models for GeoAI (Vision paper). *ACM Transactions on Spatial Algorithms and Systems*, 10(2), 11, 1-46. <https://doi.org/10.1145/3653070>
