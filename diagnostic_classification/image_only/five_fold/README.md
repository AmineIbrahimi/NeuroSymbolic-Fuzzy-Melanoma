# Image-only classification — five-fold cross-validation

Run the notebooks from `diagnostic_classification/image_only/five_fold/`. Prepare the datasets and generate the partitions in `experimental_partitions/`. Extract the fold-specific rules in `rule_extraction/` and generate the calibrated membership degrees in `attribute_prediction/` before training with rule-guided loss or running fuzzy late fusion.

## Experiments

- `baseline.ipynb`: image-only training and checkpoint evaluation.
- `rule_guided_loss.ipynb`: rule-guided training and checkpoint evaluation, with the rule-loss weight selected independently on each fold's validation data (0.1 to 1.0, step 0.1). A separate fixed-weight protocol (0.20) is also available. Diagnostic inference requires only images.
- `late_fusion.ipynb`: combines the baseline score with the fuzzy-rule score using a fusion weight selected independently on each fold's validation data (0 to 1, step 0.05). No additional model is trained.

## Checkpoints

The notebooks use the following checkpoint paths, where `<n>` ranges from 1 to 5:

- Baseline: `models/baseline/fold_<n>_EfficientNetB3_baseline_best.keras`
- Rule-guided loss (fixed weight): `models/rule_guided_loss/fold_<n>_rule_loss_best.keras`
- Rule-guided loss (validation search): `models/rule_loss_validation_search/fold_<n>/rule_loss.keras`

Set `MODE = 'load'` in the baseline and rule-guided loss notebooks to evaluate existing checkpoints, or `MODE = 'train'` to train models. The baseline notebook defaults to `MODE = 'load'`. The rule-guided loss notebook defaults to `MODE = 'train'` and `RULE_LOSS_PROTOCOL = 'validation_search'`, which trains ten candidates per fold and saves the selected model, candidate weights and `selected_rule_loss.json` in the corresponding fold directory. Keep this JSON file with the selected checkpoint for subsequent evaluation. To evaluate the fixed-weight checkpoints, set `RULE_LOSS_PROTOCOL = 'fixed'` and `MODE = 'load'`. The two protocols use separate model and output directories. Late fusion automatically loads the corresponding baseline checkpoint for each fold.

## Outputs

Metrics, predictions, validation searches and training histories are saved, as applicable, in separate method directories under `outputs/`. Each method exports the mean and sample standard deviation of the held-out test metrics across the selected folds.
