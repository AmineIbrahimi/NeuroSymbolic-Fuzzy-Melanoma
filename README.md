# A Neuro-Symbolic Fuzzy Rule-based Approach for Melanoma Classification

This repository accompanies the manuscript *A Neuro-Symbolic Fuzzy Rule-based Approach for Melanoma Classification*. It provides the implementation of a framework combining deep learning, dermoscopic attribute prediction and fuzzy rule-based reasoning for binary classification of skin lesions (melanoma and non-melanoma).

The framework integrates diagnostic rules extracted using J48 with EfficientNetB3-based models through rule-guided learning and score-level late fusion. Both image-only and multimodal classification settings are considered.

## Repository structure

```text
NeuroSymbolic-Fuzzy-Melanoma/
├── dataset_preparation/
├── experimental_partitions/
├── rule_extraction/
├── attribute_prediction/
├── diagnostic_classification/
│   ├── image_only/
│   │   ├── single_split/
│   │   └── five_fold/
│   ├── multimodal_baseline/
│   │   ├── single_split/
│   │   └── five_fold/
│   ├── attribute_trained_image_only_inference/
│   │   ├── single_split/
│   │   └── five_fold/
│   └── multimodal_neuro_symbolic/
│       ├── single_split/
│       └── five_fold/
├── requirements.txt
└── README.md
```

Each main experimental directory contains a README describing its configuration, prerequisites and outputs.

## Datasets

The experiments use two publicly available dermoscopic image datasets:

- [PH2](https://www.fc.up.pt/addi/ph2%20database.html): 200 cases.
- [Derm7pt](https://derm.cs.sfu.ca/Welcome.html): 1,011 cases.

The datasets are harmonized into a unified representation containing 1,211 cases and five dermoscopic attributes: pigment network, streaks, dots and globules, blue-whitish veil, and regression structures.

The original datasets and harmonized annotations are not redistributed with this repository. Obtain the datasets from their respective sources and follow the instructions in [dataset_preparation/](dataset_preparation/).

## Installation

The implementation uses Python, Jupyter Notebook, TensorFlow/Keras and scikit-learn. Install the Python dependencies from the repository root:

```bash
pip install -r requirements.txt
```

Weka is required only to reproduce the original diagnostic rule extraction. A GPU is recommended for neural network training.

## Experimental workflow

Run the notebooks from their respective directories in the following order:

1. [Dataset preparation](dataset_preparation/): harmonize the diagnostic labels and dermoscopic attributes of PH2 and Derm7pt.
2. [Experimental partitions](experimental_partitions/): generate the diagnosis-stratified single-split and five-fold training, validation and test partitions.
3. [Rule extraction](rule_extraction/): use the provided Datalog rule bases or reproduce their extraction using J48 in Weka on the corresponding training partitions.
4. [Attribute prediction](attribute_prediction/): train the dermoscopic attribute classifiers and generate calibrated membership degrees for the corresponding partitions.
5. [Diagnostic classification](diagnostic_classification/): train or evaluate the diagnostic models using the corresponding experimental configuration. Run the relevant baseline before methods that depend on its checkpoints or predictions.

## Diagnostic classification

| Directory | Neural model inputs during training | Neural model inputs during inference |
| --- | --- | --- |
| `image_only/` | Images | Images |
| `multimodal_baseline/` | Images and ground-truth attributes | Images and ground-truth attributes |
| `attribute_trained_image_only_inference/` | Images and ground-truth attributes | Images and zero attribute vectors |
| `multimodal_neuro_symbolic/` | Images and ground-truth attributes | Images and ground-truth attributes |

The image-only and attribute-trained settings include baseline, rule-guided loss and late-fusion experiments. The multimodal baseline compares multiplication, summation and concatenation of image and attribute features. The multimodal neuro-symbolic setting integrates fuzzy reasoning through rule-guided loss and late fusion using the multiplication architecture.

For fuzzy reasoning, the membership degrees are obtained from image-based attribute predictions. Ground-truth attributes are not required during diagnostic inference in the two image-only settings.

## Evaluation protocols

| Protocol | Training | Validation | Testing |
| --- | --- | --- | --- |
| Single split | 70% | 15% | 15% |
| Five-fold cross-validation | 70% | Approximately 10% | Approximately 20% |

The corresponding partitions are shared across experimental configurations. In the validation-search protocols, rule-loss and late-fusion weights are selected using validation data before evaluation on the held-out test partition. Five-fold experiments report the mean and sample standard deviation of held-out test metrics.

### Experimental results

The `results/` directory contains the individual test-fold results for the main experimental configurations and the confusion matrix of the proposed multimodal framework with fuzzy late fusion under the single-split protocol.

## Citation

If you use this framework in your research, please cite the following paper:

```bibtex
@misc{Ibrahimi26,
  author       = {Ibrahimi, Mohamed Amine and Straccia, Umberto},
  title        = {A Neuro-Symbolic Fuzzy Rule-based Approach for Melanoma Classification},
  year         = {2026},
  howpublished = {Research Square preprint},
  doi          = {10.21203/rs.3.rs-10142900/v1},
  url          = {https://www.researchsquare.com/article/rs-10142900/v1},
  note         = {Version 1}
}
```


