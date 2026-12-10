---
search: true
layout: page
title: Modeling in practice
permalink: /operational-modeling/
description: My contributions to infectious disease scenario projections, vaccination studies and the software used to run them.
nav: true
nav_order: 3
last_modified_at: 2026-12-10
---

## Scenario Modeling Hubs

Scenario Modeling Hubs combine submissions from multiple teams into ensemble analyses. The [CDC Center for Forecasting and Outbreak Analytics](https://www.cdc.gov/cfa-behind-the-model/php/data-research/scenario-modeling/index.html) uses Hub results for planning, preparedness, and policy analysis. Earlier COVID-19 Hub rounds informed ACIP vaccination deliberations, including recommendations on bivalent boosters. Those rounds predate my participation; they establish the pathway from Hub ensembles to decisions, not the impact of one of my submissions.

At the Atlantic Coast Center for Infectious Disease Dynamics and Analytics (ACCIDDA), I develop and maintain operational models for the Flu and COVID-19 Scenario Modeling Hubs and contribute to the computational infrastructure that supports multi-round scenario projections.

### Flu Scenario Modeling Hub

Lead model developer for ACCIDDA's influenza scenario projections.

- **2026/27 operational round.** Lead model development and calibration, including checks of inference and predictions, and supervise an undergraduate collaborator on model revisions.
- **2025/26 operational round.** Led revisions to the ACCIDDA flu model.
- **2024/25 operational round.** Initial model development and pipeline integration.

This work also examines which quantities population surveillance can determine
and how assumptions affect the interpretation of scenario projections.

ACCIDDA is one contributing team, not the Hub ensemble. CDC incorporated the 2025/26 Flu Hub results into its [respiratory-season outlook update](https://www.cdc.gov/cfa-qualitative-assessments/php/data-research/season-outlook25-26-dec-update.html), including an ensemble estimate of influenza hospitalizations preventable through vaccination.

<figure>
  <img src="/assets/img/research/operational/flu_scenario_projections.svg" alt="Two panels. Panel a shows projected weekly influenza hospitalizations in the United States over 43 weeks from August 2025 under three vaccination scenarios, with the no-vaccination scenario highest. Panel b shows box plots of season hospitalizations averted relative to no vaccination under usual and low coverage; both are positive, and usual coverage averts more. Details follow." width="720" height="317" loading="lazy">
  <figcaption>ACCIDDA's projections for Round 1 of the 2025–26 Flu Scenario Modeling Hub, plotted from the team's public submission. The round asked how vaccination would affect the coming season under three scenarios: business-as-usual coverage (A), low coverage (B) and a counterfactual with no vaccination (C). (a) Projected weekly influenza hospitalizations in the United States for 43 weeks from 10 August 2025: the median across 600 trajectories per scenario and the 5th to 95th percentile band. (b) Season hospitalizations averted relative to no vaccination, computed for each trajectory, since the hub pairs trajectories across scenarios. The medians are about 127 000 under usual coverage and 96 000 under low coverage; boxes show the interquartile range and whiskers extend to 1.5 times that range. These are one team's projections, conditional on the scenario assumptions. They are not forecasts, not the hub's multi-model ensemble and not an evaluation against the observed season. <a href="/figures/#operational-projections">Summary tables, source and provenance</a>.</figcaption>
</figure>

[Hub repository](https://github.com/midas-network/flu-scenario-modeling-hub) · [Round results and reports](https://scenariomodelinghub.org/)

### COVID-19 Scenario Modeling Hub

Model development, fitting and scenario production for ACCIDDA's COVID-19 projections.

- **2026/27 Round 20.** Led the submission, including model development and calibration, migration to OP System and FlepiMoP2, scenario production and quality checks.
- **2025 health heterogeneities round.** Data cleaning, assimilation, and scenario analysis.

[Hub repository](https://github.com/midas-network/covid19-scenario-modeling-hub)

---

## Other operational work

### Hib vaccination modeling

I provide technical supervision for PhD students implementing an age- and immune-status-structured _Haemophilus influenzae_ type b (Hib) model. The study examines the effects of long-running vaccination programs in a partner-defined population and includes model fitting and policy analysis. Public descriptions remain general until the participating organizations approve more specific attribution.

### Diphtheria outbreak vaccination

I was lead modeler on IVAC's analysis of outbreak-response vaccination strategies, including the interaction between surveillance, immunity and campaign timing. The team compared 84 strategies across multiple countries and district-level risk settings. Shaun Truelove led the study and presented the results to WHO's Strategic Advisory Group of Experts on Immunization (SAGE); the modeling informed SAGE's October 2026 recommendations on diphtheria outbreak-response vaccination. [IVAC describes the analysis and recommendations](https://publichealth.jhu.edu/ivac/2026/ivac-researchers-inform-global-guidance-for-diphtheria-outbreak-prevention). The working model materials remain private.

---

## Infrastructure

This work informs development of [OP System](/projects/op_system/) for model specification, [OP Engine](/projects/op_engine/) for numerical simulation, and [FlepiMoP2](/projects/flepimop2/) for campaign execution. Separate provider packages, with release cycles independent of the cores, connect compatible versions of OP System and OP Engine to FlepiMoP2. Their requirements draw on the infectious disease modeling workflows described above. These operational programs are an important application context; OP System and OP Engine are cross-domain numerical cores.
