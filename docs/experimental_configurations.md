# Experimental configurations (ConS)

This table reproduces the 12 configuration strategies (ConS) reported in **Table 4** of *Multidimensional Biomedical Entity Characterization and Its Association with Named Entity Recognition Performance*. It documents the experimental design rather than additional experiments.

| ConS | Model | Annotation condition | Training-data quantity | HPO |
| ---: | --- | --- | --- | --- |
| 1 | DistilBERT | Initial annotation | Baseline | No |
| 2 | DistilBERT | Initial annotation | Baseline | Yes |
| 3 | DistilBERT | Protocol-standardized | Baseline | No |
| 4 | DistilBERT | Protocol-standardized | Baseline | Yes |
| 5 | DistilBERT | Protocol-standardized | Additional training data | No |
| 6 | DistilBERT | Protocol-standardized | Additional training data | Yes |
| 7 | BioDistilBERT | Initial annotation | Baseline | No |
| 8 | BioDistilBERT | Initial annotation | Baseline | Yes |
| 9 | BioDistilBERT | Protocol-standardized | Baseline | No |
| 10 | BioDistilBERT | Protocol-standardized | Baseline | Yes |
| 11 | BioDistilBERT | Protocol-standardized | Additional training data | No |
| 12 | BioDistilBERT | Protocol-standardized | Additional training data | Yes |

Each configuration was evaluated in **five stochastic training runs**. In the expanded-data conditions (ConS 5, 6, 11, and 12), the additional data were allocated to the training partition; the protocol-standardized validation and held-out test sets were unchanged.

**Scope and reproducibility:** The initial-annotation and protocol-standardized corpora were randomly partitioned independently, without retained split seeds. The Optuna TPE sampler seed was 10, but other model-training seeds and the exact Google Colab hardware specifications were not retained. Accordingly, this table documents the configurations used, not a guarantee of bit-for-bit reproduction of the original runs.

See the manuscript's Sections 3.1, 3.4, and 3.5 for dataset construction, model training, HPO search space, and evaluation methods.
