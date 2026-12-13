# Processed Replication Datasets

This folder contains processed datasets used in the CISC 451/839
final project, "What Makes an AI Agent Skill Popular? A Study
of Agent Skill Reuse and Adoption."

## RQ1 datasets

- rq1_full_analysis.csv:
  One record per distinct skill content hash, with measured
  characteristics and cross-repository reuse outcomes.

- rq1_semantic_sample.csv:
  Semantic classification sample containing topic, role,
  function, reuse outcomes, and relevant skill characteristics.
  Raw skill contents and classification text are excluded.

## RQ2 datasets

- rq2_paired_analysis.csv:
  Registry-level dataset aggregating matched GitHub skill paths
  by registry owner, repository, and skill ID. Includes GitHub
  repository reuse and installation outcomes.

- rq2_high_similarity.csv:
  Registry-level dataset restricted to matches with similarity
  scores of at least 0.95.

- rq2_model_data.csv:
  Complete-case dataset used in the primary paired regression
  analysis, including transformed predictors and outcomes.

## Original data sources

RQ1 GitSkills sample:
https://github.com/giuseppedestefanis/gitskills-sample

RQ2 replication package:
https://zenodo.org/records/24095320

The original RQ1 raw dataset is not redistributed here.
The processed analysis datasets are provided for reproducing
the reported analyses.

The RQ2 source package is distributed under its stated
CC BY 4.0 license. Refer to the source record for attribution
and licensing details.

## Reproduction

Run the project notebook in Google Colab, following its setup
instructions. The processed CSV files contain the analysis
datasets used for the main statistical analyses.