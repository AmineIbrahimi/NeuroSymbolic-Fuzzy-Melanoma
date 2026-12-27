# Multimodal neuro-symbolic classification — five-fold cross-validation

Run the notebooks from `diagnostic_classification/multimodal_neuro_symbolic/five_fold/`. Prepare the datasets and generate the partitions in `experimental_partitions/`. Extract the fold-specific rules in `rule_extraction/` and generate the calibrated membership degrees in `attribute_prediction/` before running the fuzzy experiments. Both methods use images and ground-truth dermoscopic attributes during diagnostic inference.

## Experiments

- `rule_guided_loss.ipynb`: multimodal multiplication with rule-guided training and checkpoint evaluation. In training mode, the rule-loss weight is selected independently for each fold on validation data (0.1–1.0, step 0.1).
- `late_fusion.ipynb`: combines the multimodal baseline score with the fuzzy-rule score using a fusion weight selected independently on each validation partition (0–1, step 0.05). No additional model is trained.

## Checkpoints

The five provided pretrained rule-guided loss checkpoints are located in `models/`:

- `fold_1_ruleLoss_best.keras` through `fold_5_ruleLoss_best.keras`

Set `MODE = 'load'` (default) in `rule_guided_loss.ipynb` to evaluate the supplied checkpoints, or `MODE = 'train'` to reproduce the validation search. New checkpoints and selected weights are saved separately under `outputs/rule_guided_loss/`, without overwriting the supplied checkpoints. 

Late fusion reuses the five multiplication checkpoints from `../../multimodal_baseline/five_fold/models/`.

## Outputs

Metrics, predictions, validation searches and training histories are saved, as applicable, in separate method directories under `outputs/`. Held-out test metrics are summarized as mean and sample standard deviation across the five folds.
