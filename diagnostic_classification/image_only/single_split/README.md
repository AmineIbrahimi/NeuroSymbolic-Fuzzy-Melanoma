# Image-only classification — single split

Run the notebooks from `diagnostic_classification/image_only/single_split/`. Prepare the datasets and generate the partitions in `experimental_partitions/`. Extract the rules in `rule_extraction/` and generate the calibrated membership degrees in `attribute_prediction/` before training with rule-guided loss or running fuzzy late fusion.

## Experiments

- `baseline.ipynb`: image-only training and checkpoint evaluation.
- `rule_guided_loss.ipynb`: rule-guided training and checkpoint evaluation, with the rule-loss weight selected on validation data. Diagnostic inference requires only images.
- `late_fusion.ipynb`: combines the baseline score with the fuzzy-rule score using a validation-selected fusion weight. No additional model is trained.

## Checkpoints

Place the pretrained checkpoints in `models/`:

- `EfficientNetB3_Baseline_best.keras`
- `EfficientNetB3_RuleLoss_best.keras`

Set `MODE = 'load'` in the baseline and rule-guided loss notebooks to evaluate the provided checkpoints, or `MODE = 'train'` to train models. In training mode, checkpoints are saved in `models/`. The provided rule-guided loss checkpoint corresponds to the reported rule-loss weight of 0.20. Late fusion automatically loads the baseline checkpoint.

## Outputs

Metrics, predictions, validation searches and training histories are saved, as applicable, in separate method directories under `outputs/`.