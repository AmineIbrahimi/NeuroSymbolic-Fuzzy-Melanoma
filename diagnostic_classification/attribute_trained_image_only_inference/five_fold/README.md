# Attribute-trained classification — image-only inference (five-fold cross-validation)

Run the notebooks from this directory. Prepare the datasets and generate the five-fold partitions in `experimental_partitions/`. Extract the fold-specific rules in `rule_extraction/` and generate the calibrated membership degrees in `attribute_prediction/` before training with rule-guided loss or running fuzzy late fusion.

The models are trained with images and ground-truth dermoscopic attributes. During image-only inference, the neural model receives a 12-dimensional zero attribute vector in place of the attributes.

## Experiments

- `baseline.ipynb`: evaluates the pretrained multiplication models on the validation and held-out test partitions without retraining. Run this notebook before late fusion.
- `rule_guided_loss.ipynb`: trains and evaluates the multiplication model with rule-guided loss, with the weight selected independently for each fold on validation data (0.1–1.0, step 0.1). Each candidate’s epoch checkpoint is selected using validation ROC-AUC with ground-truth attributes. Candidate ranking and final evaluation use zero attribute vectors.
- `late_fusion.ipynb`: combines the baseline score with the fuzzy-rule score computed from image-predicted memberships. The fusion weight is selected independently on each validation partition from 0 to 1 in steps of 0.05. No additional model is trained.

## Checkpoints

The baseline notebook reuses the five pretrained multiplication checkpoints from `../../multimodal_baseline/five_fold/models/`:

- `Fold1_EfficientNetB3_Multiplication_best.keras` through `Fold5_EfficientNetB3_Multiplication_best.keras`
