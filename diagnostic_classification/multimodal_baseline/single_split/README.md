# Multimodal baseline — single split

Run the notebook from `diagnostic_classification/multimodal_baseline/single_split/`. Prepare the datasets and generate the partitions in `experimental_partitions/`. The experiments use the diagnosis-stratified 70/15/15 partitions and ground-truth dermoscopic attributes.

## Experiments

- `multimodal_baseline.ipynb`: multimodal training and checkpoint evaluation using EfficientNetB3 image features and ground-truth dermoscopic attributes.

Set `FUSION` to `multiplication` (default), `summation`, or `concatenation`. All three methods require images and ground-truth attributes during diagnostic inference.

## Checkpoints

The provided pretrained checkpoint is located at:

- `models/EfficientNetB3_Multiplication_best.keras`

Set `FUSION` to `multiplication` and `MODE` to `load` to evaluate the provided checkpoint.

To reproduce the summation or concatenation experiments, select the corresponding fusion strategy and set `MODE` to `train`. Training saves the selected checkpoint in`models/`.

## Outputs

Metrics, predictions, attribute feature names and training histories are saved, as applicable, under `outputs/early_fusion/<fusion>/`.
