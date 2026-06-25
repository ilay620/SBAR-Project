# SBAR Handover Completeness

Final submission repository for the SBAR handover completeness project.

The project studies whether NLP models can detect missing or under-specified information in synthetic clinical SBAR handover notes. The repository contains the final executed notebooks, final datasets, model outputs, tables, and figures needed to review the submitted analysis.

## Contents

- `sbar_handover_completeness/final_submission_package/notebooks/completed/`  
  Executed notebooks for data generation, EDA/cleanup, zero/few-shot baselines, supervised models, and advanced extensions.

- `sbar_handover_completeness/final_submission_package/data/`  
  Final processed datasets and evaluation samples used by the notebooks.

- `sbar_handover_completeness/final_submission_package/reports/`  
  Exported analysis outputs from the notebooks: result tables, prediction files, error-review samples, evaluation figures, EDA figures, and model-comparison artifacts.

- `sbar_handover_completeness/final_submission_package/presentation_figures/`  
  Selected figures intended for presentation or final write-up use.

- `sbar_handover_completeness/final_submission_package/PACKAGE_CONTENTS.csv`  
  Inventory generated during packaging. Some documentation/source-template files listed in that inventory were intentionally left out of this GitHub repo to keep the submission focused on final artifacts.

## Why `reports/` Is Included

The `reports/` folder is part of the final evidence for the project, not planning material. It contains the outputs produced by the notebooks:

- EDA summary tables and figures.
- Qwen zero/few-shot baseline metrics and predictions.
- BioClinicalBERT model comparison tables and predictions.
- Error-review samples and slice metrics.
- Advanced-extension outputs such as behavioral tests, calibration/selective prediction, hierarchical-model results, and follow-up-question checks.

Keeping these files lets the professor inspect the results directly without rerunning the notebooks.

## Excluded From This Repository

Planning notes, handoff documents, draft write-ups, generator scripts, duplicate working folders, checkpoints, archives, and course reference material are intentionally excluded.
