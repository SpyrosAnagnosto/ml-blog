---
layout: default
title: "Benchmarking Molecular Embeddings on ESOL: Do Foundation Models Outperform Morgan Fingerprints?"
math: true
---

<style>
main h1 { margin-top: 12px; }
main h2, main h3 { scroll-margin-top: 20px; }
main h2 { border-top: 1px solid #dfe5e9; margin-top: 38px; padding-top: 28px; }
main h4 { font: 700 18px/1.4 Arial, sans-serif; margin-bottom: 12px; }
main .results-lead { color: #294d60; font: 1.08em/1.55 Georgia, serif; margin: 18px 0; }
main .results-nav { font: 16px/1.5 Arial, sans-serif; margin: 28px 0; }
main .results-nav summary { font-weight: 700; color: #295769; cursor: pointer; }
main .results-nav ol { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 7px 30px; padding-left: 26px; }
main .results-nav .appendix { list-style-type: upper-alpha; }
main .results-nav a, main .return-top { color: #16668b; }
main .return-top { font: 600 14px/1.5 Arial, sans-serif; }
main .return-top + h2 { margin-top: 18px; }
main blockquote { font-style: normal; color: #294d60; border-color: #146674; }
main blockquote li { margin: .4em 0; }
main figure { max-width: 100%; }
main figcaption { color: #344f60; }
main table {
  display: block;
  max-width: 100%;
  overflow-x: auto;
  border-collapse: collapse;
  font: 16px/1.5 Arial, sans-serif;
  margin: 20px 0 28px;
}
main th, main td {
  border: 1px solid #dfe5e9;
  padding: 9px 11px;
  text-align: left;
  vertical-align: top;
  font-variant-numeric: tabular-nums;
}
main th { background: #edf4f6; color: #294d60; }
main tr:nth-child(even) td { background: #f7fafb; }
main td[style*="right"] { white-space: nowrap; }
main mjx-container[display="true"] { overflow-x: auto; overflow-y: hidden; padding: 8px 0; }
@media (max-width: 620px) {
  main { padding: 0 16px; }
  main h1 { font-size: clamp(26px, 7vw, 32px); }
  main h2 { font-size: 24px; }
  main h3 { font-size: 21px; }
  main table { font-size: 15px; }
  main th, main td { padding: 7px 8px; }
  main .results-nav ol { grid-template-columns: 1fr; }
  main table:has(th:nth-child(4)) :is(th,td):first-child { position: sticky; left: 0; box-shadow: 1px 0 #dfe5e9; }
  main table:has(th:nth-child(4)) tr:nth-child(odd) td:first-child { background-color: white; }
  main #a1-available-results + table thead { position: absolute; width: 1px; height: 1px; overflow: hidden; clip-path: inset(50%); }
  main #a1-available-results + table tbody { display: block; }
  main #a1-available-results + table tr { display: grid; grid-template-columns: minmax(0, 1fr) max-content; border-top: 1px solid #dfe5e9; }
  main #a1-available-results + table td { border: 0; }
  main #a1-available-results + table td:nth-child(2) { color: #455d6d; font-size: 13px; }
  main #a1-available-results + table td:nth-child(2)::after { content: " records"; }
  main #a1-available-results + table td:last-child { grid-column: 1 / -1; padding-top: 1px; padding-bottom: 12px; }
  main #a1-available-results + table code { background: none; padding: 0; font-size: 12px; }
  main table:has(th:nth-child(3)) td:first-child { min-width: 92px; }
  main :not(pre) > code { overflow-wrap: anywhere; }
  main blockquote { padding-left: 12px; }
  main blockquote ul { padding-left: 20px; }
}
</style>

# Benchmarking Molecular Embeddings on ESOL: Do Foundation Models Outperform Morgan Fingerprints?

<p class="results-lead">All 14 pretrained representations in the original benchmark had lower mean test error than Morgan fingerprints in every condition. Seven of the 84 improvements remained statistically significant after Holm correction.</p>

<details class="results-nav" id="contents">
  <summary>Contents</summary>
  <ol>
    <li><a href="#1-introduction">Introduction</a></li>
    <li><a href="#2-experimental-setup">Experimental setup</a></li>
    <li><a href="#3-overall-results">Overall results</a></li>
    <li><a href="#4-foundation-models-vs-morgan-fingerprints">Comparisons with Morgan</a></li>
    <li><a href="#5-does-the-downstream-predictor-matter">Downstream predictors</a></li>
    <li><a href="#6-does-the-splitting-strategy-matter">Splitting strategies</a></li>
    <li><a href="#7-do-model-size-and-pretraining-matter">Model size and pretraining</a></li>
    <li><a href="#8-are-the-performance-differences-statistically-significant">Statistical significance</a></li>
    <li><a href="#9-extending-the-benchmark-with-chemeleon">CheMeleon extension</a></li>
    <li><a href="#10-discussion-and-limitations">Discussion and limitations</a></li>
    <li><a href="#11-conclusions">Conclusions</a></li>
    <li class="appendix" value="1"><a href="#appendix-a-supplementary-results">Supplementary results and data</a></li>
  </ol>
</details>

## 1. Introduction

How much can we learn about a molecule’s solubility from its structure alone? We evaluated pretrained molecular representations on **ESOL (Estimated Solubility)**, a MoleculeNet dataset of experimental aqueous solubility measurements.

Given a molecule’s SMILES string, we predict the base-10 logarithm of its solubility in mol/L.

We compare two ways to turn that string into a numerical input. A Morgan fingerprint records which local chemical patterns occur in the molecule. A pretrained model produces a vector called an embedding. We freeze the model and train downstream predictors on those vectors, giving the Morgan baseline the same predictor choices.

We investigate five questions.

- Do pretrained molecular embeddings outperform Morgan fingerprints?
- How much does the choice of downstream predictor affect performance?
- How does performance change under different molecular splitting strategies?
- Do larger models and larger pretraining datasets lead to better representations?
- Are the observed performance differences statistically significant?

We describe the experimental design in [Molecular Embedding Benchmark Methods](https://spyrosanagnosto.github.io/ml-blog/benchmark-methods.html). Readers unfamiliar with the dataset can also consult [Inside ESOL: Exploring Molecular Solubility](https://spyrosanagnosto.github.io/ml-blog/esol-audit.html).

> **Key findings**
>
> - Chemformer achieved the lowest mean RMSE across all six combinations of splitting strategy and prediction track in the original benchmark.
> - Chemformer Large reduced grouped-random main-flexible RMSE by approximately **43%** compared with Morgan fingerprints.
> - Five of the 20 main statistical comparisons and two of the 142 exploratory comparisons reached statistical significance after Holm correction.
> - In a separate exploratory experiment, CheMeleon significantly outperformed Morgan fingerprints in all six evaluated conditions.
> - Increasing model size did not consistently improve predictive performance.

<p class="return-top"><a href="#contents">Back to contents</a></p>

## 2. Experimental setup

We started with 1,128 ESOL records. We merged five duplicate pairs with matching measurements, averaged four synonym pairs on the log scale and excluded two ambiguous pairs. All representations were evaluated on the same **1,115 molecules**.

### 2.1 Molecular representations

The original benchmark includes 15 molecular representations. CheMeleon was subsequently evaluated in a separate experiment using the same molecules and data splits.

| Model family | Checkpoints | Representations |
|---|---|---:|
| Morgan fingerprints | Radius 2, 2,048 bits | 1 |
| CLAMP | PretrainedCLAMP | 1 |
| ChemBERTa | 5M, 10M, 77M and 100M MLM | 4 |
| ChemBERTa | 5M, 10M and 77M MTR | 3 |
| MoLFormer | XL-both-10pct, c3-1.1B | 2 |
| ChemFM | 1B, 3B | 2 |
| Chemformer | Combined Base, Combined Large | 2 |
| CheMeleon | chemeleon_mp.pt | 1 |
| **Total including the extension** | | **16** |

We keep all pretrained models frozen. Each downstream predictor receives only the embedding or fingerprint derived from SMILES. We never supply other columns from ESOL, including its existing solubility predictions.

### 2.2 Dataset splitting

We evaluate two splitting strategies.

- **Grouped-random splitting** randomly assigns molecular groups to partitions.
- **Scaffold splitting** also keeps molecules with the same nonempty Bemis–Murcko scaffold in the same partition. A scaffold captures the rings and the linkers connecting them.

Of the 1,115 molecules, 315 are acyclic and have empty scaffolds. We retain them under the molecular grouping rules. Across the five scaffold test sets, 54–72 of the 223 molecules are acyclic. The scores therefore reflect both acyclic molecules and molecules with previously unseen ring scaffolds.

Each splitting strategy is repeated five times using different random seeds.

| Partition | Molecules | Percentage |
|---|---:|---:|
| Training | 669 | 60% |
| Validation | 223 | 20% |
| Test | 223 | 20% |

All representations use identical partitions for each repetition, enabling direct paired comparisons.

### 2.3 Downstream prediction

Each representation is evaluated through three prediction tracks.

| Track | Predictors |
|---|---|
| Linear | Ridge regression |
| Main-flexible | Ridge regression, random forest, XGBoost and a multilayer perceptron (MLP) |
| SVR | Support vector regression with an RBF kernel |

For each representation, split and repetition, we use Optuna to evaluate 10 ridge settings and budget 30 trials for each other predictor family. The linear and main-flexible tracks share the same ridge search.

For the main-flexible track, we select the predictor with the lowest validation RMSE. We refit each selected configuration on the 892 training and validation molecules before scoring the 223 held-out test molecules.

### 2.4 Evaluation metrics

We report two regression metrics.

- **Root Mean Squared Error (RMSE)** — our primary metric, which penalizes larger prediction errors more heavily.
- **Mean Absolute Error (MAE)** — our secondary metric, which measures the average absolute prediction error.

Lower values indicate better predictive performance for both metrics.

Results are reported as the **mean ± standard deviation across five repetitions**. Statistical significance testing is conducted on paired RMSE differences.

<p class="return-top"><a href="#contents">Back to contents</a></p>

## 3. Overall results

We begin by examining the predictive performance of the 15 molecular representations included in the original ESOL benchmark. CheMeleon is presented separately in Section 9.

The tables in this section report **mean test RMSE ± sample standard deviation** across five repetitions. Lower values indicate better performance, and the lowest mean RMSE in each column is highlighted in bold.

### 3.1 Primary representations

The primary evaluation includes Morgan fingerprints and seven pretrained molecular representations.

#### Grouped-random splitting

| Representation | Linear | Main-flexible | SVR |
|---|---:|---:|---:|
| Morgan | 1.195 ± 0.121 | 1.072 ± 0.092 | 1.070 ± 0.090 |
| ChemBERTa 100M-MLM | 0.996 ± 0.073 | 0.987 ± 0.074 | 0.993 ± 0.105 |
| MoLFormer XL-both-10pct | 0.795 ± 0.028 | 0.740 ± 0.036 | 0.725 ± 0.027 |
| MoLFormer c3-1.1B | 0.789 ± 0.018 | 0.725 ± 0.071 | 0.742 ± 0.029 |
| ChemFM 1B | 0.952 ± 0.060 | 0.951 ± 0.080 | 0.929 ± 0.068 |
| ChemFM 3B | 0.972 ± 0.053 | 0.949 ± 0.070 | 0.920 ± 0.051 |
| Chemformer Base | 0.659 ± 0.024 | 0.620 ± 0.048 | **0.640 ± 0.059** |
| Chemformer Large | **0.651 ± 0.039** | **0.611 ± 0.041** | 0.651 ± 0.062 |

#### Scaffold splitting

| Representation | Linear | Main-flexible | SVR |
|---|---:|---:|---:|
| Morgan | 1.351 ± 0.152 | 1.276 ± 0.069 | 1.265 ± 0.111 |
| ChemBERTa 100M-MLM | 1.174 ± 0.154 | 1.112 ± 0.106 | 1.180 ± 0.169 |
| MoLFormer XL-both-10pct | 0.898 ± 0.043 | 0.928 ± 0.159 | 0.820 ± 0.006 |
| MoLFormer c3-1.1B | 0.890 ± 0.035 | 0.894 ± 0.061 | 0.819 ± 0.027 |
| ChemFM 1B | 1.082 ± 0.170 | 1.142 ± 0.123 | 1.066 ± 0.124 |
| ChemFM 3B | 1.033 ± 0.091 | 1.122 ± 0.107 | 1.004 ± 0.126 |
| Chemformer Base | **0.693 ± 0.029** | 0.694 ± 0.068 | **0.676 ± 0.028** |
| Chemformer Large | 0.720 ± 0.039 | **0.687 ± 0.060** | 0.683 ± 0.057 |

**Chemformer emerges as the strongest model family**, achieving the lowest mean RMSE across all six evaluation conditions. Both checkpoints perform consistently well, with relatively small differences between them.

MoLFormer follows, outperforming both ChemFM checkpoints and ChemBERTa 100M-MLM across all six conditions.

Every primary pretrained representation achieves a lower mean RMSE than Morgan fingerprints in every evaluated condition.

### 3.2 Supplementary representations

The supplementary evaluation includes CLAMP and the six smaller ChemBERTa checkpoints.

These representations are reported separately because of potential pretraining overlap for CLAMP and documented tokenizer limitations for the smaller ChemBERTa checkpoints. They follow the same experimental procedure as the primary representations.

#### Grouped-random splitting

| Representation | Linear | Main-flexible | SVR |
|---|---:|---:|---:|
| CLAMP | 0.805 ± 0.075 | 0.752 ± 0.070 | 0.803 ± 0.084 |
| ChemBERTa 5M-MLM | 0.829 ± 0.019 | 0.722 ± 0.030 | 0.757 ± 0.031 |
| ChemBERTa 10M-MLM | 0.864 ± 0.040 | 0.747 ± 0.047 | 0.760 ± 0.046 |
| ChemBERTa 77M-MLM | 0.891 ± 0.038 | 0.764 ± 0.016 | 0.768 ± 0.026 |
| ChemBERTa 5M-MTR | **0.716 ± 0.061** | 0.668 ± 0.037 | 0.694 ± 0.049 |
| ChemBERTa 10M-MTR | 0.735 ± 0.039 | **0.666 ± 0.020** | **0.687 ± 0.031** |
| ChemBERTa 77M-MTR | 0.757 ± 0.039 | 0.692 ± 0.051 | 0.709 ± 0.036 |

#### Scaffold splitting

| Representation | Linear | Main-flexible | SVR |
|---|---:|---:|---:|
| CLAMP | 0.914 ± 0.035 | 0.966 ± 0.089 | 0.897 ± 0.058 |
| ChemBERTa 5M-MLM | 0.978 ± 0.037 | 0.800 ± 0.059 | 0.884 ± 0.050 |
| ChemBERTa 10M-MLM | 0.936 ± 0.064 | 0.818 ± 0.055 | 0.795 ± 0.055 |
| ChemBERTa 77M-MLM | 0.898 ± 0.054 | 0.812 ± 0.104 | 0.845 ± 0.029 |
| ChemBERTa 5M-MTR | 0.806 ± 0.045 | 0.785 ± 0.084 | 0.801 ± 0.046 |
| ChemBERTa 10M-MTR | **0.783 ± 0.050** | **0.751 ± 0.066** | **0.795 ± 0.052** |
| ChemBERTa 77M-MTR | 1.307 ± 0.720 | 1.216 ± 0.596 | 0.952 ± 0.266 |

*Best-performing representations are determined using unrounded scores. The two SVR results displayed as 0.795 differ by approximately 0.0002.*

Among the supplementary representations, **ChemBERTa 10M-MTR** achieves the lowest mean RMSE in five of the six evaluation conditions.

The MTR checkpoints generally outperform their corresponding MLM counterparts. However, ChemBERTa 77M-MTR exhibits unusually high variability under scaffold splitting, particularly with linear and main-flexible prediction. We examine this behavior in Section 6.

### 3.3 Performance overview

<figure style="margin: 2rem 0;">
  <picture>
    <source media="(max-width: 620px)" type="image/svg+xml" srcset="./assets/esol/figure-1-rmse-mobile.svg">
    <source type="image/svg+xml" srcset="./assets/esol/figure-1-rmse.svg">
    <img src="./assets/esol/figure-1-rmse.png" alt="ESOL heatmap. Chemformer Base or Large has the lowest primary RMSE in all six conditions. ChemBERTa 10M-MTR leads the supplementary group in five conditions and 5M-MTR in one." style="display: block; width: 100%; height: auto;">
  </picture>
  <figcaption style="margin-top: 0.75rem; font-size: 0.9em; line-height: 1.5;"><em>Figure 1. Mean test RMSE across five repetitions for all 15 representations in the original ESOL benchmark. Darker cells indicate lower prediction errors. Diamonds identify the best-performing representation within each evaluation group and condition.</em></figcaption>
</figure>

Three observations stand out.

- **Chemformer consistently achieves the lowest prediction errors.**
- Several smaller ChemBERTa checkpoints outperform substantially larger pretrained models.
- Scaffold splitting generally increases prediction errors, although the magnitude varies considerably between representations.

These observations describe numerical performance. Whether the observed differences are statistically significant is examined in Section 8.

<p class="return-top"><a href="#contents">Back to contents</a></p>

## 4. Foundation models vs Morgan fingerprints

Our first research question is whether pretrained molecular embeddings improve predictive performance over traditional Morgan fingerprints.

Across the original benchmark, **all 14 learned representations achieve a lower mean RMSE than Morgan fingerprints in every evaluated condition**.

However, the magnitude of improvement varies considerably between representations.

### 4.1 Measuring improvement

We subtract the model’s mean test RMSE from Morgan’s mean test RMSE.

$$
\Delta \mathrm{RMSE} =
\mathrm{RMSE}_{\mathrm{Morgan}} -
\mathrm{RMSE}_{\mathrm{Model}}
$$

To express the reduction as a percentage, we divide by Morgan’s mean RMSE and multiply by 100.

$$
\mathrm{Improvement} =
\frac{\Delta \mathrm{RMSE}}
{\mathrm{RMSE}_{\mathrm{Morgan}}}
\times 100
$$

Positive values indicate improved predictive performance over Morgan fingerprints.

For example, under grouped-random splitting with main-flexible prediction, Morgan achieves an RMSE of 1.072, while Chemformer Large achieves 0.611. This corresponds to an absolute reduction of 0.461 and a relative improvement of approximately **43%**.

### 4.2 Improvement across representations

The tables show percentage reductions in mean RMSE relative to Morgan, calculated from unrounded scores. Bold values mark the largest reduction in each column within each group. The two scaffold SVR values shown as 37.1% differ before rounding.

#### Primary representations

| Representation | Grouped-random Linear | Grouped-random Main-flexible | Grouped-random SVR | Scaffold Linear | Scaffold Main-flexible | Scaffold SVR |
|---|---:|---:|---:|---:|---:|---:|
| ChemBERTa 100M-MLM | 16.6% | 7.9% | 7.2% | 13.1% | 12.8% | 6.7% |
| MoLFormer XL-both-10pct | 33.5% | 30.9% | 32.3% | 33.5% | 27.3% | 35.1% |
| MoLFormer c3-1.1B | 34.0% | 32.3% | 30.7% | 34.1% | 29.9% | 35.2% |
| ChemFM 1B | 20.3% | 11.3% | 13.2% | 19.9% | 10.5% | 15.7% |
| ChemFM 3B | 18.6% | 11.4% | 14.0% | 23.5% | 12.0% | 20.6% |
| Chemformer Base | 44.8% | 42.2% | **40.1%** | **48.7%** | 45.6% | **46.5%** |
| Chemformer Large | **45.5%** | **43.0%** | 39.1% | 46.7% | **46.1%** | 46.0% |

#### Supplementary representations

| Representation | Grouped-random Linear | Grouped-random Main-flexible | Grouped-random SVR | Scaffold Linear | Scaffold Main-flexible | Scaffold SVR |
|---|---:|---:|---:|---:|---:|---:|
| CLAMP | 32.7% | 29.8% | 25.0% | 32.3% | 24.2% | 29.1% |
| ChemBERTa 5M-MLM | 30.6% | 32.6% | 29.2% | 27.6% | 37.3% | 30.1% |
| ChemBERTa 10M-MLM | 27.7% | 30.3% | 29.0% | 30.7% | 35.9% | 37.1% |
| ChemBERTa 77M-MLM | 25.4% | 28.7% | 28.2% | 33.5% | 36.3% | 33.2% |
| ChemBERTa 5M-MTR | **40.1%** | 37.7% | 35.1% | 40.3% | 38.5% | 36.7% |
| ChemBERTa 10M-MTR | 38.5% | **37.9%** | **35.8%** | **42.0%** | **41.1%** | **37.1%** |
| ChemBERTa 77M-MTR | 36.6% | 35.4% | 33.7% | 3.2% | 4.7% | 24.7% |

<figure style="margin: 2rem 0;">
  <picture>
    <source media="(max-width: 620px)" type="image/svg+xml" srcset="./assets/esol/figure-2-morgan-mobile.svg">
    <source type="image/svg+xml" srcset="./assets/esol/figure-2-morgan.svg">
    <img src="./assets/esol/figure-2-morgan.png" alt="All 14 learned representations reduce mean test RMSE relative to Morgan in all six conditions. Chemformer Base has the largest reduction, 48.7% with linear prediction on the scaffold split." style="display: block; width: 100%; height: auto;">
  </picture>
  <figcaption style="margin-top: 0.75rem; font-size: 0.9em; line-height: 1.5;"><em>Figure 2. Percentage reduction in mean test RMSE relative to Morgan fingerprints across all 14 original learned representations. Each comparison uses the same splitting strategy and prediction track. Longer bars indicate greater improvements.</em></figcaption>
</figure>

Chemformer achieves the largest improvements, reducing mean RMSE by approximately **39–49%** across the evaluated conditions. MoLFormer also demonstrates consistent improvements, ranging from approximately 27% to 35%.

Interestingly, several smaller ChemBERTa checkpoints achieve substantial improvements despite having significantly fewer parameters than models such as ChemFM.

### 4.3 Consistency across repetitions

An improvement in average performance does not necessarily imply that a representation outperforms Morgan in every experimental repetition.

We therefore examine the individual paired results across all five repetitions.

| Comparison outcome | Primary | Supplementary | Total |
|---|---:|---:|---:|
| Lower RMSE in all 5 repetitions | 38 | 39 | 77 |
| Lower RMSE in 4 repetitions | 4 | 1 | 5 |
| Lower RMSE in 3 repetitions | 0 | 2 | 2 |
| Lower RMSE in fewer than 3 repetitions | 0 | 0 | 0 |
| **Total comparisons** | **42** | **42** | **84** |

In **77 of the 84 comparisons (91.7%)**, the learned representation outperforms Morgan fingerprints in every repetition.

These results indicate that the numerical advantage of pretrained molecular embeddings on ESOL is highly consistent. Statistical significance requires a separate assessment of the magnitude and variability of these differences, which we present in Section 8.

<p class="return-top"><a href="#contents">Back to contents</a></p>

## 5. Does the downstream predictor matter?

The predictive performance of a molecular representation depends partly on how effectively the downstream predictor can exploit the information it contains.

To investigate this relationship, we compare the linear, main-flexible and SVR prediction tracks across all 15 original representations.

### 5.1 Linear vs flexible prediction

We first examine whether allowing more complex predictors improves performance over ridge regression.

| Outcome | Grouped-random | Scaffold |
|---|---:|---:|
| Main-flexible outperforms linear | 15 | 9 |
| Linear outperforms main-flexible | 0 | 6 |
| Equal performance | 0 | 0 |
| **Total representations** | **15** | **15** |

Under grouped-random splitting, every representation benefits from flexible predictor selection.

Under scaffold splitting, however, six representations achieve lower test RMSE using ridge regression alone.

Although the main-flexible track includes ridge regression as a candidate, predictor selection is based on validation performance. A predictor that performs better on the validation set may generalize less effectively to the test set.

### 5.2 Which predictor does the optimization procedure select?

For each representation, splitting strategy and repetition, we select the predictor achieving the lowest validation RMSE among ridge regression, Random Forest, XGBoost and MLP.

This produces 150 predictor selections across the original benchmark.

| Predictor | Grouped-random | Scaffold | Total | Frequency |
|---|---:|---:|---:|---:|
| MLP | 66 | 66 | 132 | 88% |
| XGBoost | 6 | 3 | 9 | 6% |
| Ridge regression | 3 | 6 | 9 | 6% |
| Random Forest | 0 | 0 | 0 | 0% |
| **Total** | **75** | **75** | **150** | **100%** |

The **multilayer perceptron (MLP)** dominates predictor selection, achieving the best validation performance in 88% of cases.

Interestingly, the preferred predictor varies between representations.

- For both Chemformer checkpoints, MLP is selected in all 20 cases.
- For Morgan fingerprints, XGBoost is selected in seven of the ten cases.
- Random Forest is never selected despite participating in every main-flexible optimization procedure.

These frequencies describe validation-based selection. They do not establish which individual predictor would achieve the lowest test error in every case.

### 5.3 How competitive is SVR?

Support vector regression is evaluated independently of the main-flexible track.

To compare all three approaches, we count how frequently each prediction track achieves the lowest mean test RMSE for a given representation.

| Best-performing track | Grouped-random | Scaffold |
|---|---:|---:|
| Linear | 0 | 0 |
| Main-flexible | 11 | 5 |
| SVR | 4 | 10 |
| **Total representations** | **15** | **15** |

<figure style="margin: 2rem 0;">
  <picture>
    <source media="(max-width: 620px)" type="image/svg+xml" srcset="./assets/esol/figure-3-tracks-mobile.svg">
    <source type="image/svg+xml" srcset="./assets/esol/figure-3-tracks.svg">
    <img src="./assets/esol/figure-3-tracks.png" alt="Mean ESOL test RMSE by track. Main-flexible has the lowest error for 11 of 15 representations with grouped-random splitting. SVR has the lowest error for 10 of 15 with scaffold splitting." style="display: block; width: 100%; height: auto;">
  </picture>
  <figcaption style="margin-top: 0.75rem; font-size: 0.9em; line-height: 1.5;"><em>Figure 3. Mean test RMSE across five repetitions for each molecular representation and prediction track. Main-flexible prediction achieves the lowest mean RMSE for 11 of 15 representations under grouped-random splitting, while SVR leads for 10 of 15 representations under scaffold splitting.</em></figcaption>
</figure>

A particularly interesting pattern emerges. While main-flexible prediction performs best for most representations under grouped-random splitting, **SVR achieves the lowest mean RMSE for 10 of the 15 representations under scaffold splitting**.

Among the eight primary representations, SVR achieves the lowest scaffold RMSE in seven cases.

### 5.4 How important is the representation itself?

Despite the improvements offered by nonlinear predictors, the choice of molecular representation remains fundamental.

Under grouped-random splitting, the best Morgan result comes from SVR, with a mean RMSE of **1.070**. Chemformer Large achieves **0.651** with ridge regression alone.

A simple linear predictor operating on Chemformer embeddings therefore achieves approximately 39% lower RMSE than the best-performing evaluated track using Morgan fingerprints.

This suggests that substantial predictive information about molecular solubility is already linearly accessible within Chemformer embeddings.

The results also demonstrate the importance of evaluating molecular representations with multiple downstream predictors, particularly when assessing generalization to structurally unfamiliar molecules.

<p class="return-top"><a href="#contents">Back to contents</a></p>

## 6. Does the splitting strategy matter?

A model that performs well on randomly selected molecules may struggle when presented with unfamiliar chemical structures.

Scaffold splitting allows us to investigate this behavior by preventing molecules sharing the same nonempty molecular scaffold from appearing across different dataset partitions.

### 6.1 Performance degradation under scaffold splitting

Across the original benchmark, **all 45 combinations of molecular representation and prediction track exhibit higher mean RMSE under scaffold splitting**.

The following table presents the percentage increase in mean RMSE when moving from grouped-random to scaffold splitting.

| Representation | Linear | Main-flexible | SVR |
|---|---:|---:|---:|
| Morgan | 13.1% | 19.0% | 18.2% |
| ChemBERTa 100M-MLM | 17.8% | 12.7% | 18.9% |
| MoLFormer XL-both-10pct | 13.0% | 25.3% | 13.2% |
| MoLFormer c3-1.1B | 12.8% | 23.3% | 10.4% |
| ChemFM 1B | 13.7% | 20.1% | 14.8% |
| ChemFM 3B | 6.3% | 18.2% | 9.1% |
| Chemformer Base | 5.1% | 12.0% | 5.6% |
| Chemformer Large | 10.6% | 12.5% | 4.8% |
| CLAMP | 13.6% | 28.5% | 11.7% |
| ChemBERTa 5M-MLM | 18.0% | 10.7% | 16.7% |
| ChemBERTa 10M-MLM | 8.4% | 9.5% | 4.7% |
| ChemBERTa 77M-MLM | 0.7% | 6.3% | 10.0% |
| ChemBERTa 5M-MTR | 12.5% | 17.5% | 15.4% |
| ChemBERTa 10M-MTR | 6.5% | 12.8% | 15.7% |
| ChemBERTa 77M-MTR | 72.7% | 75.8% | 34.2% |

<figure style="margin: 2rem 0;">
  <picture>
    <source media="(max-width: 620px)" type="image/svg+xml" srcset="./assets/esol/figure-4-splits-mobile.svg">
    <source type="image/svg+xml" srcset="./assets/esol/figure-4-splits.svg">
    <img src="./assets/esol/figure-4-splits.png" alt="Scaffold versus grouped-random mean test RMSE on ESOL. All 45 points lie above the diagonal. For ChemBERTa 77M-MTR, RMSE rises by 72.7% on the linear track, 75.8% on main-flexible and 34.2% on SVR." style="display: block; width: 100%; height: auto;">
  </picture>
  <figcaption style="margin-top: 0.75rem; font-size: 0.9em; line-height: 1.5;"><em>Figure 4. Each point compares mean test RMSE across five repetitions for one molecular representation and prediction track. All 45 points lie above the equal-error line, indicating higher prediction errors under scaffold splitting. ChemBERTa 77M-MTR exhibits the largest relative increase, reaching 75.8% with main-flexible prediction.</em></figcaption>
</figure>

Both Chemformer checkpoints maintain relatively strong performance under scaffold splitting, particularly when combined with SVR, where their prediction errors increase by approximately 5%.

The largest deterioration occurs with ChemBERTa 77M-MTR, whose main-flexible prediction error increases by 75.8%.

A smaller percentage increase should be interpreted alongside absolute predictive performance. A representation can exhibit limited deterioration while still producing relatively high prediction errors under both splitting strategies.

### 6.2 Performance stability

We also examine whether scaffold splitting introduces greater variability across experimental repetitions.

| Prediction track | Higher standard deviation under scaffold splitting |
|---|---:|
| Linear | 12 / 15 |
| Main-flexible | 13 / 15 |
| SVR | 9 / 15 |
| **Total** | **34 / 45** |

Approximately **76% of the evaluated combinations** exhibit greater variability under scaffold splitting.

This suggests that predictive performance on ESOL is sensitive to which molecular scaffolds are assigned to the training and test sets.

### 6.3 Investigating ChemBERTa 77M-MTR

One particularly interesting result concerns ChemBERTa 77M-MTR. Under linear prediction, its mean RMSE increases from 0.757 ± 0.039 to 1.307 ± 0.720.

Examining the individual scaffold repetitions reveals substantial variation.

| Repetition | Linear | Main-flexible | SVR |
|---|---:|---:|---:|
| 1 | 0.782 | 0.789 | 0.717 |
| 2 | **2.314** | **1.825** | **1.338** |
| 3 | **1.835** | **1.907** | **1.115** |
| 4 | 0.801 | 0.713 | 0.756 |
| 5 | 0.805 | 0.846 | 0.833 |

The unusually high prediction errors are concentrated in the second and third repetitions.

In the saved linear predictions, the same five molecules account for **78.5%** of the total squared error in repetition 2 and **73.9%** in repetition 3.

These five molecules represent only 2.2% of each test set. Remarkably, **all five share the same molecular scaffold**.

Under scaffold splitting, these molecules appear together in the test set during repetitions 2 and 3 and together in the training set during the remaining three repetitions.

This finding helps explain the observed variability and illustrates how a small group of structurally related molecules can substantially influence overall predictive performance.

The investigation is a post-experiment diagnostic. The underlying cause of these unusually large errors remains uncertain, and all original observations are retained in the reported results.

### 6.4 Implications for molecular benchmarking

Our results demonstrate that the choice of splitting strategy can substantially influence both predictive performance and its stability.

Grouped-random splitting provides an evaluation of generalization to unseen molecules under randomized group allocation. Scaffold splitting introduces the additional challenge of predicting properties for molecules with previously unseen nonempty scaffolds.

Evaluating both conditions provides a more complete understanding of the predictive usefulness of molecular representations.

<p class="return-top"><a href="#contents">Back to contents</a></p>

## 7. Do model size and pretraining matter?

One of the main objectives of this benchmark is to investigate whether larger models and larger pretraining datasets produce more useful molecular representations.

We distinguish three factors.

- **Model size** — the number of parameters in the encoder or backbone used to extract embeddings. We exclude prediction heads and any unused decoder.
- **Pretraining dataset size** — the number of molecules used during pretraining.
- **Pretraining objective** — the task the model learns during pretraining.

We compare checkpoints within each family. These comparisons were predefined. The rankings and counts of which checkpoint had lower error are descriptive summaries of the observed results.

### 7.1 Does increasing model size improve performance?

ChemFM and Chemformer provide two opportunities to investigate the relationship between parameter count and predictive performance.

| Model | Encoder parameters | Embedding dimensions |
|---|---:|---:|
| ChemFM 1B | 969.63M | 2,048 |
| ChemFM 3B | 3.00B | 3,072 |
| Chemformer Base | 19.18M | 512 |
| Chemformer Large | 101.31M | 1,024 |

The following table summarizes how frequently the larger checkpoint achieves a lower mean RMSE across the six evaluation conditions.

| Comparison | Larger model wins | Smaller model wins |
|---|---:|---:|
| ChemFM 1B vs 3B | 5 | 1 |
| Chemformer Base vs Large | 3 | 3 |

**ChemFM 3B** outperforms ChemFM 1B in five of the six conditions. However, the improvements are relatively small, particularly under grouped-random splitting.

**Chemformer Large**, despite having approximately five times as many encoder parameters as Chemformer Base, achieves better performance in only three conditions.

Under grouped-random splitting with main-flexible prediction, increasing the encoder size from 19.18 million to 101.31 million parameters reduces RMSE from 0.620 to 0.611.

These results suggest that increasing model size does not guarantee substantial improvements in molecular property prediction.

### 7.2 Does increasing pretraining dataset size improve performance?

The smaller ChemBERTa checkpoints allow us to investigate the relationship between pretraining dataset size and downstream performance.

Each of these six checkpoints has approximately 3.28 million backbone parameters and produces 384-dimensional embeddings. The 5M, 10M and 77M labels describe the nominal sizes of the pretraining datasets in molecules.

We examine the MLM and MTR series separately.

| Pretraining objective | Dataset size comparison | Larger dataset wins | Smaller dataset wins |
|---|---|---:|---:|
| MLM | 5M vs 10M | 2 | 4 |
| MLM | 10M vs 77M | 2 | 4 |
| MLM | 5M vs 77M | 2 | 4 |
| MTR | 5M vs 10M | 5 | 1 |
| MTR | 10M vs 77M | 0 | 6 |
| MTR | 5M vs 77M | 0 | 6 |

For MLM pretraining, the smallest checkpoint achieves the lowest mean RMSE across all three grouped-random prediction tracks.

For MTR pretraining, performance generally improves when increasing the pretraining dataset from 5 million to 10 million molecules. However, increasing it further to 77 million molecules leads to worse performance across all six conditions.

The results reveal no consistent relationship between pretraining dataset size and predictive performance on ESOL.

### 7.3 Does the pretraining objective matter?

ChemBERTa also allows us to compare two different pretraining objectives.

- **Masked Language Modeling (MLM)** trains the model to reconstruct masked tokens within SMILES strings.
- **Multi-Task Regression (MTR)** trains the model to predict multiple computed molecular descriptors.

We compare checkpoints with matching architectures and nominal pretraining dataset sizes.

| Pretraining dataset size | MTR wins | MLM wins |
|---|---:|---:|
| 5M | 6 | 0 |
| 10M | 6 | 0 |
| 77M | 3 | 3 |
| **Total** | **15** | **3** |

**MTR achieves lower mean RMSE in 15 of the 18 comparisons.**

The advantage is particularly consistent for the 5M and 10M checkpoints. All three exceptions occur with the 77M checkpoint under scaffold splitting, where we previously observed unusually high prediction errors.

One possible explanation is that learning to predict molecular descriptors encourages representations that capture physicochemical information relevant to solubility. Further experiments would be required to establish this relationship.

### 7.4 Additional checkpoint comparisons

Two further comparisons provide useful observations, although multiple training characteristics differ between the corresponding checkpoints.

| Comparison | First checkpoint wins | Second checkpoint wins |
|---|---:|---:|
| MoLFormer XL-both-10pct vs c3-1.1B | 1 | 5 |
| ChemBERTa 77M-MLM vs 100M-MLM | 6 | 0 |

Both MoLFormer checkpoints contain approximately 44.38 million backbone parameters. The c3-1.1B checkpoint achieves better performance in five conditions, although the differences are relatively small.

ChemBERTa 100M-MLM increases the backbone parameter count from approximately 3.28 million to 91.54 million. Nevertheless, ChemBERTa 77M-MLM achieves lower mean RMSE in every evaluated condition.

These comparisons also involve differences in pretraining data, tokenization or training procedures, limiting our ability to attribute performance differences to any individual factor.

<figure style="margin: 2rem 0;">
  <picture>
    <source media="(max-width: 620px)" type="image/svg+xml" srcset="./assets/esol/figure-5-checkpoints-mobile.svg">
    <source type="image/svg+xml" srcset="./assets/esol/figure-5-checkpoints.svg">
    <img src="./assets/esol/figure-5-checkpoints.png" alt="Mean test RMSE for 13 checkpoint pairs across six ESOL conditions. ChemFM 3B had lower error in five of six conditions and Chemformer Large in three. ChemBERTa MTR led in 15 of 18 comparisons with MLM. The three exceptions were at 77M under scaffold splitting." style="display: block; width: 100%; height: auto;">
  </picture>
  <figcaption style="margin-top: 0.75rem; font-size: 0.9em; line-height: 1.5;"><em>Figure 5. Within-family comparisons across model sizes, pretraining dataset sizes and pretraining objectives. Each cell identifies the checkpoint achieving lower mean test RMSE across five repetitions and reports the absolute performance difference. None of the 78 comparisons reaches statistical significance after Holm correction.</em></figcaption>
</figure>

### 7.5 What do these results suggest?

Three main observations emerge from the within-family comparisons.

- Increasing model size does not consistently improve predictive performance.
- Increasing pretraining dataset size does not guarantee better molecular representations.
- The pretraining objective appears particularly relevant for the smaller ChemBERTa checkpoints.

Importantly, none of the 78 predefined within-family comparisons reaches statistical significance after multiple-comparison correction. These observations therefore remain descriptive and should be interpreted within the scope of ESOL.

<p class="return-top"><a href="#contents">Back to contents</a></p>

## 8. Are the performance differences statistically significant?

So far, we have examined numerical differences in predictive performance. However, an improvement in mean RMSE alone is insufficient to establish statistical significance.

We therefore investigate whether the observed differences are sufficiently large and consistent across experimental repetitions.

### 8.1 Statistical testing procedure

For each comparison, we calculate five RMSE differences, one for each matched repetition. The **two-sided Nadeau–Bengio corrected resampled paired t-test** adjusts the standard error to account approximately for overlap between repeated splits.

We additionally apply the **Holm correction** to control the probability of false-positive findings when conducting multiple statistical comparisons.

The original ESOL benchmark contains two predefined families of statistical tests.

| Comparison family | Morgan comparisons | Within-family comparisons | Total |
|---|---:|---:|---:|
| Main | 14 | 6 | 20 |
| Exploratory | 70 | 72 | 142 |
| **Total** | **84** | **78** | **162** |

The main family includes primary representation comparisons under grouped-random splitting using the linear and main-flexible tracks.

The exploratory family includes supplementary representations, scaffold splitting and SVR comparisons.

Holm correction is applied independently within each family, using a significance threshold of 0.05.

### 8.2 Statistical testing results

| Comparison family | Total tests | Raw p ≤ 0.05 | Holm-adjusted p ≤ 0.05 |
|---|---:|---:|---:|
| Main | 20 | 12 | **5** |
| Exploratory | 142 | 77 | **2** |
| **Total** | **162** | **89** | **7** |

Before multiple-comparison correction, 89 comparisons have a p-value below or equal to 0.05.

After Holm correction, **seven comparisons remain statistically significant**, all favoring pretrained molecular representations over Morgan fingerprints.

#### Main comparisons

All five statistically significant main comparisons occur under grouped-random splitting.

| Representation | Track | RMSE reduction | 95% CI | Adjusted p |
|---|---|---:|---:|---:|
| MoLFormer c3-1.1B | Main-flexible | 0.346 | &#91;0.263, 0.429&#93; | 0.0063 |
| Chemformer Base | Main-flexible | 0.452 | &#91;0.284, 0.620&#93; | 0.0327 |
| Chemformer Base | Linear | 0.535 | &#91;0.327, 0.743&#93; | 0.0365 |
| Chemformer Large | Main-flexible | 0.461 | &#91;0.280, 0.642&#93; | 0.0365 |
| MoLFormer XL-both-10pct | Main-flexible | 0.332 | &#91;0.192, 0.471&#93; | 0.0437 |

#### Exploratory comparisons

Both statistically significant exploratory comparisons occur under scaffold splitting.

| Representation | Track | RMSE reduction | 95% CI | Adjusted p |
|---|---|---:|---:|---:|
| Chemformer Base | Main-flexible | 0.582 | &#91;0.518, 0.646&#93; | 0.0021 |
| ChemBERTa 10M-MLM | Main-flexible | 0.458 | &#91;0.388, 0.527&#93; | 0.0074 |

Of the 84 comparisons with Morgan, 73 have a 95% confidence interval entirely above zero. Each interval is approximate and covers one comparison at a time. We use Holm-adjusted p-values to assess significance across each family of tests. Seven comparisons meet that stricter criterion.

<figure style="margin: 2rem 0;">
  <picture>
    <source media="(max-width: 620px)" type="image/svg+xml" srcset="./assets/esol/figure-6-forest-mobile.svg">
    <source type="image/svg+xml" srcset="./assets/esol/figure-6-forest.svg">
    <img src="./assets/esol/figure-6-forest.png" alt="Forest plot of 84 paired RMSE reductions versus Morgan on ESOL. Of the 73 pointwise intervals above zero, seven comparisons remained significant after Holm correction. Five were main comparisons on grouped-random splits and two were exploratory comparisons on scaffold splits." style="display: block; width: 100%; height: auto;">
  </picture>
  <figcaption style="margin-top: 0.75rem; font-size: 0.9em; line-height: 1.5;"><em>Figure 6. Mean paired RMSE reductions relative to Morgan fingerprints across five repetitions. Positive values favor pretrained molecular representations. Horizontal lines represent approximate pointwise 95% confidence intervals, unadjusted for multiple comparisons. Diamonds identify statistically significant improvements after Holm correction (adjusted p ≤ 0.05), comprising five main and two exploratory findings.</em></figcaption>
</figure>

### 8.3 Why are some large improvements statistically nonsignificant?

An interesting example emerges when comparing the two Chemformer checkpoints against Morgan fingerprints under grouped-random splitting with linear prediction.

| Statistic | Chemformer Base | Chemformer Large |
|---|---:|---:|
| Mean RMSE reduction | 0.535 | 0.544 |
| Standard deviation of paired differences | 0.112 | 0.136 |
| Raw p-value | 0.00203 | 0.00398 |
| Holm-adjusted p-value | **0.0365** | 0.0597 |
| Statistically significant | Yes | No |

Chemformer Large achieves a slightly greater average improvement. However, its improvement varies more across repetitions, resulting in greater uncertainty and a higher p-value.

After Holm correction, only Chemformer Base reaches the predefined significance threshold.

Several factors influence statistical significance in our benchmark.

- **Effect size.** Larger performance differences generally provide stronger evidence.
- **Variability.** More consistent improvements reduce uncertainty.
- **Number of repetitions.** Five repetitions provide limited statistical power.
- **Dependence between repetitions.** Overlapping training and test sets increase the corrected standard error.
- **Multiple comparisons.** Holm correction requires stronger evidence when many hypotheses are tested simultaneously.

### 8.4 Interpreting the statistical findings

The five significant main comparisons favor Chemformer or MoLFormer over Morgan on grouped-random splits. The two significant exploratory comparisons favor Chemformer Base and ChemBERTa 10M-MLM on scaffold splits, both on the main-flexible track. These scaffold findings remain exploratory.

However, no within-family checkpoint comparison reaches statistical significance after Holm correction. Consequently, we cannot establish statistically significant benefits from increasing model size, increasing pretraining dataset size or changing the pretraining objective within the evaluated comparisons.

A statistically nonsignificant result does not establish that two representations are equivalent. It indicates that the available evidence is insufficient to reject the null hypothesis under our predefined testing procedure.

This distinction is particularly important when interpreting benchmark rankings, where numerical differences can remain meaningful despite considerable statistical uncertainty.

<p class="return-top"><a href="#contents">Back to contents</a></p>

## 9. Extending the benchmark with CheMeleon

Following the completion of the original ESOL benchmark, we extended our evaluation to include **CheMeleon** on December 11, 2026.

CheMeleon introduces a different architectural approach to molecular representation learning. It uses a graph neural network that operates on molecular graphs constructed internally from SMILES strings.

### 9.1 Model characteristics

The authors of [CheMeleon](https://doi.org/10.1021/acs.jcim.6c01546) trained the model to predict molecular descriptors from molecular structures.

| Property | CheMeleon |
|---|---|
| Architecture | Directed message-passing neural network |
| Encoder parameters | 8.71 million |
| Pretraining dataset | 1 million PubChem molecules |
| Pretraining objective | Molecular descriptor regression |
| Pretraining targets | 1,613 Mordred descriptors |
| Embedding dimensions | 2,048 |
| Checkpoint | [chemeleon_mp.pt](https://zenodo.org/records/15460715) · [Chemprop loading example](https://chemprop.readthedocs.io/en/latest/chemeleon_foundation_finetuning.html) |

We extract frozen molecular embeddings using the pretrained encoder. SMILES remains the only source of molecular information supplied to the model.

### 9.2 Experimental setup

CheMeleon is evaluated using the same experimental conditions as the original benchmark.

- The same 1,115 molecules and target values.
- The same training, validation and test partitions.
- The same three prediction tracks.
- The same hyperparameter search spaces and optimization budgets.
- The same five repetitions per splitting strategy.

The original Morgan predictions are reused to ensure directly matched comparisons.

Since the original ESOL results had already been examined, we predefined six additional exploratory comparisons between CheMeleon and Morgan fingerprints. These form a separate Holm correction family, preserving the original statistical analysis.

### 9.3 Predictive performance

| Splitting strategy | Prediction track | Morgan RMSE | CheMeleon RMSE | Improvement |
|---|---|---:|---:|---:|
| Grouped-random | Linear | 1.195 ± 0.121 | 0.799 ± 0.127 | 33.1% |
| Grouped-random | Main-flexible | 1.072 ± 0.092 | 0.637 ± 0.045 | 40.5% |
| Grouped-random | SVR | 1.070 ± 0.090 | 0.701 ± 0.076 | 34.4% |
| Scaffold | Linear | 1.351 ± 0.152 | 0.744 ± 0.087 | 45.0% |
| Scaffold | Main-flexible | 1.276 ± 0.069 | 0.725 ± 0.090 | 43.2% |
| Scaffold | SVR | 1.265 ± 0.111 | 0.747 ± 0.053 | 40.9% |

<figure style="margin: 2rem 0;">
  <picture>
    <source media="(max-width: 620px)" type="image/svg+xml" srcset="./assets/esol/figure-7-chemeleon-mobile.svg">
    <source type="image/svg+xml" srcset="./assets/esol/figure-7-chemeleon.svg">
    <img src="./assets/esol/figure-7-chemeleon.png" alt="CheMeleon had lower test RMSE than Morgan fingerprints in all 30 matched ESOL repetitions. The largest relative reduction in mean RMSE was 45.0% for linear prediction on scaffold splits. The lowest mean RMSE was 0.637 for main-flexible prediction on grouped-random splits." style="display: block; width: 100%; height: auto;">
  </picture>
  <figcaption style="margin-top: 0.75rem; font-size: 0.9em; line-height: 1.5;"><em>Figure 7. Comparison of CheMeleon and Morgan fingerprints across six evaluation conditions. Each thin horizontal line connects test RMSE values from the same experimental repetition. Shaded rows present mean performance across five repetitions. CheMeleon achieves lower RMSE in all 30 matched pairs, with mean reductions ranging from 33.1% to 45.0%.</em></figcaption>
</figure>

CheMeleon achieves lower mean RMSE across all six conditions, with improvements ranging from **33.1% to 45.0%**.

Its best predictive performance is achieved under grouped-random splitting with main-flexible prediction, reaching an RMSE of 0.637.

CheMeleon with ridge regression is the only one of the 48 representation and track combinations with lower mean RMSE on scaffold splits (0.744) than on grouped-random splits (0.799). This comparison between splitting strategies is descriptive.

### 9.4 Downstream predictor selection

CheMeleon also exhibits a different predictor selection pattern compared with the original benchmark.

| Predictor | Grouped-random | Scaffold | Total |
|---|---:|---:|---:|
| Ridge regression | 1 | 2 | 3 |
| Random Forest | 0 | 0 | 0 |
| XGBoost | 4 | 3 | 7 |
| MLP | 0 | 0 | 0 |
| **Total** | **5** | **5** | **10** |

While MLP accounted for 88% of predictor selections in the original benchmark, it was never selected for CheMeleon.

**XGBoost was selected in seven of the ten cases**, with ridge regression selected in the remaining three.

This further illustrates how the effectiveness of downstream predictors can depend on the molecular representation.

### 9.5 Statistical significance

| Splitting strategy | Track | RMSE reduction | 95% CI | Adjusted p |
|---|---|---:|---:|---:|
| Grouped-random | Linear | 0.396 | &#91;0.052, 0.740&#93; | 0.0331 |
| Grouped-random | Main-flexible | 0.434 | &#91;0.221, 0.648&#93; | 0.0242 |
| Grouped-random | SVR | 0.369 | &#91;0.167, 0.570&#93; | 0.0242 |
| Scaffold | Linear | 0.607 | &#91;0.279, 0.935&#93; | 0.0242 |
| Scaffold | Main-flexible | 0.551 | &#91;0.440, 0.661&#93; | 0.0009 |
| Scaffold | SVR | 0.518 | &#91;0.254, 0.781&#93; | 0.0242 |

**All six comparisons remain statistically significant after Holm correction.**

CheMeleon also achieves lower RMSE than Morgan fingerprints in every individual repetition across all six conditions, corresponding to 30 out of 30 paired results.

These findings remain exploratory. The correction family contains six hypotheses, considerably fewer than the original statistical families, and the original ESOL results were already known when this extension was designed. The confidence intervals are pointwise and unadjusted for multiple comparisons.

### 9.6 How does CheMeleon compare with the original models?

The following table compares CheMeleon with the two strongest-performing representations from the original benchmark.

| Condition | Chemformer Base | Chemformer Large | CheMeleon |
|---|---:|---:|---:|
| Grouped-random Linear | 0.659 | **0.651** | 0.799 |
| Grouped-random Main-flexible | 0.620 | **0.611** | 0.637 |
| Grouped-random SVR | **0.640** | 0.651 | 0.701 |
| Scaffold Linear | **0.693** | 0.720 | 0.744 |
| Scaffold Main-flexible | 0.694 | **0.687** | 0.725 |
| Scaffold SVR | **0.676** | 0.683 | 0.747 |

CheMeleon demonstrates competitive predictive performance despite having only 8.71 million encoder parameters.

Both Chemformer checkpoints achieve lower mean RMSE than CheMeleon across all six conditions. These comparisons are retrospective and descriptive, as no formal statistical tests between CheMeleon and the other pretrained models were included in the extension.

The results provide additional evidence that molecular representations learned through graph-based descriptor prediction can be highly effective for aqueous solubility prediction.

<p class="return-top"><a href="#contents">Back to contents</a></p>

## 10. Discussion and limitations

### 10.1 What makes a molecular representation useful?

One of the most interesting findings of this benchmark is the performance of pretrained molecular embeddings when combined with relatively simple downstream predictors.

Chemformer Large, for example, achieves a grouped-random RMSE of 0.651 using only ridge regression. This is substantially lower than the best RMSE achieved by Morgan fingerprints across any of the evaluated prediction tracks.

This suggests that the pretrained representation itself contains considerable information relevant to molecular solubility.

The results also raise an interesting question regarding the importance of pretraining objectives. Both the smaller ChemBERTa MTR checkpoints and CheMeleon demonstrate competitive performance despite their relatively small parameter counts.

Their shared use of molecular descriptor prediction during pretraining provides a potential explanation worth investigating across additional datasets.

### 10.2 Does a larger model justify its computational cost?

The relationship between model size and predictive performance is particularly relevant when considering the practical deployment of chemistry foundation models.

| Representation | Encoder parameters | Grouped-random main-flexible RMSE |
|---|---:|---:|
| ChemBERTa 10M-MTR | 3.28M | 0.666 |
| CheMeleon | 8.71M | 0.637 |
| Chemformer Base | 19.18M | 0.620 |
| Chemformer Large | 101.31M | 0.611 |
| ChemFM 1B | 969.63M | 0.951 |
| ChemFM 3B | 3.00B | 0.949 |

Chemformer Base achieves competitive performance with approximately 19 million encoder parameters, while CheMeleon achieves similar numerical performance with fewer than 9 million.

These observations suggest that smaller models deserve consideration when computational resources are limited.

However, parameter count alone does not determine computational efficiency. A dedicated comparison of inference time, memory consumption and embedding extraction throughput would be required to establish the computational advantages of individual models.

### 10.3 Limitations of the benchmark

Several limitations should be considered when interpreting these results.

**Dataset size and scope**

ESOL contains only 1,115 molecules after preparation and represents a single molecular property prediction task. Performance on aqueous solubility prediction may differ substantially from performance on toxicity, biological activity or quantum chemical prediction tasks.

**Frozen representations**

All pretrained models remain frozen throughout the benchmark. Our conclusions therefore concern the usefulness of extracted embeddings. Fine-tuning could produce different results and model rankings.

**Pretraining data overlap**

Several foundation models were pretrained on large molecular databases that may contain molecules appearing in ESOL. Complete pretraining membership information is unavailable for some checkpoints. Exposure to molecular structures and exposure to experimental target values represent different potential sources of bias.

**Tokenizer limitations**

The six smaller ChemBERTa checkpoints exhibit documented tokenizer limitations that can result in the loss of molecular information. Their performance is evaluated using the released tokenizers and reported separately.

**Statistical power**

The benchmark uses five repetitions per splitting strategy. The limited number of repetitions, overlapping data partitions and multiple-comparison correction reduce our ability to detect some performance differences.

**Checkpoint comparability**

Differences between checkpoints may involve architecture, embedding dimensionality, pretraining data, tokenization and training procedures simultaneously. Consequently, the observed differences cannot always be attributed to a single factor.

**CheMeleon extension**

CheMeleon was evaluated after the original ESOL results were available. Its statistical comparisons remain exploratory, and direct comparisons with other pretrained models are descriptive.

### 10.4 Reproducibility and verification

Following the completion of both experiments, we independently recalculated the evaluation metrics and statistical results from the saved predictions.

| Verification | Original benchmark | CheMeleon extension |
|---|---|---|
| Final prediction alignment | Verified | Verified |
| RMSE and MAE calculations | Verified | Verified |
| Hyperparameter selection | Verified | Verified |
| Statistical tests | Verified | Verified |
| Holm correction | Verified | Verified |
| Bootstrap intervals | Verified | Verified |
| Complete reproducibility verification | Pending | Pending |
| Complete archival verification | Pending | Pending |

All independently recalculated numerical results agree with the reported values.

We could verify the scores from saved predictions. Reproducing the training process in full remains an open task. The original experiment retained incomplete learning curves and only partial evidence of training replays and encoder checks.

For the CheMeleon extension, the extraction diagnostic used a different seed from the one specified for that check. The benchmark splits, tuning, fitting and bootstrap seeds matched their records. The transferred archive also lacked the exact extraction script and the raw predictor replay logs. We found no discrepancy in the reported scores or statistical decisions.

<p class="return-top"><a href="#contents">Back to contents</a></p>

## 11. Conclusions

In this study, we evaluated 16 molecular representations on ESOL, including Morgan fingerprints and 15 pretrained neural representations, across three downstream prediction tracks and two molecular splitting strategies.

**Do pretrained molecular embeddings outperform Morgan fingerprints?**

Yes. Every evaluated pretrained representation achieves a lower mean RMSE than Morgan fingerprints across all six evaluation conditions. Chemformer achieves the strongest overall numerical performance.

**How much does the downstream predictor matter?**

The choice of downstream predictor influences predictive performance considerably. Main-flexible prediction performs particularly well under grouped-random splitting, while SVR demonstrates strong performance under scaffold splitting. Nevertheless, several pretrained representations achieve competitive results even with simple linear predictors.

**Does the splitting strategy matter?**

Scaffold splitting generally increases prediction errors and variability across repetitions. Evaluating both splitting strategies provides a more comprehensive assessment of molecular generalization.

**Do larger models and larger pretraining datasets produce better representations?**

We observe no consistent relationship between model size, pretraining dataset size and downstream predictive performance. The pretraining objective appears to be a promising factor for further investigation.

**Are the observed improvements statistically significant?**

Five main comparisons favor Chemformer or MoLFormer over Morgan after Holm correction. Two original exploratory comparisons on scaffold splits also meet the threshold. In its separate exploratory analysis, CheMeleon improves on Morgan in all six comparisons after correction.

---

Overall, our findings demonstrate that **frozen molecular embeddings can provide substantial predictive advantages over traditional Morgan fingerprints for aqueous solubility prediction**.

Perhaps the most interesting observation is that these advantages can be achieved with relatively small pretrained models and simple downstream predictors.

The next step is to extend this benchmark across additional molecular property prediction datasets and investigate whether these findings generalize beyond ESOL, across different chemical domains, prediction targets and task types.

<p class="return-top"><a href="#contents">Back to contents</a></p>

## Appendix A. Supplementary results

The download includes the score tables, paired differences, statistical tests and diagnostics for the original ESOL benchmark and the CheMeleon extension. It excludes molecule-level predictions and fitted models.

**[Download the supplementary results (ZIP)](./esol-results-appendix.zip)**

The archive contains eight CSV files and a README explaining their contents and interpretation.

### A.1 Available results

| File | Records | Description |
|---|---:|---|
| `01_summary.csv` | 96 | Mean and standard deviation of RMSE and MAE |
| `02_run_scores.csv` | 480 | Individual repetition scores, selected predictors and hyperparameters |
| `03_paired_differences.csv` | 400 | Paired performance differences across representations and prediction tracks |
| `04_tests.csv` | 168 | Statistical tests, confidence intervals and adjusted p-values |
| `05_bootstrap.csv` | 840 | Per-repetition bootstrap confidence intervals |
| `06_subset_summary.csv` | 192 | Aggregated results for acyclic molecules and molecules with nonempty scaffolds |
| `07_subset_scores.csv` | 960 | Individual repetition scores for both molecular subsets |
| `08_chemberta_77m_mtr.csv` | 15 | Additional diagnostics for ChemBERTa 77M-MTR under scaffold splitting |

All numerical results are provided at their original exported precision.

### A.2 Secondary evaluation metric

Throughout this article, we primarily report RMSE. The supplementary material also includes MAE, which provides a complementary measure of predictive performance that is less sensitive to large individual errors.

Selected main-flexible results are presented below.

| Representation | Grouped-random MAE | Scaffold MAE |
|---|---:|---:|
| Morgan | 0.786 ± 0.067 | 0.982 ± 0.039 |
| Chemformer Base | 0.453 ± 0.032 | 0.524 ± 0.053 |
| Chemformer Large | 0.447 ± 0.036 | 0.524 ± 0.054 |
| CheMeleon | 0.457 ± 0.037 | 0.538 ± 0.069 |

The complete MAE results are available for every representation, prediction track, splitting strategy and repetition.

### A.3 Statistical interpretation

The supplementary statistical results preserve the three predefined correction families.

| Statistical family | Comparisons |
|---|---:|
| Original ESOL main | 20 |
| Original ESOL exploratory | 142 |
| CheMeleon exploratory extension | 6 |
| **Total** | **168** |

For each formal test, `03_paired_differences.csv` gives the five paired RMSE differences and `04_tests.csv` reports their mean and standard deviation, the corrected standard error, the pointwise confidence interval and the raw and Holm-adjusted p-values.

The 840 bootstrap intervals describe uncertainty for each fitted pair on a given test set. In `05_bootstrap.csv`, 19 intervals carry a `tail_warning` because fewer than ten draws were expected in an adjusted tail. Interpret those endpoints with caution. The significance decisions use the paired tests in Section 8.

### A.4 Additional resources

Readers interested in the experimental methodology and dataset can refer to the following articles.

- [Molecular Embedding Benchmark Methods](https://spyrosanagnosto.github.io/ml-blog/benchmark-methods.html)
- [Inside ESOL: Exploring Molecular Solubility](https://spyrosanagnosto.github.io/ml-blog/esol-audit.html)
- [Understanding MoleculeNet](https://spyrosanagnosto.github.io/ml-blog/moleculenet-guide.html)
- [Morgan Fingerprints and ChemBERTa](https://spyrosanagnosto.github.io/ml-blog/molecular-representations.html)

<p class="return-top"><a href="#contents">Back to contents</a></p>
