# Uplift Modeling for Marketing Campaign Optimization

This project applies uplift modeling to the Hillstrom Email Marketing dataset to determine which customers benefit most from receiving marketing emails. Unlike traditional machine learning that predicts outcomes, uplift models estimate causal impact — the difference between how a customer behaves with treatment versus without it.

Two industry-standard uplift modeling approaches are used:

T-Learner (Two-Model Approach)

Causal Forest (Meta-Learner)

Both models are evaluated using uplift-specific metrics such as Qini curves, AUUC, decile uplift tables, and feature importance. Finally, customers are assigned to meaningful treatment effect segments to support strategic marketing decisions.

#  Key Deliverables

This repository includes:

✔ Fully reproducible Google Colab notebook
✔ Complete preprocessing + modeling pipeline
✔ Qini curves for both models
✔ AUUC performance summary
✔ Decile-wise uplift tables
✔ Treatment effect feature importances
✔ Uplift-based customer segments
✔ Sample predictions and ranking
✔ Results exported under /uplift_results/

All result files are small (under 1 MB each) and compliant with GitHub upload limits.

#  Problem Solved

Traditional ML models don’t answer:
“Who should actually receive a marketing email?”

This project identifies customers who are:

Persuadables → Positive uplift → send the email

Sure Things → Will convert anyway → optional

Lost Causes → Will not convert → don’t waste budget

Do-Not-Contact → Negative uplift → avoid sending

This enables targeted marketing, reduces unnecessary emails, and increases ROI.

# 📁 Repository Contents
.
├── notebook.ipynb               # Main project notebook
├── hillstrom_dataset.csv        # Dataset (optional)
└── uplift_results/
      ├── auuc_summary.csv
      ├── decile_table_causalforest.csv
      ├── decile_table_tlearner.csv
      ├── perm_importance_causalforest.csv
      ├── perm_importance_tlearner.csv
      ├── predictions_sample.csv
      ├── qini_causal_forest.png
      ├── qini_t_learner.png
      ├── segments_full_test.csv
      ├── segments_sample.csv
      └── README_SUMMARY.txt


Everything required by the assignment and by Cultus/GitIngest is included.

# Summary of Results

Both uplift models successfully estimate individual treatment effects.

Causal Forest performs more consistently and shows stronger uplift separation.

Decile uplift tables reveal clear differences in model ranking quality.

Feature importance highlights key drivers of treatment effect (e.g., “women”, “history”, “recency”).

Segmentation outputs help prioritize high-uplift customers for marketing campaigns.

# Tech Stack

Python 3

pandas, numpy

scikit-learn

causalml

matplotlib

The full pipeline runs seamlessly in Google Colab.

# Business Takeaway

Using uplift modeling, marketers can:

Increase conversions

Reduce unnecessary emails

Improve customer experience

Optimize campaign spending

By focusing only on high-uplift customers, companies can achieve higher ROI with fewer emails.


