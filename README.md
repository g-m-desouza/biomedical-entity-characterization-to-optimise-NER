# Multidimensional Biomedical Entity Characterization and Its Association with Named Entity Recognition Performance

Supporting code, data archives, annotation rules, and experimental-design documentation for the study of associations between multidimensional biomedical entity characteristics and entity-specific named entity recognition (NER) performance in oncology drug approval news (ODAN).

## Overview

This repository contains the code and supporting materials used for a study investigating whether measurable linguistic characteristics of biomedical entities are associated with differences in downstream NER performance.

The study focuses on two entity types extracted from oncology drug approval news:

- **Company Name**
- **Line of Therapy (LoT)**

Company Names represent comparatively discrete and lexically consistent entities, whereas LoT expressions are typically longer, more variable, and more dependent on surrounding clinical context.

A multidimensional entity characterization (MEC) approach was used to compare the two entity types using lexical, syntactic, structural, and contextual measures. Their NER performance was then evaluated across multiple model and training configurations.

## Research Objectives

The study aimed to:

1. Characterize Company Name and LoT entities using quantitative measures of lexical, syntactic, structural, and contextual characteristics.
2. Compare entity-specific NER performance across DistilBERT and BioDistilBERT experimental configurations.
3. Evaluate whether measured linguistic differences align with differences in entity-level NER performance.
4. Examine how model choice, annotation refinement, additional training data, and hyperparameter optimization affect each entity type.

## Dataset

The corpus consists of oncology drug approval news collected from publicly available sources including:

- FDA
- EMA
- BusinessWire

The experimental dataset contains two annotated entity types:

| Entity | Description |
|---|---|
| Company Name | The organization associated with the drug approval |
| Line of Therapy (LoT) | Text describing the treatment line, treatment history, or therapeutic stage relevant to the approval |

The repository does not necessarily redistribute all original source documents. Users should refer to the original publishers and any applicable data-use conditions.

## Multidimensional Entity Characterization

Entity characteristics were examined using measures including:

- entity token and word counts
- lexical variation
- word-frequency distributions
- n-gram patterns
- repetition across records
- part-of-speech distributions
- stop-word occurrence
- corrected type-token ratio (CTTR)
- contextual and phrase-level patterns

These measures were used comparatively rather than as a single absolute complexity score.

## NER Models

Two transformer-based token-classification models were evaluated:

- **DistilBERT**
- **BioDistilBERT**

Entities were represented using BIO tagging:

- `O`
- `B-Co`
- `I-Co`
- `B-LoT`
- `I-LoT`

Model evaluation used entity-level precision, recall, and F1-score.

## Experimental Configurations

The study evaluated **12 configuration strategies (ConS)** covering DistilBERT and BioDistilBERT, initial versus protocol-standardized annotations, baseline versus expanded training data, and the use or absence of hyperparameter optimization.

- [All 12 configurations, corresponding to manuscript Table 4](docs/experimental_configurations.md)
- Five stochastic training runs were evaluated for each configuration.
- HPO used Optuna with a Tree-structured Parzen Estimator (TPE).
- The additional records were included only in expanded training partitions, not in the validation or test partitions.

## Statistical Analysis

Entity-specific precision, recall, and F1-scores were calculated using exact BIO entity-span matching. The manuscript reports an **exact two-sided ConS-level paired permutation test** for the Company Name versus LoT performance difference, using 12 ConS-level paired mean differences and all 4,096 sign assignments. Sensitivity analysis of linguistic-characterization measures included effect sizes and bias-corrected and accelerated (BCa) bootstrap confidence intervals.

The held-out test set was not used during hyperparameter optimization. The original random split seeds, model-training seeds, and exact runtime hardware specifications were not fully retained; the configuration documentation does not guarantee exact reproduction of the original model runs.

## Public Research Materials

- **[Supplementary Method 1: annotation protocol (PDF)](docs/annotation_protocol/Supplementary_Method_1.pdf)** — Company Name and Line of Therapy annotation rules
- **[Annotation protocol (readable Markdown)](docs/annotation_protocol/README.md)** — same annotation rules for easy inspection and reuse
- **[Experimental configurations (ConS 1–12)](docs/experimental_configurations.md)** — model, annotation condition, training-data quantity, and HPO setting
- **[Data archive](data.zip)** — repository data archive
- **[Scripts archive](scripts.zip)** — repository scripts archive

The annotation protocol applies to the protocol-standardized and expanded protocol-standardized corpora. It was not used to annotate the original initial-annotation corpus.

## Main Finding

Across the experimental configurations, Company Name consistently achieved higher NER F1-scores than LoT.

The linguistic characterization showed that LoT expressions were generally longer, more lexically variable, contained more function words, and appeared in more variable contexts. These findings provide evidence of an association between entity characteristics and differences in downstream NER performance.

The study is observational and does not establish that any individual linguistic characteristic directly causes changes in NER performance.

