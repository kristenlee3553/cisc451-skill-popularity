# What Makes an AI Agent Skill Popular? A Study of Agent Skill Reuse and Adoption

This repository contains the replication package for the CISC 451/839 final project, **“What Makes an AI Agent Skill Popular? A Study of Agent Skill Reuse and Adoption.”**

The project investigates which characteristics are associated with the reuse and popularity of AI agent skills. It examines skill characteristics using GitHub data and compares two measures of popularity: cross-repository reuse on GitHub and installation counts from the skills.sh registry.

## Research Questions

The project addresses two research questions:

- **RQ1:** What characteristics are associated with cross-repository reuse of AI agent skills on GitHub?
- **RQ2:** To what extent are characteristics associated with skill popularity consistent across GitHub reuse and skills.sh installations?

RQ1 examines structural, metadata, supporting-resource, and semantic characteristics associated with whether a skill appears in multiple GitHub repositories.

RQ2 compares associations between skill characteristics and two popularity measures: GitHub repository reuse and skills.sh installation counts.

## Repository Structure

```text
cisc451-skill-popularity/
├── notebooks/
│   ├── CISC451_SKILLS_POPULARITY_PROCESSED.ipynb
│   └── CISC451_SKILLS_POPULARITY_FULL_PIPELINE.ipynb
├── data/
│   ├── rq1_full_analysis.csv
│   ├── rq1_semantic_sample.csv
│   ├── rq2_paired_analysis.csv
│   ├── rq2_high_similarity.csv
│   ├── rq2_model_data.csv
│   └── README.md
└── README.md
```

## Notebooks

Both notebooks are designed to run in **Google Colab**. They provide two different ways to reproduce the project analyses.

### 1. Processed Data Notebook

**File:** `notebooks/CISC451_SKILLS_POPULARITY_PROCESSED.ipynb`

This notebook uses the processed CSV datasets already included in this repository. It does not repeat the original data extraction, preprocessing, or semantic classification steps.

The notebook automatically clones this GitHub repository and loads the five processed datasets from the `data/` directory.

**How to run:**

1. Open the notebook in Google Colab.
2. Select **Runtime → Run all**.
3. Allow the notebook to clone the repository and load the processed datasets.
4. The notebook will execute the RQ1 and RQ2 analyses.

This is the recommended notebook for quickly reproducing the main results reported in the project.

### 2. Full Pipeline Notebook

**File:** `notebooks/CISC451_SKILLS_POPULARITY_FULL_PIPELINE.ipynb`

This notebook contains the complete data preparation and analysis workflow. Unlike the processed-data notebook, it starts with the original dataset archives and performs the preprocessing steps before conducting the analyses.

The workflow includes:

- Extracting the original RQ1 and RQ2 dataset archives.
- Loading the RQ1 SQLite database and RQ2 JSONL and CSV files.
- Preparing the RQ1 analysis dataset.
- Selecting and classifying a semantic sample of skills using the Qwen3-4B language model.
- Applying manual corrections to semantic classifications.
- Preparing the RQ2 matched dataset.
- Running the descriptive, statistical, regression, and robustness analyses.

**How to run:**

1. Open the notebook in Google Colab.
2. Mount Google Drive in the Colab session.
3. Download or obtain the original RQ1 and RQ2 dataset archives from their respective sources.
4. Upload the archives to Google Drive.
5. Locate the **Modify path variables** section near the beginning of the notebook.
6. Update `zip_path`, `rq2_zip_path`, and `results_path` to match the locations in your Google Drive.
7. Select a GPU runtime for the Qwen3-4B semantic classification step.
8. Run the notebook cells from top to bottom.

The full-pipeline notebook requires the original dataset archives, additional storage, and more computational resources than the processed-data notebook. The semantic classification step uses Qwen3-4B through Hugging Face Transformers.

This notebook is intended to document and reproduce the complete data preparation process, including the generation of the processed datasets.

## Processed Datasets

The `data/` directory contains five CSV files used by the processed-data notebook.

| File | Description |
|---|---|
| `rq1_full_analysis.csv` | Full RQ1 analysis dataset containing skill characteristics and cross-repository reuse measures. |
| `rq1_semantic_sample.csv` | RQ1 semantic-analysis sample containing topic, role, and function classifications. |
| `rq2_paired_analysis.csv` | Processed matched data used for the RQ2 paired analysis. |
| `rq2_high_similarity.csv` | RQ2 subset restricted to high-similarity matches (similarity ≥ 0.95), used for robustness analysis. |
| `rq2_model_data.csv` | Prepared RQ2 modeling dataset containing outcome and predictor variables used in the regression analyses. |

These processed datasets allow the main analyses to be reproduced without repeating the original data collection and preprocessing workflow.

## Data Sources and Attribution

The project uses the following external datasets and research materials.

**RQ1 – GitSkills dataset**

- Full dataset: [GitSkills on Zenodo](https://zenodo.org/records/21875637)
- Sample dataset: [GitSkills sample on GitHub](https://github.com/giuseppedestefanis/gitskills-sample)

The repository distributes processed analysis-ready RQ1 files rather than the original raw dataset.

**RQ2 – Registry-to-Repository replication package**

- Source paper: [From Registry to Repository: How AI Agent Skills Are Written, Adapted, and Maintained](https://arxiv.org/pdf/2607.00911)
- Replication package: [Zenodo record, version 4](https://zenodo.org/records/24095320)
- DOI: [10.5281/zenodo.24095320](https://doi.org/10.5281/zenodo.24095320)

The RQ2 source package is distributed under the Creative Commons Attribution 4.0 International (CC BY 4.0) license. Refer to the original record for its licensing and attribution requirements.

## Author

**Kristen Lee**  
CISC 451 – Final Project  
Queen's University  
Fall 2026
