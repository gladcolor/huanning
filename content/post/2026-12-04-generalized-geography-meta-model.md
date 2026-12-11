---
title: "A Meta-Model for Scientific Inquiry in the AI Agent Era"
date: '2026-12-04T16:00:00-05:00'
summary: "A short introduction to the core idea and concepts of Generalized Geography (广义地理学): moving things, Influence and Entity, Trigger-Response, Agent, and the fractality that lets the same concepts apply across scales. We propose it as a shared thinking framework for people and AI agent swarms that build scientific models."
tags:
- Generalized Geography
- Autonomous GIS
- AI for Science
---

## Why a meta-model?

We expect more and more research to be done by coordinated swarms of AI agents. Agents can already search the literature, write code, and run models. The harder step is deciding **what** to model: which parts of the world matter, how they interact, and which observations are relevant. When many agents from different disciplines work on one question, they also need to explain these decisions to each other and to people.

A scientific model abstracts a phenomenon. A **meta-model** abstracts how scientific models are conceived and examined. Generalized Geography (广义地理学) is our proposal for such a meta-model for [Autonomous GIS](../agenda-towards-autonomous-gis/): a lightweight thinking framework shared by people and AI agents. It does not replace hydrology models, neural networks, or any other method, and it does not ask everyone to use the same one. It helps them talk about what their models represent, what they leave out, and how the models fit together.

## The starting intuition: moving things

Much of what happens in the world involves moving things. Water flows through a watershed, people and goods move through a city, energy and nutrients pass through an ecosystem, and money and information circulate through an economy. At smaller scales, molecules move inside cells, and electric charges move through the circuits that run a computer program.

These systems differ greatly, but they can be seen from one perspective: things move, interact, transform, and become organized under certain conditions and constraints. We use "moving things" as a metaphor that asks three questions: what changes, what drives or constrains the change, and what configuration emerges. It does not make a flood, a payment, and a social rule physically the same.

## Influence and Entity

From this intuition come two core concepts. **Influence** is what moves or changes things: a specified relationship, interaction, or process through which conditions, states, or behavior may change. **Entity** is what is moved or changed. More precisely, an Entity is a recognizable pattern of interacting Influences within a chosen observation window in space and time. A water container, a traffic jam, a household, and an organization can each be treated as an Entity when that helps the question at hand.

![Entity as a recognizable influence pattern: in a field of influence arrows, a dashed ellipse marks where the arrows change direction and color around an observed pattern labeled Entity](media/post/generalized-geography-meta-model/entity-influence-pattern.webp)

*An Entity as a recognizable influence pattern. The arrows are a visual metaphor, not physical forces, and the dashed ellipse marks an analytical extent, not a material boundary.*

Entities are not passive. They emerge from Influences, and they can in turn exert, pass on, redirect, or block other Influences. A few related concepts complete the vocabulary: **Configuration** (the state, location, connections, and constraints of Entities and Influences), **Mechanism** (how an Influence works), **Agent** (an Entity capable of selectively organizing and utilizing Influences to pursue its goals), **Resource** (something an Agent can utilize to pursue its goals), and **Space and Time** (the context for reach, sequence, and delay). Calling a relationship an Influence does not make it causal; a model still has to separate hypothesized relationships from those supported by evidence.

## Fractality: one arrow, many scales

Whether something is an Influence or an Entity depends on the scale of the question. A city can be one Entity when we study links among cities, and many neighborhoods, roads, households, and institutions when local processes matter. In the same way, one Influence at a coarse scale may contain many interacting Influences and Entities at finer scales.

We call this the **fractality** of Generalized Geography: an Entity or Influence at one level of abstraction can be further examined in terms of interacting Entities and Influences at finer levels. Conversely, finer-scale interactions may be abstracted into broader Entities or Influences. The same conceptual framework can thus be applied again and again across spatial and temporal scales. Fractality here refers to the recurring applicability of the framework, not to mathematical self-similarity of the phenomena themselves.

