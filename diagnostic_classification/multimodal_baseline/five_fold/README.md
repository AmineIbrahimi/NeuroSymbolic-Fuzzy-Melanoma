# Multimodal baseline — five-fold cross-validation

Run the notebook from `diagnostic_classification/multimodal_baseline/five_fold/`. Prepare the datasets and generate the partitions in `experimental_partitions/`. The experiments use the diagnosis-stratified five-fold partitions (approximately 70/10/20) and ground-truth dermoscopic attributes.

## Experiments

- `multimodal_baseline.ipynb`: multimodal training and checkpoint evaluation using EfficientNetB3 image features and ground-truth dermoscopic attributes.

Set `FUSION` to `multiplication` (default), `summation`, or `concatenation`. All three methods require images and ground-truth attributes during diagnostic inference.

## Checkpoints

The five provided pretrained multiplication checkpoints are located in `models/`:

- `Fold1_EfficientNetB3_Multiplication_best.keras`
- `Fold2_EfficientNetB3_Multiplication_best.keras`
- `Fold3_EfficientNetB3_Multiplication_best.keras`
- `Fold4_EfficientNetB3_Multiplication_best.keras`
- `Fold5_EfficientNetB3_Multiplication_best.keras`

Set `FUSION = 'multiplication'` and `MODE = 'load'` to evaluate the provided checkpoints. To reproduce the summation or concatenation experiments, select the corresponding fusion strategy and set `MODE = 'train'`. Checkpoints are selected using validation ROC-AUC and saved in fold-specific directories under the corresponding output run. The supplied checkpoints are not overwritten.

## Outputs

Fold-wise metrics, predictions, mean and sample standard deviation, attribute feature names and training histories are saved, as applicable, under `outputs/early_fusion/<fusion>/<run>/`. Validation and held-out test results are exported separately.
