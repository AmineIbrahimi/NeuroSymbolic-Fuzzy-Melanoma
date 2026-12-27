# Dermoscopic Attribute Prediction

`attribute_prediction.ipynb` trains five independent EfficientNetB3 classifiers and applies validation-based temperature scaling to produce the fuzzy membership degrees used by the neuro-symbolic framework.

## Configuration

Prepare the datasets and generate the partitions in `experimental_partitions/` before running the notebook from this directory. Set `PROTOCOL` to `single_split` (70/15/15) or `five_fold` (approximately 70/10/20). `ATTRIBUTES` and `FOLDS` select the attributes and folds to run. Each classifier is trained independently using its corresponding training partition. Checkpoint selection and calibration use validation data only.

## Outputs

Outputs are written to `outputs/single_split/` or `outputs/five_fold/fold_<n>/`. Each attribute directory contains the model checkpoints, training history, calibration metadata and evaluation metrics. Complete attribute runs export the following membership tables, with 12 degree columns and the case identifiers `dataset` and `image_id`:

- `train_fuzzy_memberships.csv`
- `validation_fuzzy_memberships.csv`
- `test_fuzzy_memberships.csv`

Five-fold summary metrics are written to `outputs/five_fold/`. Partial attribute runs and partial fold summaries use separate subdirectories.