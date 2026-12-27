# Diagnostic Rule Extraction

Diagnostic rules were extracted using Weka Explorer with the pruned J48 decision tree (`-C 0.25 -M 2`). The five harmonized dermoscopic attributes were used as predictors and `diagnosis_binary` as the class attribute. J48 was fitted exclusively on the training partition (847 cases), independently for the single split and each of the five cross-validation folds.

## Rule files

- `single_split_rules.dl`: 12 rules, numbered R1–R12 as in the manuscript.
- `five_fold_rules/`: five independently extracted rule bases, numbered in Weka tree traversal order within each fold.

The rules are encoded in [Datalog](https://en.wikipedia.org/wiki/Datalog) notation. For example:

```prolog
melanoma(X) :- blue_whitish_veil(X, present), dots_and_globules(X, irregular).
```

`X` denotes a skin-lesion case. Each antecedent uses the original harmonized attribute name and categorical value. The rule head represents the predicted diagnostic class. Training support, errors and confidence are recorded as comments; confidence is calculated as `(support - errors) / support × 100` and is undefined for zero-support leaves.

The complete extracted trees are preserved, including the zero-support leaves in Folds 1 and 3. These leaves are excluded from the positive-support rule stability analysis. The Datalog files document the symbolic rule bases; fuzzy evaluation of the antecedents and aggregation of rule activations are implemented separately in the classification code.

## Reproducing the rule extraction

In Weka Explorer, load the corresponding training partition, retain the five dermoscopic attributes and `diagnosis_binary`, select `diagnosis_binary` as the class, and fit `trees.J48` with `-C 0.25 -M 2`. Extract one rule from each root-to-leaf path. Repeat independently for each training fold.
