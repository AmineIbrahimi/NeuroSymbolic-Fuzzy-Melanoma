# Attribute-trained classification — image-only inference (single split)

Run the notebooks from this directory. Prepare the datasets and generate the 70/15/15 partitions in `experimental_partitions/`. Extract the rules in `rule_extraction/` and generate the calibrated membership degrees in `attribute_prediction/` before training with rule-guided loss or running fuzzy late fusion.

The models are trained with images and ground-truth dermoscopic attributes. During image-only inference, the neural model receives a 12-dimensional zero attribute vector in place of the attributes.

## Experiments

- `baseline.ipynb`: evaluates the pretrained multiplication model on the held-out test partition without retraining.
- `rule_guided_loss.ipynb`: trains and evaluates the multiplication model with rule-guided loss. The rule-loss weight is selected using image-only validation predictions from 0.1 to 1.0 in steps of 0.1.
- `late_fusion.ipynb`: combines the baseline score with the fuzzy-rule score computed from image-predicted memberships. The fusion weight is selected on validation data from 0 to 1 in steps of 0.05. No additional model is trained.

## Checkpoints

The baseline and late-fusion notebooks reuse the pretrained multiplication checkpoint:

- `../../multimodal_baseline/single_split/models/EfficientNetB3_Multiplication_best.keras`

## Outputs

Metrics, predictions, validation searches and training histories are saved, as applicable, in separate method directories under `outputs/`.
