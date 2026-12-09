---
title: "Spatial Knowledge Stores as Infrastructure"
date: '2026-12-08T20:00:00-05:00'
summary: "AI agent swarms will soon produce and use much of our scientific knowledge. Spatial data infrastructures organize data; we also need infrastructure for spatial knowledge itself. We propose a fractal research graph built from small, reviewable research cells, with human gating and spatially aware governance."
---

*This is a raw section I drafted for a multi-author vision paper on GeoAI and autonomous spatial analysis, now in preparation. The final paper may differ.*

Spatial data infrastructures have long organized how we discover, access, and reuse geospatial data and services. Recent proposals for spatial knowledge infrastructure go further. They aim to make data, analytics, and contextual knowledge directly usable by both people and machines ([Ivánová et al., 2020](https://doi.org/10.1111/tgis.12656)).

## From single agents to agent swarms

In the coming decade, we expect research AI agents to become common. They will scale up into agent swarms. Each swarm is a group of agents working toward a common goal, and many swarms will work together on larger goals. Swarms will run for a long time and explore most of the possible solutions to a scientific question. They may become the main workforce of research, both producing new knowledge and using existing knowledge.

This shift calls for a new type of infrastructure. Its main users and contributors will be agent swarms, but it is not only for them: people still need to hold the gate. Infrastructure exists to ease people's daily hardships, so the way spatial knowledge is verified and applied must stay tied to society and the physical world.

## A fractal research graph

We therefore propose a [fractal research graph](../../project/fractal-research-graph/) as shared infrastructure for building spatial knowledge over time ([Ning & Huang, 2026](https://doi.org/10.2139/ssrn.7380678)). "Fractal" here describes the organization, not strict mathematics: the same research structure repeats at every scale. A broad program unfolds into questions. Questions unfold into claims, variables, places, datasets, methods, tests, and limitations. Any of these can be opened into a finer graph. Whether to unfold a part into a finer graph, or fold it back, can depend on the magnitude of the influence, for example, the energy level involved in the research question.

This knowledge layer would complement existing spatial data infrastructures, not replace them. It links their data and services to the reasoning through which those resources become scientific knowledge.

## Research cells: the lasting unit

The lasting unit of this infrastructure is a small research cell that a person or an agent can review. Each cell centers on one claim, question, test, or operation. It carries its spatial and temporal scope: where, when, for whom, at what scale, and at what resolution it applies. It also carries its links to other cells, supporting and conflicting evidence, data and methods, provenance, uncertainty, review status, history, and next actions.

Agents are temporary workers; the graph is the lasting research memory. The workflow resembles code version control such as Git:

1. During a bounded research episode, agents check out the relevant part of the graph.
2. They retrieve and compare literature or data, propose connections, run analyses, and submit their changes cell by cell.
3. Changes enter the graph only after checks for evidence, scope, duplication, and contradiction. Both people and AI agents can serve as inspectors.
4. Rejected or set-aside attempts stay visible, so later workers do not repeat them.

Results still need verification and quality control. The reputation and experience of the participants can be an important factor in judging how reliable a scientific claim is.

In this sense, the infrastructure is like an interconnected GitHub or Wikipedia for spatial knowledge. A graph is a natural form for spatial knowledge, because the real world is a system of interacting parts.

## An example: mosquito larval habitat

Our earlier autonomous GIS research showed that reusable handbooks, one for each data source, make varied geospatial data services readable for agents ([Ning et al., 2025](https://doi.org/10.1080/17538947.2025.2458688)). A fractal research graph extends this idea from data access to inquiry itself.

Take a candidate relation such as "dry-season water storage increases mosquito larval habitat." The graph would not store it as a fact without context. It would record:

- the place, season, species, habitat type, measured outcome, and type of relation;
- the supporting and conflicting studies;
- the missing observations and unsuccessful tests;
- the conditions under which the claim should be reopened.

![A research graph of environmental effects on mosquito larval productivity, built from 14,000 mosquito-related papers, with the evidence summary for one factor](media/projects/fractal-research-graph/grounded-research-graph.webp)

*A research graph of environmental effects on mosquito larval productivity, built from 14,000 mosquito-related papers. [Open the interactive graph](https://gladcolor.github.io/Ethiopia_larva/lore_reports/dry_season_anopheles_stephensi_larval_productivity_factors.html).*

This is also where human-AI symbiosis becomes concrete ([Horvatić & Lipic, 2021](https://doi.org/10.3390/e23030332)). Agents bring breadth, speed, persistent search, and computation. People bring the choice of problems that matter, local and tacit knowledge, judgment of scope, interpretation, ethics, and responsibility. The shared graph gives both kinds of expertise one common object to inspect, challenge, and improve.

## Infrastructure needs governance

Treating such graphs as infrastructure has institutional consequences. They should not be private memory tied to one model, lab, or vendor. They should be federated, interoperable resources with stable identifiers, shared schemas, machine-readable interfaces, version histories, attribution, and links to the underlying data and computations.

Their governance must also be spatially aware:

- Access controls may be needed for sensitive locations and populations.
- Affected communities must be able to challenge how their places and relationships are represented.
- Review queues should send consequential or weakly supported cells to qualified people.

We therefore need collective investment not only in storage and computing, but also in curation, standards, long-term stewardship, privacy, credit, dispute resolution, and upkeep against duplicate, outdated, or overgeneralized knowledge.

A structured graph does not make a claim true, and a quality gate does not replace scientific judgment. The value of the infrastructure is that it makes the state of knowledge easier to audit and revise, including its boundaries, conflicts, failures, and possible next directions. Its success should not be judged by how many agents it coordinates or how much content they produce. It should be judged by whether people and later agents can reuse earlier work without silently losing its spatial context, evidence, or uncertainty.

Related thoughts: [What Would Science Look Like with 100,000 AI Agents?](../2026-11-02-science-with-100000-ai-agents/) and [Autonomous GIS as infrastructure?](../2025-04-13-gis-infrastructure/)

My other raw paragraphs for the same paper: [The Spatial Data Gap in Current AI Systems](../2026-12-08-spatial-data-gap/), [Human Oversight as a Future Professional Role](../2026-12-08-human-oversight-role/), and [World Modeling: A Strategic Opportunity for Geography](../2026-12-08-world-modeling-geography/).

## References

Horvatić, D., & Lipic, T. (2021). Human-centric AI: The symbiosis of human and artificial intelligence. *Entropy*, 23(3), 332. <https://doi.org/10.3390/e23030332>

Ivánová, I., Siao Him Fa, J., McMeekin, D. A., Arnold, L. M., Deakin, R., & Wilson, M. (2020). From spatial data to spatial knowledge infrastructure: A proposed architecture. *Transactions in GIS*, 24(6), 1526-1558. <https://doi.org/10.1111/tgis.12656>

Ning, H., & Huang, X. (2026). Agent-Hive: A fractal research graph architecture for long-running scientific agent swarms. SSRN. <https://doi.org/10.2139/ssrn.7380678>

Ning, H., Li, Z., Akinboyewa, T., & Lessani, M. N. (2025). An autonomous GIS agent framework for geospatial data retrieval. *International Journal of Digital Earth*, 18(1), 2458688. <https://doi.org/10.1080/17538947.2025.2458688>
