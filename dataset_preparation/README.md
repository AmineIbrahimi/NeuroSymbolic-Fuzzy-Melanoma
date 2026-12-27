# Dataset Preparation and Harmonization

The [`dataset_harmonization.ipynb`](dataset_harmonization.ipynb) notebook combines PH2 and Derm7pt into a unified dataset with binary diagnostic labels and five shared dermoscopic attributes: pigment network, streaks, dots and globules, blue-whitish veil, and regression structures.

## Datasets

- [PH2](https://www.fc.up.pt/addi/ph2%20database.html) — 200 cases.
- [Derm7pt](https://derm.cs.sfu.ca/Welcome.html) — 1,011 cases.

The datasets and harmonized annotations are not redistributed in this repository. Obtain the original datasets from their respective sources and follow the directory structure specified in the notebook. Export the PH2 annotations as `metadata_PH2.csv`, preserving the original column names and annotation codes.

## Output

Running the notebook generates `harmonized_dataset.csv`, containing 1,211 cases (292 melanoma and 919 non-melanoma), with image paths relative to the configured dataset root. This CSV is used for the subsequent experimental partitions.
