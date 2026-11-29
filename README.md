---
editor_options: 
  markdown: 
    wrap: 72
---

# Project Contributors

## Project Summary

This project analyses the METABRIC breast cancer cohort, which contains
clinical, pathological and molecular data for 2,509 patients, including
PAM50 subtype, ER/PR/HER2 status, tumour size and grade, treatments and
survival outcomes. We investigate [your question, e.g. how molecular
subtype relates to survival and relapse].

The raw data is loaded, cleaned (inconsistent labels, missing values and
non-informative records), augmented with derived variables, described
and analysed using [e.g. Kaplan-Meier curves / PCA / linear regression].
The full workflow runs end-to-end from `R/00_all.qmd` and follows the
tidyverse-based project structure from the course.

## Presentation

<https://raw.githack.com/rforbiodatascience26/group_11_project/main/doc/presentation.html>

## Data Retrieval

The data is not stored in this repository. It is the METABRIC breast
cancer clinical dataset (2,509 patients, 34 variables), downloaded from
Kaggle.

1.  Go to [Kaggle dataset URL] (a free Kaggle account is required)
2.  Click Download and unzip the file
3.  Rename the file to `Breast_Cancer_METABRIC.csv`
4.  Place it in `data/_raw/` in the project root (create the folder if
    it does not exist)

Original source: METABRIC (Curtis et al. 2012; Pereira et al. 2016),
distributed via cBioPortal.

## How To Run

## Declaration of AI Use

**Tools:** Claude (Sonnet 5.5), Gemini (Gemini 4 Hydrogen) and ChatGPT
(GPT-5.6 Luna), via their web chat interfaces. Members used different
combinations, and versions may have varied between members and sessions.

**Purpose:** Clarifying project requirements, discussing data quality
and cleaning decisions for the METABRIC dataset, and refining the
project and README wording.

**Scope:** Heavy use for clarification and fine-tuning, mainly planning,
structure and documentation. No AI was used to write code. All R code
was written by the group.

**Verification:** We checked suggestions against the project
description, FAQ, checklist and style guide, and verified data issues
ourselves in R.

**Impact:** AI helped resolve doubts faster and shaped our planning and
documentation. All data decisions were made by the group, and we can
justify each one.
