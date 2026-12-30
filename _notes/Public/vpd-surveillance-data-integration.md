---
title: Data Integration of 35 Years of VPD Surveillance
category: project
format: notes
feed: show
date: 2026-05-01
---
<!-- markdownlint-disable MD033 MD059 -->

For our UBC Master of Data Science capstone, we worked with the Vaccine Evaluation Centre at BC Children’s Hospital Research Institute to bring together 35 years of surveillance data on paediatric hospitalizations for vaccine-preventable diseases (VPDs). Records from different years used different field names, formats, and codes, which made it difficult to compare trends over time.

<p align="center">
      <img src="../../assets/img/thumbnails/vpd-harmonization-workflow.svg" width="100%" alt="Workflow from three source exports through R harmonization and validation to datasets and a Shiny dashboard">
      <em>Figure 1: From source exports to harmonized datasets and a dashboard</em>
</p>

The project delivered:

- **Data integration**: Our R pipelines standardized 15,017 hospitalization records from Access, Dacima, and REDCap exports into three analysis-ready datasets.
- **Data validation**: We checked for missing identifiers and duplicate records, documented field mappings, and logged discrepancies against the partner’s reference extract for review.
- **Interactive dashboard**: We built an R Shiny dashboard to help researchers explore hospitalization trends across years and diseases. The public demo uses simulated data.

I contributed to field mapping and data validation and independently built the R Shiny dashboard. I designed separate public and internal builds to balance scientific accuracy, readability, and patient privacy.

Click [here](https://yhouyang02.shinyapps.io/vpd-dashboard-demo/) to open the simulated-data demo, or read the [final report](https://www.yhouyang.me/vec-impact-data-integration/report/) for the full methodology.

<u>Technologies</u>: Quarto • R • REDCap • Shiny
