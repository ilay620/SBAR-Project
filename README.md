# SBAR Handover Completeness

This repository contains the final artifacts for an NLP project on detecting missing and under-specified information in clinical SBAR handover notes.

The project builds a synthetic clinical handover dataset, prepares it for modeling, evaluates prompt-based LLM baselines, trains supervised clinical-language models, and analyzes model behavior on clinically relevant completeness tasks.

## Project Objective

SBAR handovers are intended to communicate the patient's Situation, Background, Assessment, and Recommendation clearly during clinical transitions. In practice, important details may be omitted or stated too vaguely. This project evaluates whether NLP models can identify those information gaps at the note level and at the level of specific clinical items.

The main prediction targets are:

- Overall handover completeness class.
- Missing critical handover items.
- Under-specified critical handover items.
- Weighted completeness score.

## Repository Structure

- `sbar_handover_completeness/final_submission_package/notebooks/completed/`  
  Executed notebooks for data generation, cleanup/EDA, prompt-based baselines, supervised models, and advanced model analyses.

- `sbar_handover_completeness/final_submission_package/data/`  
  Final processed datasets, modeling tables, and evaluation samples.

- `sbar_handover_completeness/final_submission_package/reports/`  
  Exported result tables, prediction files, diagnostic figures, error-review samples, and model-comparison outputs.

- `sbar_handover_completeness/final_submission_package/presentation_figures/`  
  Selected figures for the final presentation and results discussion.

- `sbar_handover_completeness/final_submission_package/PACKAGE_CONTENTS.csv`  
  Inventory of the generated final package.

## Notebook Order

1. `sbar_openai_batch_generation_full_5k_colab.ipynb`
2. `sbar_final_eda_cleanup_colab_ran.ipynb`
3. `sbar_final_zero_fewshot_colab_ran.ipynb`
4. `sbar_final_supervised_models_colab_ran.ipynb`
5. `sbar_final_advanced_extensions_colab_ran.ipynb`

## Main Model Families

- Prompt-based Qwen zero-shot and few-shot baselines.
- TF-IDF logistic-regression baselines.
- Text-only BioClinicalBERT.
- Context-aware BioClinicalBERT using structured patient context and the handover note.
- Hierarchical requiredness-first BioClinicalBERT extension.

## Review Notes

The notebooks are included as executed notebooks with outputs. The `reports/` and `presentation_figures/` directories contain the exported tables and figures used to inspect model performance, calibration, item-level behavior, and error patterns.

The data are synthetic coursework data and are not intended for clinical use.
