# Experimental Partitions

This directory contains the notebooks used to generate the diagnosis-stratified training, validation, and test partitions from `harmonized_dataset.csv`, produced in [dataset_preparation](../dataset_preparation/).

## Evaluation protocols

| Notebook | Training | Validation | Testing |
| --- | --- | --- | --- |
| [single_split.ipynb](single_split.ipynb) | 70% (847) | 15% (182) | 15% (182) |
| [five_fold_cross_validation.ipynb](five_fold_cross_validation.ipynb) | 70% (847) | ~10% (121–122) | ~20% (242–243) |

Both protocols use random seed `42` and stratification by `diagnosis_binary`. In five-fold cross-validation, 12.5% of each outer development partition is reserved for validation. Each case appears in the held-out test partition exactly once across the five folds.

Preserve the original row order of the harmonized dataset to reproduce the partition assignments.

## Output

- `SINGLE_MASTER_SPLITS/`: training, validation, and test CSV files for the single-split protocol.
- `CV_MASTER_SPLITS/`: training, validation, and test CSV files for each of the five folds.
