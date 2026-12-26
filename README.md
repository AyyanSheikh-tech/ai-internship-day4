# Day 4 — Classification II
Muhammad Ayyan | LogicFast AI Internship

This notebook continues Day 3 using the same dataset, target, split and original model. Its five numbered sections correspond directly to the Day 4 task.

## Run
1. Extract this ZIP.
2. Open a terminal in the extracted folder.
3. Install requirements: `pip install -r requirements.txt`.
4. Open Day_4_Classification_II.ipynb in Jupyter or VS Code and select Run All.

## Deliverables
- Notebook and cleaned_dataset.csv — reproducible analysis, executed outputs.
- day_4_metrics.csv and balanced_metrics.csv — per-class metrics.
- imbalance_comparison.csv and accuracy_trap.png — accuracy trap.
- wrong_predictions.csv, error_patterns.csv, Error_Analysis_Note.md — 11 wrong predictions, pattern evidence and fixes.
- model_comparison.csv, confusion_comparison.png, test_predictions.csv — fair measured improvement comparison.

Result: original accuracy 71.79%, large-order recall 0%; imbalanced subset accuracy 90.32%, large-order recall 0%; class-balanced model accuracy 53.85%, large-order recall 18.18%. Neither model is deployment-ready.
