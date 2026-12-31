# Experimental results

This directory contains held-out test results for the harmonized PH2 and Derm7pt datasets.

- `five_fold_individual_results.csv`: individual test-fold metrics for 11 configurations across four experimental settings (image-only, attribute-trained image-only inference, multimodal baseline, and multimodal rule integration), evaluated using stratified five-fold cross-validation (70/10/20% training/validation/test per fold). Each configuration has five rows, one per test fold, for a total of 55 rows. Metrics are reported to four decimal places; recomputed means and sample standard deviations may differ from the manuscript in the last decimal digit because of rounding. Standalone neuro-symbolic operator comparisons are not included in this file.
- `confusion_matrix.csv`: confusion matrix for the single-split multimodal multiplication configuration with fuzzy late fusion (Yager, p=2), evaluated on 182 held-out test samples. Rows correspond to actual classes and columns to predicted classes.

