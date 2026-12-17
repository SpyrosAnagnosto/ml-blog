---
layout: default
title: "Molecular embedding benchmark methods"
math: true
---

<style>
main .protocol-version {
  color: #477a92;
  font: 700 13px/1.5 Arial, sans-serif;
  letter-spacing: 1.2px;
  text-transform: uppercase;
  margin-bottom: 0;
}
main h1 { margin-top: 12px; }
main h2 { scroll-margin-top: 24px; }
main h4 { font: 700 18px/1.4 Arial, sans-serif; margin-bottom: 12px; }
main table {
  display: block;
  max-width: 100%;
  overflow-x: auto;
  border-collapse: collapse;
  font: 16px/1.55 Arial, sans-serif;
  margin: 20px 0 28px;
}
main th, main td {
  border: 1px solid #dfe5e9;
  padding: 9px 12px;
  text-align: left;
  vertical-align: top;
}
main th { background: #f0f5f8; color: #294d60; }
main tr:nth-child(even) td { background: #fafbfc; }
main #contents + table td:first-child { width: 40%; font-weight: 600; }
main .back-to-contents { font: 600 14px/1.5 Arial, sans-serif; margin-top: 32px; }
main .back-to-contents + h2 { border-top: 1px solid #e5e7eb; padding-top: 30px; margin-top: 18px; }
main mjx-container[display="true"] { overflow-x: auto; overflow-y: hidden; padding: 6px 0; }
@media (max-width: 600px) {
  main table { font-size: 15px; }
  main th, main td { padding: 8px; }
  main #contents + table td:first-child { overflow-wrap: anywhere; }
}
</style>

<p class="protocol-version">Benchmark protocol v1.2</p>

# Molecular embedding benchmark methods

## Contents

| Section | Contents |
|---|---|
| [1. Research objectives](#1-research-objectives) | What we investigate and our research questions |
| [2. Datasets](#2-datasets) | Datasets, targets and prediction tasks |
| [3. Molecular representations](#3-molecular-representations) | Models, checkpoints and Morgan fingerprints |
| [4. Data preparation](#4-data-preparation) | Cleaning, duplicates, conflicting targets and eligibility |
| [5. Embedding extraction](#5-embedding-extraction) | Frozen models and extraction procedures |
| [6. Dataset splitting](#6-dataset-splitting) | Grouped-random, scaffold, proportions and repetitions |
| [7. Downstream prediction](#7-downstream-prediction) | Prediction tracks, predictors and preprocessing |
| [8. Hyperparameter optimization](#8-hyperparameter-optimization) | Optuna, search budgets and model selection |
| [9. Final training and evaluation](#9-final-training-and-evaluation) | Refitting, test predictions and metrics |
| [10. Statistical analysis](#10-statistical-analysis) | Comparisons, significance tests, correction and rankings |
| [11. Reproducibility](#11-reproducibility) | Seeds, experimental records and verification |
| [Appendix A. Predictor settings](#appendix-a-predictor-settings-and-hyperparameter-search-spaces) | Exact hyperparameter ranges, sampling distributions and fixed predictor settings |

## 1. Research objectives

The objective of this benchmark is to evaluate the predictive usefulness of molecular representations extracted from pretrained chemistry foundation models and compare them against traditional Morgan fingerprints.

All foundation models remain frozen. Molecular representations are extracted using SMILES as the only source of molecular information and subsequently used as inputs to supervised prediction models.

We investigate two primary research questions.

| Research question | Experimental approach |
|---|---|
| **Linear accessibility.** How easily can a linear predictor exploit the information contained in each representation? | Evaluate representations using regularized linear models. |
| **Predictive utility.** Which representations achieve the best predictive performance under a common optimization budget? | Evaluate representations using multiple predictor families and validation-based model selection. |

Additionally, we investigate the relationship between predictive performance and model size, pretraining dataset size, pretraining objective, prediction task and molecular splitting strategy.

All comparisons follow predefined experimental procedures to ensure fairness, reproducibility and statistical validity.

[↑ Back to contents](#contents)
{: .back-to-contents}

## 2. Datasets

The benchmark includes **19 datasets**, comprising 15 datasets from MoleculeNet and four additional datasets provided for this study.

The datasets cover a range of molecular prediction tasks, including physicochemical properties, biological activity, toxicity and quantum chemical properties. This diversity allows us to evaluate whether the usefulness of molecular representations varies across different prediction tasks.

### 2.1 MoleculeNet datasets

We divide the MoleculeNet datasets into two predefined collections to accommodate differences in computational requirements.

| Dataset | Prediction objective | Task | Targets | Original records |
|---|---|---|---:|---:|
| **Core collection** | | | | |
| ESOL | Water solubility | Regression | 1 | 1,128 |
| FreeSolv | Hydration free energy | Regression | 1 | 642 |
| Lipophilicity | Lipophilicity (logD) | Regression | 1 | 4,200 |
| BACE | BACE-1 inhibition | Classification | 1 | 1,513 |
| BBBP | Blood–brain barrier penetration | Classification | 1 | 2,050 |
| HIV | HIV replication inhibition | Classification | 1 | 41,127 |
| ClinTox | Clinical toxicity and drug approval | Classification | 2 | 1,484 |
| SIDER | Adverse drug reactions | Classification | 27 | 1,427 |
| Tox21 | Toxicity-related assay activity | Classification | 12 | 7,831 |
| **Extended collection** | | | | |
| ToxCast | Toxicity-related assay activity | Classification | 617 | 8,597 |
| MUV | Biological screening activity | Classification | 17 | 93,087 |
| PCBA | Biological assay activity | Classification | 128 | 437,929 |
| QM7 | Atomization energy | Regression | 1 | 6,834 |
| QM8 | Electronic excitation properties | Regression | 16 | 21,786 |
| QM9 | Quantum chemical properties | Regression | 12 | 133,885 |

### 2.2 Additional datasets

Four additional regression datasets are included as a separate evaluation collection.

| Dataset | Task | Targets | Original records |
|---|---|---:|---:|
| p53 | Regression | 1 | 1,309 |
| LOX | Regression | 1 | 1,414 |
| Sortase | Regression | 1 | 211 |
| RAS | Regression | 1 | 613 |
| **Total** | | **4** | **3,547** |

The numerical targets are used as supplied, and prediction errors are reported on their original supplied scale. The exact endpoint definitions, measurement units and logarithmic transformations remain pending confirmation from the data provider.

### 2.3 Prediction tasks

The benchmark includes both regression and binary classification tasks.

| Task | Datasets | Selected targets |
|---|---:|---:|
| Regression | 10 | 36 |
| Classification | 9 | 806 |
| **Total** | **19** | **842** |

For datasets containing multiple targets, we train a separate prediction model for each target using its available observations. Missing target values are excluded from the corresponding training and evaluation calculations.

All datasets are evaluated independently. Molecular representations are generated exclusively from SMILES, and additional dataset descriptors are excluded from the prediction inputs.

The reported dataset sizes correspond to the original downloaded or supplied files. Final evaluation populations and eligible target counts are determined after data preparation, model compatibility checks and target eligibility assessment.

[↑ Back to contents](#contents)
{: .back-to-contents}

## 3. Molecular representations

The benchmark includes **16 molecular representations**, consisting of 15 pretrained neural network checkpoints across six model families and one traditional molecular fingerprint baseline.

We select multiple checkpoints within model families where available to investigate the influence of model size, pretraining dataset size and pretraining objective on predictive performance.

### 3.1 Selected representations

| Model | Checkpoint | Encoder parameters | Dimensions | Role |
|---|---|---:|---:|---|
| Morgan | Radius 2 | — | 2,048 | Primary |
| CLAMP | PretrainedCLAMP | 43.52M | 768 | Supplementary |
| ChemBERTa | 5M-MLM | 3.28M | 384 | Supplementary |
| ChemBERTa | 10M-MLM | 3.28M | 384 | Supplementary |
| ChemBERTa | 77M-MLM | 3.28M | 384 | Supplementary |
| ChemBERTa | 100M-MLM | 91.54M | 768 | Primary |
| ChemBERTa | 5M-MTR | 3.28M | 384 | Supplementary |
| ChemBERTa | 10M-MTR | 3.28M | 384 | Supplementary |
| ChemBERTa | 77M-MTR | 3.28M | 384 | Supplementary |
| MoLFormer | XL-both-10pct | 44.38M | 768 | Primary |
| MoLFormer | c3-1.1B | 44.38M | 768 | Primary |
| ChemFM | 1B | 969.63M | 2,048 | Primary |
| ChemFM | 3B | 3.00B | 3,072 | Primary |
| Chemformer | Combined Base | 19.18M | 512 | Primary |
| Chemformer | Combined Large | 101.31M | 1,024 | Primary |
| CheMeleon | chemeleon_mp.pt | 8.71M | 2,048 | Primary |

Parameter counts refer to the pretrained backbone or encoder used for representation extraction. Dimensions refer to the number of numerical features produced per molecule.

MLM denotes masked language modeling, and MTR denotes multi-task regression.

### 3.2 Morgan fingerprint baseline

We include Morgan fingerprints as a traditional, non-pretrained baseline to assess whether learned molecular representations provide improvements over established cheminformatics methods.

We use a single predefined configuration across all datasets.

| Parameter | Value |
|---|---|
| Implementation | RDKit 2026.09.2 |
| Radius | 2 |
| Fingerprint length | 2,048 |
| Representation | Binary |
| Chirality | Enabled |
| Bond types | Included |
| Ring membership | Included |
| Count simulation | Disabled |

Morgan fingerprints receive the same downstream predictor selection and optimization opportunities as the learned representations.

### 3.3 Primary and supplementary representations

We distinguish between nine primary and seven supplementary representations based on input fidelity and potential pretraining overlap.

The supplementary group includes:

- **CLAMP**, because potential overlap between its supervised pretraining data and our evaluation data cannot be excluded.
- **The six smaller ChemBERTa checkpoints**, because their released tokenizers exhibit documented loss of molecular information for certain SMILES strings.

Supplementary representations follow the same experimental procedure, molecular populations, dataset splits and optimization budgets. Their results are reported separately and excluded from primary rankings.

CheMeleon is a permanent primary representation for future experiments. Its evaluation on ESOL constitutes a separate exploratory extension to the original benchmark.

### 3.4 Within-family comparisons

We distinguish between different types of checkpoint comparisons to avoid attributing performance differences incorrectly.

| Comparison | Investigated factor |
|---|---|
| ChemBERTa 5M, 10M and 77M | Pretraining dataset size |
| ChemBERTa MLM versus MTR at matched scales | Pretraining objective |
| ChemBERTa 77M-MLM versus 100M-MLM | Combined architecture, tokenizer and pretraining differences |
| MoLFormer XL-both-10pct versus c3-1.1B | Pretraining data and release differences |
| ChemFM 1B versus 3B | Model size |
| Chemformer Base versus Large | Model size and associated training configuration |

These comparisons are interpreted subject to differences in architecture, training procedures, tokenizer behavior and pretraining data. They do not establish isolated causal effects.

[↑ Back to contents](#contents)
{: .back-to-contents}

## 4. Data preparation

We apply a common data preparation procedure to ensure that all molecular representations are evaluated using consistent molecular structures and target values. Original dataset files remain unchanged, and all modifications are recorded separately.

### 4.1 Molecular identity and validation

We use RDKit version 2026.09.2 to parse molecular structures and generate canonical isomeric SMILES.

We preserve stereochemistry, isotopes, formal charges and all molecular fragments. We do not perform salt removal, charge neutralization or tautomer canonicalization, as these operations may alter molecular identity.

Molecules that fail parsing or molecular identity verification are excluded consistently across all representations.

### 4.2 Duplicate and missing target handling

We identify duplicate molecules using their canonical isomeric SMILES and apply the following rules.

| Condition | Treatment |
|---|---|
| Identical structures and identical targets | Retain one observation. |
| Identical structures with complementary targets | Merge compatible observations. |
| Conflicting classification targets | Mask the conflicting target unless an authoritative correction is available. |
| Conflicting regression targets | Apply dataset-specific rules based on source investigation. |
| Missing targets | Exclude the missing observation from the corresponding target calculation. |
| No remaining observed targets | Exclude the molecule from the supervised dataset. |

Each retained molecular identity receives equal sample weight, regardless of its original number of occurrences.

### 4.3 Dataset-specific corrections

Certain datasets require additional preparation following the investigation of conflicting observations and source inconsistencies.

| Dataset | Treatment |
|---|---|
| ESOL | Average four apparent synonym pairs on the supplied logarithmic scale. Exclude two ambiguous stereochemical groups. |
| HIV | Exclude one molecule whose chemical structure changes during canonical SMILES conversion. |
| QM7 | Exclude three records containing erroneous molecular representations. |
| QM8 | Correct four duplicated property columns using the original authors' data. Mask four anomalous CC2 targets for one duplicate group and average compatible duplicate observations per target. |
| QM9 | Exclude 3,054 records identified by the original authors as having geometry inconsistencies. Average retained duplicate observations per target. |
| LOX | Retain 16 molecules with conflicting double-bond directions, leaving the affected stereochemistry unspecified. |

For ESOL, equivalence of the experimental conditions underlying the averaged measurements remains unverified.

### 4.4 Dataset sizes after preparation

The following table summarizes the molecular identity counts obtained from the preparation audits, before model-specific input compatibility restrictions.

| Dataset | Original records | After preparation | Reduction |
|---|---:|---:|---:|
| ESOL | 1,128 | 1,115 | 13 |
| FreeSolv | 642 | 642 | 0 |
| Lipophilicity | 4,200 | 4,200 | 0 |
| BACE | 1,513 | 1,513 | 0 |
| BBBP | 2,050 | 1,965 | 85 |
| HIV | 41,127 | 41,119 | 8 |
| ClinTox | 1,484 | 1,442 | 42 |
| SIDER | 1,427 | 1,427 | 0 |
| Tox21 | 7,831 | 7,823 | 8 |
| ToxCast | 8,597 | 8,579 | 18 |
| MUV | 93,087 | 93,087 | 0 |
| PCBA | 437,929 | 437,090 | 839 |
| QM7 | 6,834 | 6,831 | 3 |
| QM8 | 21,786 | 21,766 | 20 |
| QM9 | 133,885 | 130,744 | 3,141 |
| p53 | 1,309 | 1,309 | 0 |
| LOX | 1,414 | 1,414 | 0 |
| Sortase | 211 | 211 | 0 |
| RAS | 613 | 613 | 0 |

For datasets awaiting experimental execution, these counts remain subject to final preparation verification.

### 4.5 Target eligibility

Following dataset splitting, we determine target eligibility using predefined minimum observation requirements.

| Task | Minimum requirement in each training, validation and test partition |
|---|---|
| Classification | At least one positive and one negative observation |
| Classification — supplementary analysis | At least ten positive and ten negative observations |
| Regression | At least two observed values, with at least two distinct values in training |

For aggregated results across repetitions, a target must satisfy the corresponding eligibility requirements in all five repetitions.

Eligibility is determined before model evaluation and remains identical across representations and prediction tracks.

[↑ Back to contents](#contents)
{: .back-to-contents}

## 5. Embedding extraction

We extract molecular representations using the canonical isomeric SMILES generated during data preparation. All pretrained models remain frozen and operate in evaluation mode, without fine-tuning, random masking or SMILES augmentation.

Each representation method produces a single fixed-length numerical vector per molecule.

### 5.1 Model-specific extraction procedures

We define the extraction procedure individually for each model family according to its architecture.

| Model | Extraction procedure |
|---|---|
| Morgan | Generate the binary fingerprint using the configuration specified in Section 3.2. |
| CLAMP | Extract the raw output of the pretrained compound encoder using `encode_smiles`. |
| ChemBERTa | Mean pooling of final-layer SMILES token representations, excluding padding and special tokens. |
| MoLFormer | Use the native pooled output, excluding padding while retaining boundary tokens. |
| ChemFM | Extract the final normalized hidden state of the last SMILES-content token. |
| Chemformer | Mean pooling of final encoder representations, excluding padding and special tokens. |
| CheMeleon | Construct the molecular graph internally and extract the mean-aggregated representation before the prediction head. |

All neural embeddings retain their original dimensionality and native model normalization. We apply no additional per-molecule normalization, dimensionality reduction or learned projection during extraction.

### 5.2 Input compatibility and sequence length

Transformer-based models impose restrictions on the length of their tokenized inputs. We establish the following maximum sequence lengths, including any required special tokens.

| Model | Maximum tokens |
|---|---:|
| ChemBERTa-5M/10M/77M | 512 |
| ChemBERTa-100M | 510 |
| MoLFormer | 202 |
| ChemFM | 512 |
| Chemformer | 512 |
| Morgan, CLAMP and CheMeleon | Not applicable |

We do not truncate molecular strings. A molecule is considered unsupported by a primary model if it exceeds the predefined token limit or if tokenization fails to preserve its chemical information.

### 5.3 Common molecular coverage

To ensure fair comparisons, we retain a common population of molecules supported by all primary representations within each dataset.

Supplementary representations are evaluated on this same population without determining its composition.

The compatibility inspection of the four additional datasets identified the following exclusions due to the MoLFormer sequence-length limit.

| Dataset | After preparation | Excluded | Expected retained | Exclusion rate |
|---|---:|---:|---:|---:|
| p53 | 1,309 | 7 | 1,302 | 0.53% |
| LOX | 1,414 | 0 | 1,414 | 0.00% |
| Sortase | 211 | 0 | 211 | 0.00% |
| RAS | 613 | 111 | 502 | 18.11% |
| **Total** | **3,547** | **118** | **3,429** | **3.33%** |

These counts remain provisional until runtime compatibility verification. The substantial exclusion rate for RAS limits the interpretation of its results to the retained molecular population.

Technical extraction failures are investigated separately and do not automatically justify molecular exclusions.

### 5.4 Embedding storage and verification

Neural embeddings are extracted and stored using 32-bit floating-point precision (FP32). Morgan fingerprints are stored as exact binary values.

We verify the extracted representations for:

- Correct dimensionality and finite numerical values.
- Consistency across repeated extraction and model reloading.
- Independence from batch composition, ordering and padding.
- Correct correspondence between molecular identifiers and embedding rows.
- Exact preservation of values after storage and reloading.

Verified representations are cached and reused across prediction models, hyperparameter optimization trials and experimental repetitions.

Since extraction is frozen and independent of target values, embeddings can be generated before dataset splitting. Any subsequent preprocessing that estimates parameters from the dataset is performed within the appropriate training partition.

[↑ Back to contents](#contents)
{: .back-to-contents}

## 6. Dataset splitting

We evaluate each dataset using two splitting strategies to investigate predictive performance under different degrees of structural separation between training and test molecules.

### 6.1 Splitting strategies

| Strategy | Role | Objective |
|---|---|---|
| Grouped-random | Primary | Evaluate generalization to unseen molecules under a randomized group allocation. |
| Scaffold | Secondary | Evaluate generalization to molecules with previously unseen nonempty molecular scaffolds. |

Both strategies preserve predefined molecular groups to reduce structural leakage between partitions.

Results from the two splitting strategies are reported separately.

### 6.2 Molecular grouping

Before splitting, we identify related molecular structures that must remain within the same partition.

We establish grouping relationships based on:

- Stereochemical variants.
- Related fragment and charge forms under predefined conservative rules.
- Tautomeric relationships.

We combine overlapping relationships into connected groups. These groups constrain dataset splitting while preserving the original molecular representations and individual target values.

For scaffold splitting, we additionally group molecules sharing the same nonempty Bemis–Murcko scaffold, extracted using RDKit without chirality.

Molecules with empty scaffolds are retained under the existing molecular grouping rules. We report their performance separately where sufficient target observations are available.

### 6.3 Partition proportions

Both splitting strategies use the same intended partition proportions.

| Partition | Proportion | Purpose |
|---|---:|---|
| Training | 60% | Predictor training |
| Validation | 20% | Hyperparameter optimization and model selection |
| Test | 20% | Final performance evaluation |

We allocate molecular groups using a weighted greedy algorithm, processing larger groups first and randomly ordering groups of equal size.

The allocation procedure balances partition sizes and observed class counts for classification or observed label counts for regression. Numerical regression target values are never used for balancing.

Preserving molecular groups takes precedence over achieving exact partition proportions.

### 6.4 Experimental repetitions

We perform five predefined repetitions for each splitting strategy using random seeds 0, 1, 2, 3 and 4.

| Splitting strategy | Repetitions | Split seeds |
|---|---:|---|
| Grouped-random | 5 | 0–4 |
| Scaffold | 5 | 0–4 |
| **Total per dataset** | **10** | |

Each repetition constitutes a complete train-validation-test allocation. This procedure is known as repeated holdout evaluation. Test sets may overlap across repetitions.

We generate and save each split once, ensuring that all representations, prediction tracks and targets use identical molecular assignments within the corresponding repetition.

Before training, we verify partition integrity, molecular group separation, target eligibility and complete dataset coverage.

[↑ Back to contents](#contents)
{: .back-to-contents}

## 7. Downstream prediction

We train supervised prediction models using the extracted molecular representations as their sole input. All representations receive the same predictor choices and predefined optimization opportunities within each experimental track.

### 7.1 Prediction tracks

We evaluate two main prediction tracks and one supplementary track.

| Track | Predictors | Objective |
|---|---|---|
| Linear | Ridge or logistic regression | Evaluate linear accessibility of molecular information. |
| Main-flexible | Linear model, random forest, XGBoost and MLP | Evaluate predictive utility through validation-based predictor selection. |
| Supplementary SVM | RBF-SVC or RBF-SVR | Evaluate performance using nonlinear kernel-based predictors. |

The main-flexible track includes the linear predictor as a candidate, allowing simpler models to be selected when they achieve better validation performance.

The supplementary support vector machine (SVM) analysis is conducted independently and does not participate in main-flexible model selection.

### 7.2 Predictor families

| Predictor | Regression | Classification | Implementation |
|---|---|---|---|
| Linear | Ridge regression | L2-regularized logistic regression | NumPy and SciPy |
| Random forest | Random forest regressor | Random forest classifier | Scikit-learn |
| Gradient boosting | XGBoost regressor | XGBoost classifier | XGBoost |
| Neural network | Multilayer perceptron | Multilayer perceptron | PyTorch |
| Support vector machine | SVR | SVC | Scikit-learn |

We use the radial basis function (RBF) kernel for both support vector regression and classification.

Due to computational requirements, the supplementary SVM analysis is restricted to 13 predefined datasets.

| Collection | Included datasets |
|---|---|
| Core | ESOL, FreeSolv, Lipophilicity, BACE, BBBP, ClinTox, SIDER, Tox21 |
| Extended | QM7 |
| Additional | p53, LOX, Sortase, RAS |

### 7.3 Feature preprocessing

We apply predefined preprocessing procedures according to the predictor family and representation type.

| Predictor | Learned embeddings | Morgan fingerprints |
|---|---|---|
| Linear | Standardization | Unscaled binary values |
| Random forest | Unscaled | Unscaled binary values |
| XGBoost | Unscaled | Unscaled binary values |
| MLP | Standardization | Unscaled binary values |
| SVM | Standardization | Unscaled binary values |

Standardization consists of subtracting the training mean and dividing by the training population standard deviation for each feature.

We remove features that are exactly constant across the training molecules for all predictor families. Rare and near-constant features are retained.

All preprocessing statistics are estimated exclusively from the training partition during optimization and applied unchanged to validation data. They are recomputed using the combined training and validation partition during final refitting.

### 7.4 Target preprocessing and class imbalance

For regression tasks, we standardize each target using its observed training values. Predictions are transformed back to the original target scale before evaluation.

For classification tasks, we retain binary labels and consider two training-weight configurations.

| Weighting | Description |
|---|---|
| Uniform | Every observed training example receives equal weight. |
| Balanced | Each class contributes equally to the total training weight. |

The weighting configuration is selected during hyperparameter optimization. Validation and test metrics remain unweighted.

### 7.5 Multiple-target datasets

For datasets containing multiple targets, we train an independent predictor for each eligible target.

We select a shared predictor configuration across targets using the aggregated validation objective. Each target retains its own fitted model parameters and uses only its observed labels.

Configuration selection is performed separately for each representation, dataset, prediction track, splitting strategy and repetition.

[↑ Back to contents](#contents)
{: .back-to-contents}

## 8. Hyperparameter optimization

We use Optuna to optimize the hyperparameters of all downstream predictors. Each representation receives the same predefined search spaces, optimization procedures and computational budgets within each predictor family.

### 8.1 Optimization procedure

We conduct an independent Optuna study for each combination of:

- Dataset
- Molecular representation
- Predictor family
- Splitting strategy
- Repetition

Each trial evaluates one hyperparameter configuration using the training and validation partitions. For multiple-target datasets, the trial returns the aggregated validation score across eligible targets.

We use two optimization strategies.

| Strategy | Optuna sampler | Application |
|---|---|---|
| Exhaustive grid search | GridSampler | Linear predictors |
| Adaptive Bayesian optimization | TPESampler | Random forest, XGBoost, MLP and SVM |

For nonlinear predictors, we use the multivariate Tree-structured Parzen Estimator (TPE) algorithm, with 10 completed startup trials before adaptive sampling.

### 8.2 Search spaces and optimization budgets

| Predictor | Optimized hyperparameters | Regression trials | Classification trials |
|---|---|---:|---:|
| Linear | Regularization strength | 10 | 20 |
| Random forest | Maximum depth, minimum leaf size, feature subsampling | 30 | 30 |
| XGBoost | Tree depth, minimum child weight, regularization, learning rate, row and feature subsampling, maximum weight update for classification | 30 | 30 |
| MLP | Architecture, dropout, weight decay, learning rate | 30 | 30 |
| SVM | Regularization, kernel width, epsilon for regression | 30 | 30 |

Classification searches additionally include uniform and balanced class-weighting configurations.

The linear regularization grid contains ten logarithmically spaced values from $$10^{-6}$$ to $$10^3$$. All nonlinear search spaces and parameter distributions are predefined.

The resulting optimization budget per representation, dataset, splitting strategy and repetition is:

| Analysis | Regression | Classification |
|---|---:|---:|
| Linear | 10 | 20 |
| Additional main-flexible searches | 90 | 90 |
| Supplementary SVM, where applicable | 30 | 30 |
| **Maximum total** | **130** | **140** |

Linear search results are reused in the main-flexible track to avoid redundant computation.

Duplicate and failed nonlinear trials consume their allocated budget. We do not extend searches based on observed performance.

### 8.3 Early stopping

We disable Optuna's trial-pruning mechanism to ensure that candidate configurations receive the predefined evaluation opportunity.

We apply predictor-specific early stopping to XGBoost and MLP using the primary validation metric.

| Predictor | Maximum training duration | Early stopping patience |
|---|---:|---:|
| XGBoost | 2,000 boosting rounds | 100 rounds |
| MLP | 200 epochs | 20 epochs |

The best validation checkpoint is retained separately for each target.

### 8.4 Model selection

We select hyperparameter configurations using the predefined primary validation metric for each dataset.

| Datasets | Validation objective |
|---|---|
| ESOL, FreeSolv, Lipophilicity, p53, LOX, Sortase, RAS | Minimize RMSE |
| QM7, QM8, QM9 | Minimize MAE |
| BACE, BBBP, HIV, ClinTox, SIDER, Tox21, ToxCast | Maximize ROC-AUC |
| MUV, PCBA | Maximize average precision (AP) |

For multiple-target datasets, we assign equal weight to eligible targets. Regression errors are normalized by the corresponding training target standard deviation before aggregation.

A configuration is eligible for selection only if it produces valid results for every target in the predefined validation pool.

For the main-flexible track, we compare the best configurations from each predictor family and select the family with the best aggregated validation performance.

Exact ties between predictor families are resolved using the following predefined priority.

1. Linear predictor
2. Random forest
3. XGBoost
4. MLP

All selection decisions use unrounded validation scores. Test performance remains unavailable throughout optimization.

[↑ Back to contents](#contents)
{: .back-to-contents}

## 9. Final training and evaluation

### 9.1 Final model refitting

After hyperparameter optimization and model selection, we retrain the selected predictors from scratch using the combined training and validation partitions, corresponding to approximately 80% of the available molecules.

All selected hyperparameters remain fixed throughout final training.

| Predictor | Final training procedure |
|---|---|
| Linear | Refit using the selected regularization strength. |
| Random forest | Train a new forest containing 500 trees with the selected configuration. |
| XGBoost | Train for the optimal number of boosting rounds identified during validation. |
| MLP | Train for the optimal number of epochs identified during validation. |
| SVM | Refit using the selected kernel and regularization parameters. |

For XGBoost and MLP, the optimal training duration is determined separately for each target during optimization. Early stopping is disabled during final refitting.

All preprocessing statistics, regression target transformations and applicable class weights are recomputed using the combined training and validation partition.

### 9.2 Test evaluation

We generate predictions for the held-out test molecules using the final fitted predictors.

Test performance is calculated only after model selection, final refitting and prediction generation have been completed across the predefined experimental comparison, with any unresolved failures formally documented.

We retain individual molecular predictions and their corresponding target values to support statistical analysis and independent verification.

### 9.3 Evaluation metrics

We report two evaluation metrics for each prediction task.

| Task | Metric | Abbreviation | Preferred direction |
|---|---|---|---|
| Regression | Root mean squared error | RMSE | Lower |
| Regression | Mean absolute error | MAE | Lower |
| Classification | Area under the receiver operating characteristic curve | ROC-AUC | Higher |
| Classification | Average precision | AP | Higher |

Both metrics are calculated using the same final predictions. The primary metric for each dataset follows Section 8.4.

Regression predictions are converted back to the original target scale before evaluation. Classification metrics are calculated using continuous prediction scores without classification thresholds. Average precision is calculated using the non-interpolated definition.

### 9.4 Result aggregation

For multiple-target datasets, we calculate each metric separately for every eligible target and subsequently compute their unweighted arithmetic mean.

For multiple-target regression datasets, we normalize each target's error using its standard deviation from the original training partition before aggregation. Individual target errors remain available in their original units.

Across the five experimental repetitions, we report:

- All five individual scores.
- Arithmetic mean.
- Sample standard deviation.

Results are reported separately for each representation, prediction track, splitting strategy and evaluation metric.

We require all predefined target and repetition scores to be available for a complete aggregate result. Incomplete results are explicitly identified, together with the reason for the missing observations.

[↑ Back to contents](#contents)
{: .back-to-contents}

## 10. Statistical analysis

We evaluate performance differences between molecular representations using paired comparisons, statistical significance tests and confidence intervals.

All formal comparisons and statistical procedures are predefined before accessing the corresponding test results.

### 10.1 Paired comparisons

We conduct two types of comparisons.

- **Baseline comparisons.** Each learned representation is compared against Morgan fingerprints.
- **Within-family comparisons.** Selected checkpoints belonging to the same model family are compared according to Section 3.4.

Comparisons use identical test molecules, targets, prediction tracks, splitting strategies and repetitions.

We define performance differences so that positive values indicate an improvement of representation B over representation A.

| Metric | Performance difference |
|---|---|
| RMSE, MAE | Score(A) − Score(B) |
| ROC-AUC, AP | Score(B) − Score(A) |

For each comparison, we retain all five paired differences, their arithmetic mean and sample standard deviation.

### 10.2 Statistical significance testing

For ESOL and the four additional regression datasets, we use the **two-sided Nadeau–Bengio corrected resampled paired t-test** on RMSE differences.

The correction accounts approximately for the dependence introduced by overlapping training and test sets across repeated splits.

| Parameter | Specification |
|---|---|
| Null hypothesis | Zero expected paired performance difference |
| Number of repetitions | 5 |
| Degrees of freedom | 4 |
| Significance level | 0.05 |
| Alternative hypothesis | Two-sided |
| Confidence level | 95% |

We calculate the corrected standard error as:

$$
SE_{\mathrm{corrected}} =
\sqrt{\left(\frac{1}{R}+\bar{q}\right)s_d^2}
$$

where $$R$$ is the number of repetitions, $$s_d^2$$ is the sample variance of the paired differences and $$\bar{q}$$ is the average ratio of test observations to final refitting observations.

The test statistic is calculated as:

$$
t=\frac{\bar{d}}{SE_{\mathrm{corrected}}}
$$

where $$\bar{d}$$ is the mean paired performance difference.

The procedure is approximate, particularly given the limited number of repetitions and the structural dependence introduced by molecular grouping.

### 10.3 Multiple-comparison correction

We apply the Holm step-down correction to control the family-wise error rate at 0.05 within each predefined hypothesis family.

We distinguish between two categories of statistical comparisons.

| Category | Scope |
|---|---|
| Main | Predefined primary representation comparisons using grouped-random splitting and the linear or main-flexible track |
| Exploratory | Supplementary representation comparisons, SVM comparisons, scaffold comparisons and separately designated extensions |

The adopted hypothesis families are:

| Experiment | Main tests | Exploratory tests |
|---|---:|---:|
| Original ESOL benchmark | 20 | 142 |
| CheMeleon ESOL extension | — | 6 |
| p53, LOX, Sortase and RAS combined | 88 | 584 |

The four additional datasets share a common multiple-comparison correction within each category. The CheMeleon ESOL extension retains its own exploratory correction family, preserving the original ESOL analysis.

A comparison is considered statistically significant when its Holm-adjusted p-value is less than or equal to 0.05.

Unavailable comparisons retain their position in the predefined correction family to prevent reductions in the number of planned hypotheses.

### 10.4 Confidence intervals and bootstrap analysis

We report approximate 95% confidence intervals for the mean paired performance difference using the corrected standard error.

Additionally, we conduct a paired group-based bootstrap analysis for each repetition.

| Parameter | Specification |
|---|---|
| Bootstrap samples | 10,000 |
| Confidence level | 95% |
| Interval method | Bias-corrected and accelerated (BCa) |
| Resampling unit | Complete molecular groups, including scaffold constraints where applicable |

Bootstrap intervals quantify uncertainty conditional on the fitted predictors and held-out test groups. They provide supplementary evidence without introducing additional significance tests.

Confidence intervals are pointwise and unadjusted for multiple comparisons. Formal significance decisions rely exclusively on Holm-adjusted p-values.

### 10.5 Model rankings and overall comparisons

We rank representations using their mean primary test metric across the five repetitions.

The following rules apply:

- The best-performing representation receives rank 1.
- Exact ties receive the average of their occupied rank positions.
- Rankings use unrounded scores.
- Primary and supplementary representations are ranked separately.
- Each dataset contributes equally to the average rank within its collection.
- Official rankings require complete results for all scheduled representations in the corresponding ranking group.

We also report numerical wins, ties, losses and unavailable comparisons against Morgan alongside statistically significant improvements and deteriorations.

Rankings and comparison summaries remain separate across dataset collections, task types, prediction tracks and splitting strategies.

Statistical significance does not determine rank order, and a nonsignificant difference does not establish equivalence between representations.

[↑ Back to contents](#contents)
{: .back-to-contents}

## 11. Reproducibility

We establish predefined reproducibility requirements to ensure that experimental results can be independently verified and reproduced under the recorded computational environment.

### 11.1 Random seed management

We use a predefined seed assignment system to control randomness throughout the benchmark.

| Component | Seed policy |
|---|---|
| Dataset splitting | Fixed seeds 0, 1, 2, 3 and 4 |
| Master seed | 20261117 |
| Optuna optimization | Separate seeds per dataset, predictor family, splitting strategy and repetition |
| Predictor training | Separate seeds per target, predictor family, repetition, training phase and random process |
| Embedding extraction | Fixed seeds where required by the architecture |
| Bootstrap analysis | Shared resampling seeds across matched comparisons |

Corresponding experiments across molecular representations receive paired seeds to ensure comparable stochastic conditions.

All seed assignments are generated deterministically and recorded before execution. We do not select seeds based on predictive performance.

### 11.2 Computational environment

We record and fix the computational environment used for each experiment, including:

- Python and software package versions.
- Model checkpoints, tokenizer versions and source code revisions.
- CPU and GPU hardware specifications.
- CUDA versions and numerical precision settings.
- Thread counts, batch sizes and deterministic execution settings.

Where model dependencies require different software environments, we verify each environment independently.

### 11.3 Experimental records

We preserve detailed experimental information throughout the benchmark.

| Category | Recorded information |
|---|---|
| Datasets | Original and processed data, molecular identifiers, exclusions, target values and masks |
| Splits | Training, validation and test memberships, molecular groups and seeds |
| Representations | Embeddings, fingerprints, checkpoint identities and extraction settings |
| Optimization | Optuna studies, hyperparameters, trial histories, validation scores and molecule-level validation predictions |
| Training | Learning curves, stopping criteria, convergence information and selected training durations |
| Final models | Fitted predictors, preprocessing transformations and selected configurations |
| Predictions | Full-precision test predictions, actual targets and molecular identifiers |
| Statistical analysis | Paired differences, p-values, adjusted p-values, confidence intervals, bootstrap samples and rankings |
| Computational resources | Execution times, memory consumption, hardware assignments, interruptions and failures |

These records allow us to trace reported results back to individual molecular predictions and experimental configurations.

### 11.4 Verification and quality control

We require the following verification procedures for new experiments.

| Verification | Requirement |
|---|---|
| Embedding reproducibility | Evaluate a predefined panel of up to 64 molecules per extraction configuration under multiple batching and loading conditions. |
| Predictor reproducibility | Repeat representative training procedures three times in independent processes under identical execution conditions. |
| Optimization recovery | Verify that interrupted Optuna studies resume with the same trial sequence, budget accounting and model selection. |
| Model verification | Reload saved final models and reproduce their stored predictions. |
| Numerical verification | Independently recalculate evaluation metrics and statistical results from saved predictions. |
| Archive verification | Verify the completeness and integrity of experimental files and their backups using checksums. |

Neural embedding verification permits predefined numerical tolerances. Morgan fingerprints and downstream predictor replay under identical validated execution conditions require exact numerical agreement.

These checks establish reproducibility within the validated computational environment. Identical numerical behavior across different hardware and software platforms is not assumed.

### 11.5 Protocol versioning and corrections

Each experiment is associated with a specific protocol version, dataset version, model inventory and statistical analysis plan.

We preserve historical experimental records and document subsequent methodological changes through versioned amendments.

When an implementation error affects experimental results, we correct the error and repeat all affected computations consistently, preserving the original evidence.

We distinguish between completed training, completed scoring, numerical verification, reproducibility verification and archival verification. An experiment is considered finalized only after all applicable verification and reporting requirements have been satisfied.

[↑ Back to contents](#contents)
{: .back-to-contents}

## Appendix A. Predictor settings and hyperparameter search spaces

This appendix specifies the hyperparameter search spaces, sampling distributions and fixed training settings used throughout the benchmark.

Categorical parameters are selected from predefined sets of values. Continuous parameters marked as logarithmic are sampled on a logarithmic scale.

### A.1 Linear predictors

We use ridge regression for regression tasks and L2-regularized logistic regression for classification tasks.

#### Optimized hyperparameters

| Hyperparameter | Search space | Distribution |
|---|---|---|
| Regularization strength ($$\lambda$$) | $$10^{-6}, 10^{-5}, 10^{-4}, 10^{-3}, 10^{-2}, 10^{-1}, 1, 10, 100, 1000$$ | Exhaustive grid |
| Class weighting | Uniform, Balanced | Exhaustive grid |

#### Fixed settings

| Parameter | Ridge regression | Logistic regression |
|---|---|---|
| Solver | SVD | L-BFGS-B |
| Regularization | L2 | L2 |
| Intercept | Unpenalized | Unpenalized |
| Numerical precision | Float64 | Float64 |
| Maximum iterations | Direct solver | 2,000 |
| Maximum accepted absolute gradient | $$10^{-8}$$ | $$10^{-6}$$ |
| Trial budget | 10 | 20 |

Regularization is defined using the mean training loss, ensuring a consistent penalty convention across datasets of different sizes.

### A.2 Random forest

#### Optimized hyperparameters

| Hyperparameter | Search space | Distribution |
|---|---|---|
| Maximum tree depth | 8, 16, 32, Unlimited | Categorical |
| Minimum samples per leaf | 1, 2, 5, 10, 20 | Categorical |
| Maximum features per split | `sqrt`, 0.1, 0.3, 1.0 | Categorical |
| Class weighting | Uniform, Balanced | Categorical |

#### Fixed settings

| Parameter | Value |
|---|---|
| Number of trees | 500 |
| Bootstrap sampling | Enabled |
| Bootstrap sample size | 100% of available training observations |
| Minimum samples per split | 2 |
| Classification criterion | Gini impurity |
| Regression criterion | Squared error |
| Out-of-bag evaluation | Disabled |
| Trial budget | 30 |

### A.3 XGBoost

#### Optimized hyperparameters

| Hyperparameter | Search space | Distribution |
|---|---|---|
| `max_depth` | 2, 4, 6, 8 | Categorical |
| `min_child_weight` | 0.1, 1, 5, 10, 20 | Categorical |
| `reg_lambda` | 0, 0.01, 0.1, 1, 10, 100 | Categorical |
| `learning_rate` | \[0.01, 0.3\] | Logarithmic |
| `subsample` | 0.6, 0.8, 1.0 | Categorical |
| `colsample_bytree` | 0.5, 0.8, 1.0 | Categorical |
| `max_delta_step` | 0, 1, 5 | Categorical, classification only |
| Class weighting | Uniform, Balanced | Categorical |

#### Fixed settings

| Parameter | Value |
|---|---|
| Booster | `gbtree` |
| Tree construction method | Histogram |
| Growth policy | Depthwise |
| Maximum histogram bins | 256 |
| L1 regularization (`reg_alpha`) | 0 |
| Minimum split gain (`gamma`) | 0 |
| Regression `max_delta_step` | 0 |
| Classification objective | Binary logistic |
| Regression objective | Squared error |
| Maximum boosting rounds | 2,000 |
| Early stopping patience | 100 rounds |
| Trial budget | 30 |

### A.4 Multilayer perceptron (MLP)

#### Optimized hyperparameters

| Hyperparameter | Search space | Distribution |
|---|---|---|
| Hidden-layer architecture | \[128\], \[256\], \[512\], \[128,128\], \[256,256\], \[512,512\] | Categorical |
| Dropout probability | 0, 0.1, 0.3 | Categorical |
| Weight decay | $$0, 10^{-6}, 10^{-5}, 10^{-4}, 10^{-3}, 10^{-2}, 10^{-1}$$ | Categorical |
| Learning rate | $$[10^{-5}, 10^{-2}]$$ | Logarithmic |
| Class weighting | Uniform, Balanced | Categorical |

#### Fixed settings

| Parameter | Value |
|---|---|
| Hidden-layer activation | ReLU |
| Output dimensions | 1 |
| Output activation | None |
| Optimizer | AdamW |
| Optimizer betas | 0.9, 0.999 |
| Optimizer epsilon | $$10^{-8}$$ |
| Batch size | 256 |
| Classification loss | Binary cross-entropy with logits |
| Regression loss | Mean squared error |
| Hidden-layer initialization | Kaiming uniform |
| Output-layer initialization | Xavier uniform |
| Bias initialization | Zero |
| Batch normalization | Disabled |
| Learning rate scheduling | Disabled |
| Gradient clipping | Disabled |
| Maximum epochs | 200 |
| Early stopping patience | 20 epochs |
| Trial budget | 30 |

Weight decay is applied exclusively to weight matrices. The final incomplete batch is retained during training.

### A.5 Support vector machines

We use support vector classification (SVC) and support vector regression (SVR) with the radial basis function kernel.

#### Optimized hyperparameters

| Hyperparameter | Search space | Distribution |
|---|---|---|
| Regularization strength ($$\lambda$$) | $$[10^{-6}, 10^{2}]$$ | Logarithmic |
| Gamma multiplier ($$m$$) | $$[2^{-10}, 2^{10}]$$ | Logarithmic |
| Epsilon ($$\epsilon$$) | 0, 0.01, 0.05, 0.1, 0.2, 0.5 | Categorical, regression only |
| Class weighting | Uniform, Balanced | Categorical, classification only |

The regularization parameter supplied to the implementation is calculated as:

$$
C=\frac{1}{\lambda n}
$$

where $$n$$ is the number of observed training labels for the corresponding target.

The kernel parameter is calculated as:

$$
\gamma=\frac{m}{\sum_{j=1}^{d}\operatorname{Var}(X_j)}
$$

where $$d$$ is the number of retained features and the variances are calculated across the preprocessed training inputs using the population variance convention.

#### Fixed settings

| Parameter | Value |
|---|---|
| Kernel | RBF |
| Solver tolerance | 0.001 |
| Maximum iterations | 1,000,000 |
| Shrinking heuristic | Enabled |
| Kernel cache size | 1,024 MB |
| Probability estimation | Disabled |
| Trial budget | 30 |

### A.6 Optuna configuration

| Parameter | Linear predictors | Nonlinear predictors |
|---|---|---|
| Optuna version | 4.2.1 | 4.2.1 |
| Sampler | GridSampler | TPESampler |
| Multivariate sampling | Not applicable | Enabled |
| Startup trials | Not applicable | 10 |
| Expected improvement candidates | Not applicable | 24 |
| Trial pruning | Disabled | Disabled |
| Concurrent trials per study | 1 | 1 |
| Regression budget | 10 | 30 |
| Classification budget | 20 | 30 |

Independent studies may execute in parallel. Trials within each study execute sequentially to preserve the sampler's adaptive history and reproducibility.

### A.7 Hyperparameter tie-breaking rules

When multiple configurations produce exactly equal unrounded validation scores within the same predictor family, we apply the following predefined priorities.

| Predictor | First preference | Second preference |
|---|---|---|
| Linear | Larger regularization strength | Uniform class weighting |
| Random forest | Smaller maximum depth | Larger minimum leaf size |
| XGBoost | Smaller maximum depth | Larger L2 regularization |
| MLP | Fewer trainable parameters | Larger weight decay |
| SVM | Larger regularization strength ($$\lambda$$) | Smaller gamma multiplier |

For remaining classification ties, uniform class weighting is preferred over balanced weighting. Any unresolved ties are resolved deterministically using the lexicographic ordering of the canonical hyperparameter configurations.

Class-weighting options throughout this appendix apply exclusively to classification tasks.

[↑ Back to contents](#contents)
{: .back-to-contents}

---

**[Read the ESOL benchmark results →](./esol-results.html)**
