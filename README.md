---
editor_options: 
  markdown: 
    wrap: 72
---

# Project Contributors

1)  s263765, Bhar2825\
2)  s263777, jithinsreeshan\
3)  s263827, msophyajith\
4)  s263766, Prat0616\
5)  s263774, SK09062004

## Project Summary

In this project, we analyse the METABRIC breast cancer cohort containing
clinical, pathological and molecular data for 2,509 patients. This
includes PAM50 subtype, integrative cluster, ER/PR/HER2 status, mutation
count, tumour size and grade, treatments and survival outcomes. We
investigate how molecular subtypes, tumour pathology and patient factors
relate to treatment decisions and survival.

The raw data is loaded, cleaned (inconsistent labels, missing values
etc.), augmented with derived variables, and analysed using
visualisations (stacked bar charts, boxplots, violin plots, combined
with patchwork) and **logistic regression models fitted per PAM50
subtype with purrr**, shown as an odds-ratio forest plot. The full
workflow runs end-to-end from `R/00_all.qmd` and follows the
tidyverse-based project structure from the course.

## Presentation

<https://raw.githack.com/rforbiodatascience26/group_11_project/main/doc/presentation.html>

## Data Retrieval

The data is not stored in this repository. It is the METABRIC breast
cancer clinical dataset (2,509 patients, 34 variables), downloaded from
Kaggle.

1.  Go to
    <https://www.kaggle.com/datasets/gunesevitan/breast-cancer-metabric>
2.  Click Download and unzip the file
3.  Rename the file to `Breast_Cancer_METABRIC.csv`
4.  Place it in `data/_raw/` in the project root

Original source: METABRIC (Curtis et al. 2012; Pereira et al. 2016),
distributed via cBioPortal.

## How To Run

1.  Clone the repository: in RStudio via File -\> New Project -\>
    Version Control -\> Git ⁠, using:
    <https://github.com/rforbiodatascience26/group_11_project.git>

2.  Follow the steps shown in "Data Retrieval" to get the dataset and
    place it in `data/_raw/`

3.  Open `group_11_project.Rproj` in RStudio

4.  Install the required packages using the following command:

    ``` r
    install.packages(c("tidyverse", "janitor", "patchwork", "broom"))
    ```

5.  ⁠Render `⁠R/00_all.qmd`. This runs the whole pipeline in order (load,
    clean, augment, analyses) and then renders the presentation.

## Declaration of AI Use

**Tools:** Used Claude (Opus 5.5 / Sonnet 5.5), Gemini (Gemini 4
Hydrogen) and ChatGPT (GPT-5.6 Luna), via their web chat interfaces. We
used different combinations, and versions may have varied between
members and sessions.

**Purpose:** Used AI for clarifying project requirements, discussing
data quality and cleaning decisions for the METABRIC dataset,
understanding concepts such as logistic regression models and forest
plots, getting suggestions on which plot types suit the dataset,
understanding the logic behind specific steps so we could write the code
ourselves(For example, using `fct_reorder()` with `.fun = median` to
order clusters by their median mutation count), checking code against
the course style guide, and refining the project summary, README, plot
interpretations and presentation formatting.

**Scope:** Used for clarification and fine-tuning, mainly planning,
structure, debugging and documentation. AI provided explanations and
style/debugging feedback; all code in the repository was written or
adapted by the group, and we can explain every line.

**Verification:** We checked suggestions against the project
description, FAQ, checklist and style guide, ran and tested all code
ourselves, and verified data issues and results directly in R.

**Impact:** AI helped resolve doubts faster and shaped our planning,
plot choices and documentation. All data and analysis decisions were
made by the group, and we can justify each one.
