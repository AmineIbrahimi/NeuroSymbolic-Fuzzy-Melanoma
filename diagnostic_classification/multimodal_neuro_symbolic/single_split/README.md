# Multimodal neuro-symbolic classification — single split

Run the notebooks from `diagnostic_classification/multimodal_neuro_symbolic/single_split/`. Prepare the datasets and generate the partitions in `experimental_partitions/`. Extract the rules in `rule_extraction/` and generate the calibrated membership degrees in `attribute_prediction/` before running the fuzzy experiments. Both methods use images and ground-truth dermoscopic attributes during diagnostic inference.

## Experiments

- `rule_guided_loss.ipynb`: multimodal multiplication with rule-guided training and checkpoint evaluation. In training mode, the rule-loss weight is selected on validation data (0.1–1.0, step 0.1).
- `late_fusion.ipynb`: combines the multimodal baseline score with the fuzzy-rule score using a validation-selected fusion weight (0–1, step 0.05). No additional model is trained.

## Checkpoints

The provided pretrained rule-guided loss checkpoint is located at:

- `models/rule_loss.keras`

Set `MODE = 'load'` (default) in `rule_guided_loss.ipynb` to evaluate the supplied checkpoint, or `MODE = 'train'` to reproduce the validation search. The supplied checkpoint is evaluated using the reported rule-loss weight of 0.20. New checkpoints and the selected weight are saved separately under `outputs/rule_guided_loss/models/`, without overwriting the supplied checkpoint.

Late fusion reuses `../../multimodal_baseline/single_split/models/EfficientNetB3_Multiplication_best.keras`.

## Outputs

Metrics, predictions, validation searches and training histories are saved, as applicable, in separate method directories under `outputs/`.