![Fractality of Generalized Geography: a coarse-scale Entity in an influence field; one arrow is magnified into a finer field with multiple Influences and an Entity, and one arrow of that is magnified again into two more Entities](media/post/generalized-geography-meta-model/multiscale-influences-entities.webp)

*Fractality of Generalized Geography. One arrow at a coarse scale can open into multiple Influences and Entities at finer scales. The same conceptual framework applies at each level, while the observed configurations may differ.*

Take rainfall and mosquitoes. At one scale, rainfall is simply a predictor of mosquito abundance. At a finer scale, the link runs through water collecting and staying in containers, larvae developing, and local conditions. Moving between broader contexts and finer mechanisms in this way is what we call **fractal reasoning**, enabled by the fractality of Generalized Geography. The research question guides the choice of scale, level of abstraction, and which underlying processes warrant further investigation. The point is not to model everything, but to make the choice of abstraction visible and to notice when a simple relationship needs a closer look.

## Small triggers, large responses

Influences can also change the conditions under which other Influences work. We call this pattern **Trigger-Response**. A railway switch is a good example. Moving the switch before a train arrives decides which track the train follows. The switch does not supply the energy that moves the train; it changes the path of a flow that already exists. Without an approaching train, the same action does almost nothing.

![The Trigger-Response construct: a channel organizes pre-existing Influences into a Potential Influence; a pivoted deflector, the Trigger-Response Structure, is turned by a small Trigger Influence and sends the flow off as a reorganized influence, the Response](media/post/generalized-geography-meta-model/trigger-response.webp)

*Trigger-Response. A Trigger-Response Structure organizes pre-existing Influences; a small Trigger Influence changes the local configuration and reorganizes them into a response. The channel and deflector are metaphors.*

The same pattern appears in many places: a small computer steering a vehicle that weighs several tons, an opened reservoir gate, a short emergency order that mobilizes a prepared organization, or a failed software component that disrupts many services. In each case, the importance of an Influence depends less on its own size than on the structure through which it can redirect others. Telling apart Influences that change a state directly from those that change the conditions for other processes may help people and agents reason about intervention and control.

My work shares a goal with [Lightcone Research](https://bids.berkeley.edu/programs-initiatives/lightcone-research) at the Berkeley Institute for Data Science and CNRS: re-engineering scientific inquiry for an era when AI agents do much of the analysis. Lightcone builds open tools that keep a structured, inspectable record of the decisions, inputs, evidence, and provenance behind each AI-assisted analysis, a record that lives between the code and the paper. The Fractal Research Graph takes a similar step: it breaks research into small, reviewable research cells that record their scope, evidence, uncertainty, and provenance, so that people and agents can check and build on each other's work. Both treat a structured record, not only the paper, as a unit of science. Generalized Geography adds the modeling side: shared concepts for deciding what a model should represent in the first place.

## Related posts and work

- [Introducing Generalized Geography](../../thoughts/2026-11-03-generalized-geography/): my first post on the idea, with a broader vocabulary and the Research Graph and World Graph.
- [Influence Triad: How Could We See the World with AI?](../../thoughts/2026-11-26-influence-triad/): how the idea grew from the Zeroth Law and the computational worldspace, and how it fits with Research Architect and the Fractal Research Graph.
- [The Zeroth Law of Geography and Geospatial Modeling](../../thoughts/2025-03-19-zeroth-law/): the seed of the influence idea.
- [Research Architect](../../project/research-architect/): its tri-projection relates an influence graph, a research scope, and the available data.
- [Fractal Research Graph](../../project/fractal-research-graph/) (Agent-Hive): a shared research memory for agent swarms. Generalized Geography reasons about phenomena; the graph organizes the inquiry.
- [What Would Science Look Like with 100,000 AI Agents?](../../thoughts/2026-11-02-science-with-100000-ai-agents/) and [Rethinking GeoAI: No AI? No Geo!](../../thoughts/2026-10-30-no-ai-no-geo/)
- [The story behind Autonomous GIS](../2025-03-29-story-of-autonomous-gis/)


