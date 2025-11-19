
Uplift Modeling Project - Summary
================================
Dataset path: /content/drive/MyDrive/Colab Notebooks/hillstrom_dataset.csv
Modeling choice: Email treatment vs No E-Mail (treated = Mens/Womens E-Mail)
Methods: T-Learner (two RandomForest classifiers) and CausalForestDML (econml)
Key metrics:
- T-Learner AUUC: 0.002357
- CausalForest AUUC: 0.002442

Artifacts in /content/drive/MyDrive/Colab Notebooks/uplift_results:
- qini_t_learner.png
- qini_causal_forest.png
- decile_table_tlearner.csv
- decile_table_causalforest.csv
- perm_importance_tlearner.csv
- perm_importance_causalforest.csv
- predictions_sample.csv
- segments_sample.csv
- auuc_summary.csv
