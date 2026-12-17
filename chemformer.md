---
layout: default
title: "Understanding Chemformer: From SMILES to Molecular Embeddings"
---

<style>
main h1 { margin-top: 12px; }
main h2, main h3, main #contents { scroll-margin-top: 20px; }
main h2 { border-top: 1px solid #dfe5e9; margin-top: 38px; padding-top: 28px; }
main .contents { font: 16px/1.5 Arial, sans-serif; margin: 28px 0; color: #295769; }
main .contents summary { cursor: pointer; font-weight: 700; }
main .contents ol { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 7px 30px; padding-left: 26px; }
main .return-top { font: 600 14px/1.5 Arial, sans-serif; }
main .contents a, main .return-top { color: #16668b; }
main figure { max-width: 100%; }
main figcaption { color: #344f60; }
main .equation { overflow-x: auto; padding: 8px 0; font-size: 1.22em; }
main .equation math { margin: 0 auto; font-family: "Cambria Math", "STIX Two Math", math; }
main pre { font-size: 15px; }
main pre code { font-size: 1em; }
main table { display: block; max-width: 100%; overflow-x: auto; border-collapse: collapse; font: 16px/1.5 Arial, sans-serif; margin: 20px 0 28px; }
main th, main td { border: 1px solid #dfe5e9; padding: 9px 11px; text-align: left; vertical-align: top; font-variant-numeric: tabular-nums; }
main th { background: #edf4f6; color: #294d60; }
main tr:nth-child(even) td { background: #f7fafb; }
main td[style*="right"] { white-space: nowrap; }
@media (max-width: 620px) {
  main { padding: 0 16px; }
  main h1 { font-size: clamp(26px, 7vw, 32px); }
  main h2 { font-size: 24px; }
  main h3 { font-size: 20px; }
  main .contents ol { grid-template-columns: 1fr; }
  main th, main td { padding: 7px 8px; }
  main table { font-size: 14px; }
  main pre { font-size: 13px; padding: 12px; }
  main p, main li { overflow-wrap: anywhere; }
}
</style>

# Understanding Chemformer: From SMILES to Molecular Embeddings

<details class="contents" id="contents">
  <summary>Contents · 14 sections and a technical appendix</summary>
  <ol>
    <li><a href="#sec-1">The solubility question</a></li>
    <li><a href="#sec-2">What is Chemformer?</a></li>
    <li><a href="#sec-3">SMILES and tokens</a></li>
    <li><a href="#sec-4">Encoder and decoder</a></li>
    <li><a href="#sec-5">Training data</a></li>
    <li><a href="#sec-6">Three reconstruction tasks</a></li>
    <li><a href="#sec-7">Learning from errors</a></li>
    <li><a href="#sec-8">Base and Large</a></li>
    <li><a href="#sec-9">Fine-tuning</a></li>
    <li><a href="#sec-10">Mean pooling</a></li>
    <li><a href="#sec-11">The Python example</a></li>
    <li><a href="#sec-12">The paper’s results</a></li>
    <li><a href="#sec-13">Our ESOL results</a></li>
    <li><a href="#sec-14">What the prediction tells us</a></li>
  </ol>
  <a href="#appendix">Technical appendix and downloads</a>
</details>

## 1. Can we predict solubility from a SMILES string?
{: #sec-1}

How much **chlorobenzene** dissolves in water? Suppose all we know about it is this line of text.

```
Clc1ccccc1
```

This is a **SMILES string**, a way to write a molecule’s atoms and bonds as text. It gives us the structure. How do we get from that structure to a number for solubility?

We tested molecular representations on **ESOL**, a dataset of measured water solubilities. In every one of the six conditions in our [benchmark](https://spyrosanagnosto.github.io/ml-blog/esol-results.html), either Chemformer Base or Chemformer Large had the lowest mean test error, measured by root mean squared error (RMSE). Yet Chemformer’s own pretraining task was to **reconstruct SMILES strings**. It saw about 100 million molecules without their experimental solubility labels.

The link to solubility comes from a second model. We use Chemformer to turn the string into a vector of numbers, then train a predictor on molecules with measured solubilities. We’ll follow chlorobenzene through both steps and check the prediction against a measurement we held out.

## 2. What is Chemformer?
{: #sec-2}

Chemformer is a Transformer-based model for computational chemistry, introduced by Irwin et al. in 2022 in their paper [Chemformer: a pre-trained transformer for computational chemistry](https://doi.org/10.1088/2632-2153/ac3ffb).

The authors pretrained a model once and adapted it to several chemistry tasks.

- **Reaction prediction** — predicting the products of a chemical reaction.
- **Retrosynthesis** — identifying possible reactants that could produce a desired molecule.
- **Molecular optimization** — modifying molecules to improve specific properties.
- **Molecular property prediction** — predicting properties such as aqueous solubility.

Chemformer is based on the **BART architecture**, which consists of two main components.

| Component | Purpose |
|---|---|
| Encoder | Reads the input SMILES and produces numerical representations. |
| Decoder | Uses these representations to generate an output sequence. |

This is an important architectural difference from [ChemBERTa](https://arxiv.org/abs/2010.09885), which uses an encoder-only architecture based on RoBERTa.

Our benchmark uses the encoder. To see what it receives, let’s write chlorobenzene a second way.

## 3. One molecule, two SMILES strings
{: #sec-3}

These two SMILES strings describe the same molecule.

```
Clc1ccccc1
c1ccccc1Cl
```

In the first string, we start at the chlorine atom and trace the ring. In the second, we trace the ring before writing the chlorine. This flexibility gives us a way to create training examples from a single molecule.

### Tokenization

Before Chemformer can process a SMILES string, it divides it into smaller units called **tokens**.

For chlorobenzene, tokenization produces the following sequence.

```
Cl  c  1  c  c  c  c  c  1
```

| Token | Meaning | Occurrences |
|---|---|---:|
| `Cl` | Chlorine atom | 1 |
| `c` | Aromatic carbon atom | 6 |
| `1` | Ring closure marker | 2 |

The two `1` symbols mark the ends of the same ring bond. They explain why seven heavy atoms give us nine tokens.

Chemformer also adds two special tokens, marking the beginning and end of the sequence.

```
^  Cl  c  1  c  c  c  c  c  1  &
```

### From tokens to vectors

Chemformer’s vocabulary has **523 entries**, including special symbols and reserved slots. Each token type has an identifier. All six occurrences of `c` map to 273.

```
2  304  273  274  273  273  273  273  273  274  3
```

<figure style="margin: 2rem 0;">
  <picture>
    <source media="(max-width: 620px)" type="image/svg+xml" srcset="./assets/chemformer/figure-1-chlorobenzene-mobile.svg">
    <source type="image/svg+xml" srcset="./assets/chemformer/figure-1-chlorobenzene.svg">
    <img src="./assets/chemformer/figure-1-chlorobenzene.png" alt="Chlorobenzene written as Clc1ccccc1 and c1ccccc1Cl. The two 1s mark the ends of the same ring bond. The first string has nine SMILES tokens, with Cl treated as one token, plus start and end markers. Each token is aligned with its vocabulary ID." style="display: block; width: 100%; height: auto;">
  </picture>
  <figcaption style="margin-top: 0.75rem; font-size: 0.9em; line-height: 1.5;"><em>Figure 1. Two equivalent SMILES representations of chlorobenzene and their relationship to its molecular structure. Chemformer tokenization produces nine SMILES tokens and two sequence boundary tokens, with repeated tokens sharing the same vocabulary identifier.</em></figcaption>
</figure>

An embedding layer then converts each identifier into a learned numerical vector.

For Chemformer Base, each vector contains 512 values. Consequently, our 11 tokens produce an **11 × 512 matrix**.

At this stage, all six aromatic carbon tokens share the same initial embedding.

But how does Chemformer distinguish a carbon atom bonded to chlorine from one located on the opposite side of the ring?

## 4. Inside the encoder and decoder
{: #sec-4}

### Positional encoding

Chemformer scales the token embeddings and adds a **positional encoding** computed with sine and cosine functions. The six `c` tokens now have distinct vectors because they occupy different positions in the string.

### The encoder and self-attention

Consider our chlorobenzene sequence again.

```
Cl  c  1  c  c  c  c  c  1
```

The first and last carbon atoms are directly bonded, even though their tokens appear far apart. How can the encoder bring those two positions into contact?

The Transformer uses a mechanism called **self-attention**, which allows each token to consider information from every other token in the input sequence.

During training, the model learns how much attention to assign to different tokens when updating each representation.

As the sequence passes through successive encoder layers, each token acquires a **contextual embedding** that incorporates information from the surrounding sequence.

For Chemformer Base, the dimensions remain unchanged throughout this process.

| Stage | Dimensions |
|---|---|
| Initial token embeddings | 11 × 512 |
| After positional encoding | 11 × 512 |
| Final encoder output | 11 × 512 |

The matrix keeps its shape. Each row can now reflect the context of that particular token.

### The decoder

The decoder uses the encoder's output to generate a new sequence, one token at a time.

At each step, it considers two sources of information.

- The tokens generated so far.
- The contextual representations produced by the encoder, through a mechanism called **cross-attention**.

For example, when reconstructing chlorobenzene, the decoder aims to generate the following sequence progressively.

```
Cl
Clc
Clc1
Clc1c
Clc1cc
...
Clc1ccccc1
```

<figure style="margin: 2rem 0;">
  <picture>
    <source media="(max-width: 620px)" type="image/svg+xml" srcset="./assets/chemformer/figure-2-encoder-decoder-mobile.svg">
    <source type="image/svg+xml" srcset="./assets/chemformer/figure-2-encoder-decoder.svg">
    <img src="./assets/chemformer/figure-2-encoder-decoder.png" alt="Chemformer Base encodes c1ccccc1Cl and its sequence markers into 11 vectors of 512 values each. Given the start marker and Clc1, the decoder uses masked self-attention and cross-attention to score 523 possible next tokens. The next target is c." style="display: block; width: 100%; height: auto;">
  </picture>
  <figcaption style="margin-top: 0.75rem; font-size: 0.9em; line-height: 1.5;"><em>Figure 2. Chemformer Base encoder–decoder architecture during SMILES reconstruction. The encoder processes an alternative representation of chlorobenzene and produces contextual token embeddings. The decoder combines these representations with preceding target tokens to predict the next token in the original sequence.</em></figcaption>
</figure>

In Figure 2, the encoder reads `c1ccccc1Cl`. The decoder learns to write `Clc1ccccc1`. Because we already have both strings, we can check each predicted token without measuring a chemical property.

<a class="return-top" href="#contents">↑ Contents</a>

## 5. Where did the training data come from?
{: #sec-5}

Chemformer was pretrained using approximately **100 million unlabeled molecules** randomly selected from ZINC15, a publicly available chemical database containing around 1.5 billion molecules at the time of the study.

The authors applied several filters, including a molecular weight of up to 500 Da and a logP of up to 5.

The resulting dataset was randomly divided into three subsets.

| Subset | Percentage | Approximate molecules |
|---|---:|---:|
| Training | 99% | 99,000,000 |
| Validation | 0.5% | 500,000 |
| Testing | 0.5% | 500,000 |

The authors used another database, **ChEMBL 27**, to build the vocabulary. Each of the three datasets in our example has a different role.

| Dataset | Purpose |
|---|---|
| ChEMBL 27 | Vocabulary construction |
| ZINC15 | Model pretraining |
| ESOL | Downstream solubility prediction |

Pretraining used structures without experimental solubility labels. We don’t know whether any individual ESOL molecule also appeared in the ZINC15 sample. We can verify that the regression model never saw chlorobenzene’s measurement during fitting.

*See [Irwin et al. (2022), Sections 2.1 and 2.4](https://iopscience.iop.org/article/10.1088/2632-2153/ac3ffb/meta).*

## 6. Three ways to practice reconstruction
{: #sec-6}

**Self-supervised learning** gets its training targets from the data itself. For Chemformer, the target is the original SMILES string. The authors tried three ways to change the input while keeping that target fixed.

### 6.1 Masking

The first approach randomly hides consecutive tokens within a SMILES string, replacing them with a special `<MASK>` token.

```
Original    Clc1ccccc1
Input       Clc1cc<MASK>1
Target      Clc1ccccc1
```

In this example, a single `<MASK>` token replaces three consecutive aromatic carbon tokens.

This technique is known as **span masking**.

To reconstruct the original sequence, the model must use information from the remaining visible tokens.

### 6.2 Augmentation

Remember that the same molecule can be represented by multiple SMILES strings?

Chemformer takes advantage of this property through a technique called **SMILES enumeration**.

```
Original    Clc1ccccc1
Input       c1ccccc1Cl
Target      Clc1ccccc1
```

Here, both strings represent chlorobenzene. The model receives one representation and learns to generate another.

This encourages the model to connect alternative spellings of a molecule. Two spellings can still produce different embeddings.

### 6.3 Combined

The third approach combines the previous two techniques.

First, the original SMILES string is augmented. Then, parts of the augmented sequence are masked.

```
Original    Clc1ccccc1
Augmented   c1ccccc1Cl
Masked      c1cc<MASK>1Cl
Target      Clc1ccccc1
```

The model must now reconstruct the original sequence from an incomplete alternative representation of the molecule.

<figure style="margin: 2rem 0;">
  <picture>
    <source media="(max-width: 620px)" type="image/svg+xml" srcset="./assets/chemformer/figure-3-pretraining-mobile.svg">
    <source type="image/svg+xml" srcset="./assets/chemformer/figure-3-pretraining.svg">
    <img src="./assets/chemformer/figure-3-pretraining.png" alt="Three separate chlorobenzene inputs share the target Clc1ccccc1. Masking gives Clc1cc&lt;MASK&gt;1, augmentation gives c1ccccc1Cl, and combining them gives c1cc&lt;MASK&gt;1Cl. Each mask replaces three consecutive carbon tokens in these examples." style="display: block; width: 100%; height: auto;">
  </picture>
  <figcaption style="margin-top: 0.75rem; font-size: 0.9em; line-height: 1.5;"><em>Figure 3. Illustration of Chemformer's three pretraining objectives using chlorobenzene. Each modified input is presented independently to the encoder, while the decoder learns to reconstruct the same original SMILES sequence. Sequence boundary tokens are omitted for clarity.</em></figcaption>
</figure>

### Which approach did we use?

The [original paper](https://doi.org/10.1088/2632-2153/ac3ffb) investigated all three approaches for Chemformer Base, while Chemformer Large was pretrained exclusively using the combined approach.

Both checkpoints evaluated in our benchmark use the **combined pretraining objective**.

## 7. How does a wrong prediction change the model?
{: #sec-7}

Let's return to our combined pretraining example.

```
Input     c1cc<MASK>1Cl
Target    Clc1ccccc1
```

During training, the decoder receives the correct preceding tokens and attempts to predict the next one. This technique is known as **teacher forcing**.

Suppose the decoder has received the start marker followed by these tokens.

```
Clc1
```

The correct next token is `c`.

The model calculates a probability distribution over all 523 tokens in its vocabulary.

Here is a hypothetical distribution, chosen to illustrate a mistake.

| Token | Predicted probability |
|---|---:|
| `C` | 40% |
| `N` | 25% |
| `O` | 15% |
| `c` | 10% |
| Other tokens | 10% |

In this example, the model assigns only 10% probability to the correct token.

### Measuring the error

Chemformer uses a loss function called **cross-entropy**.

For one target token, let <i>p</i><sub>correct</sub> be the probability the decoder assigns to it. Its loss is the negative natural logarithm of that probability.

<div class="equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block" aria-label="Loss equals minus the natural logarithm of the correct token probability"><mi>L</mi><mo>=</mo><mo>−</mo><mi>ln</mi><mo>(</mo><msub><mi>p</mi><mtext>correct</mtext></msub><mo>)</mo></math></div>

| Probability of the correct token | Loss |
|---:|---:|
| 10% | 2.303 |
| 50% | 0.693 |
| 90% | 0.105 |
| 99% | 0.010 |

Our example gives a loss of 2.303. Moving the probability of `c` from 10% to 90% would bring that loss down to 0.105.

### Updating the model

Chemformer scores every non-padding target token, including tokens that were already visible to the encoder.

Through **backpropagation**, the model calculates how its parameters contributed to the loss. The Adam optimizer then updates the weights of both the encoder and decoder to reduce future reconstruction errors.

The authors repeated this process at a considerable scale.

| Training parameter | Value |
|---|---:|
| Training steps | 1,000,000 |
| GPUs | 4 × NVIDIA V100 |
| Batch size per GPU | 128 |
| Total batch size | 512 |
| Optimizer | Adam |
| Base pretraining time | 2.5 days |
| Large pretraining time | 6 days |

*Source: [Irwin et al. (2022), Section 2.4](https://iopscience.iop.org/article/10.1088/2632-2153/ac3ffb/meta).*

## 8. Chemformer Base and Large
{: #sec-8}

Both checkpoints use the same encoder–decoder design. Large adds two layers to each half of the model and doubles the width of the token vectors.

| Architecture parameter | Chemformer Base | Chemformer Large |
|---|---:|---:|
| Encoder layers | 6 | 8 |
| Decoder layers | 6 | 8 |
| Attention heads | 8 | 16 |
| Hidden dimension | 512 | 1,024 |
| Feed-forward dimension | 2,048 | 4,096 |
| Vocabulary size | 523 | 523 |
| Maximum sequence length | 512 | 512 |
| Total parameters | 44.68M | 236.22M |
| Parameters used for embedding extraction | 19.18M | 101.31M |

*Parameter counts calculated from the released [Base](https://az.box.com/s/7eci3nd9vy0xplqniitpk02rbg9q2zcq/file/854845333754) and [Large](https://az.box.com/s/7eci3nd9vy0xplqniitpk02rbg9q2zcq/file/854845339754) checkpoint metadata.*

### What changes for our chlorobenzene example?

Both models receive the same sequence.

```
^  Cl  c  1  c  c  c  c  c  1  &
```

However, the dimensionality of the encoder output changes.

| Model | Input tokens | Encoder output |
|---|---:|---:|
| Chemformer Base | 11 | 11 × 512 |
| Chemformer Large | 11 | 11 × 1,024 |

Large doubles the number of values per token. Both models accept up to 512 positions, including sequence boundaries.

### Why do we use fewer parameters for embedding extraction?

Although Chemformer Large contains approximately 236 million parameters, we only use around 101 million of them to extract molecular embeddings.

This is because embedding extraction requires only the token embedding layer and the encoder. The decoder and its output layer are unnecessary for this process.

Furthermore, both models remain **frozen** throughout our benchmark, meaning that none of their pretrained parameters are updated.

We’ll compare their solubility predictions in [Section 13](#sec-13).

<a class="return-top" href="#contents">↑ Contents</a>

## 9. How the authors adapted Chemformer to new tasks
{: #sec-9}

Once pretraining was complete, the authors adapted Chemformer to several downstream tasks through a process called **fine-tuning**.

During fine-tuning, the pretrained model continues training on a task-specific dataset, allowing its parameters to adapt to the new objective.

The authors investigated two categories of downstream tasks.

### 9.1 Sequence-to-sequence tasks

These tasks involve generating an output sequence from an input sequence, using both the encoder and decoder.

| Task | Input | Output |
|---|---|---|
| Reaction prediction | Reactants | Products |
| Retrosynthesis | Products | Possible reactants |
| Molecular optimization | Molecule and desired property changes | Modified molecule |

### 9.2 Molecular property prediction

Predicting molecular properties requires a different approach, since the desired output is a numerical value.

For these tasks, the authors used only the encoder and attached a small neural network called a **regression head**.

They also introduced special task tokens that specify which property the model should predict.

For solubility, the authors assigned one of the vocabulary’s reserved slots to `<ESOL>`. Here is the input schematically, with the sequence boundaries omitted.

```
<ESOL> Clc1ccccc1
```

After processing the sequence, the authors extracted the encoder output corresponding to the `<ESOL>` token and passed it through a multilayer perceptron (MLP).

```
<ESOL> Clc1ccccc1
         ↓
   Chemformer Encoder
         ↓
   <ESOL> token vector
         ↓
   Regression head (MLP)
         ↓
   Predicted solubility
```

The prediction was then compared with the experimental measurement using mean squared error (MSE), and the parameters of both the encoder and regression head were updated.

### 9.3 Multi-task learning

The authors trained a single property prediction model on three MoleculeNet datasets.

| Dataset | Property |
|---|---|
| ESOL | Aqueous solubility |
| FreeSolv | Hydration free energy |
| Lipophilicity | Octanol–water distribution coefficient |

This approach is known as **multi-task learning**.

*Source: [Irwin et al. (2022), Sections 2.2–2.3](https://iopscience.iop.org/article/10.1088/2632-2153/ac3ffb/meta).*

In our benchmark, the encoder stays frozen and receives no task token. That leaves us with one vector per token. Which vectors should our predictor use?

## 10. How we turn nine token vectors into one embedding
{: #sec-10}

Let's return to our chlorobenzene example.

When we pass its SMILES string through the frozen Chemformer Base encoder, we obtain an **11 × 512 matrix**.

```
^  Cl  c  1  c  c  c  c  c  1  &
```

Each of these 11 tokens has its own contextual representation consisting of 512 numerical values.

However, molecules have different SMILES lengths and therefore produce different numbers of token vectors. Our downstream machine learning algorithms require every molecule to have the same number of input features.

To solve this problem, we use a technique called **mean pooling**.

### 10.1 Mean pooling

First, we exclude the beginning and end tokens, along with any padding tokens.

```
Before    ^  Cl  c  1  c  c  c  c  c  1  &
After        Cl  c  1  c  c  c  c  c  1
```

We are now left with nine vectors, each containing 512 values.

We average each column separately. For instance, the first number in our molecular embedding is the average of the first numbers in the nine remaining vectors.

<div class="equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block" aria-label="The embedding e is the sum of the N retained token vectors divided by N"><mi mathvariant="bold">e</mi><mo>=</mo><mfrac><mn>1</mn><mi>N</mi></mfrac><munderover><mo>∑</mo><mrow><mi>i</mi><mo>=</mo><mn>1</mn></mrow><mi>N</mi></munderover><msub><mi mathvariant="bold">h</mi><mi>i</mi></msub></math></div>

Here, <i>N</i> counts the retained tokens, <b>h</b><sub>i</sub> is the encoder vector for the <i>i</i>th retained token and <b>e</b> is the molecular embedding.

For chlorobenzene, the transformation looks like this.

```
Encoder output       11 × 512
                         ↓
Remove special tokens 9 × 512
                         ↓
Mean pooling          1 × 512
```

Notice that the two ring closure tokens also contribute to the average. We are averaging token representations, including those that describe molecular connectivity.

<figure style="margin: 2rem 0;">
  <picture>
    <source media="(max-width: 620px)" type="image/svg+xml" srcset="./assets/chemformer/figure-4-fine-tuning-vs-frozen-mobile.svg">
    <source type="image/svg+xml" srcset="./assets/chemformer/figure-4-fine-tuning-vs-frozen.svg">
    <img src="./assets/chemformer/figure-4-fine-tuning-vs-frozen.png" alt="The original study fine-tunes Chemformer Base and an MLP together, using the vector at the ESOL task token. Our benchmark freezes the encoder, averages nine SMILES vectors and fits a separate ridge regressor. Both vectors have 512 values." style="display: block; width: 100%; height: auto;">
  </picture>
  <figcaption style="margin-top: 0.75rem; font-size: 0.9em; line-height: 1.5;"><em>Figure 4. Comparison between the original Chemformer fine-tuning approach and our frozen embedding extraction procedure. Both approaches produce a 512-dimensional representation using Chemformer Base. The original paper jointly trains the encoder and regression head, whereas our benchmark keeps the encoder frozen and trains a separate downstream predictor. Ridge regression is shown as an example.</em></figcaption>
</figure>

### 10.2 From one molecule to an entire dataset

Repeating this procedure for every molecule in our cleaned ESOL dataset produces the following feature matrices.

| Model | Molecules | Features | Matrix dimensions |
|---|---:|---:|---|
| Chemformer Base | 1,115 | 512 | 1,115 × 512 |
| Chemformer Large | 1,115 | 1,024 | 1,115 × 1,024 |

Each row represents one molecule. We chose mean pooling for this benchmark. With the encoder frozen, we can reuse the same matrix across all splits and predictors.

## 11. Predicting chlorobenzene’s solubility in Python
{: #sec-11}

We’ll use **Chemformer Base** and **ridge regression**, a linear model that penalizes large coefficients. Our target, **logS**, is the base-10 logarithm of solubility expressed in mol/L. A difference of one log unit corresponds to a tenfold difference in concentration.

### 11.1 Extracting the molecular embedding

[Download the example ZIP](./chemformer-example.zip). Its README explains how to set up the CPU environment and get the authors’ Base checkpoint. Run the two Python snippets in order in the same session. For a quick check using only the archived numbers, skip to [Appendix A.5](#check-scores).

```python
import torch
from chemformer_base import load_base, load_example_fit

model, tokenizer = load_base()
device = "cpu"

smiles = "Clc1ccccc1"

# Tokenize the molecule
ids = tokenizer.encode([smiles])[0]
ids = ids.to(device).long().view(-1, 1)

# No padding is needed for a single molecule
mask = torch.zeros_like(ids, dtype=torch.bool)

# Extract contextual representations
model.eval()

with torch.no_grad():
    hidden = model.encode({
        "encoder_input": ids,
        "encoder_pad_mask": mask
    })

# Exclude boundary tokens and apply mean pooling
embedding = hidden[1:-1].mean(dim=0).cpu().numpy()

print(embedding.shape)
```

**Output**

```text
(1, 512)
```

The encoder returns a tensor of shape `(11, 1, 512)`. The middle axis represents our one molecule. Slicing with `[1:-1]` removes the two boundary positions. A padded batch needs a separate mask for each molecule.

### 11.2 Training the downstream predictor

For this example, we use the fifth grouped-random split from our ESOL benchmark.

| Dataset partition | Molecules |
|---|---:|
| Training | 669 |
| Validation | 223 |
| Testing | 223 |

We chose the regularization strength on the validation set, then refit ridge on all 892 training and validation molecules. We used those 892 molecules to calculate the feature and target means and standard deviations for the final fit. **Chlorobenzene was one of the 223 held-out test molecules.**

### 11.3 Making the prediction

The download includes a **CPU reconstruction of this ridge fit**. We use its saved preprocessing statistics to standardize the embedding, apply the fitted coefficients and intercept, then convert the result back to logS.

```python
fit = load_example_fit()

# Apply the fitted feature preprocessing
stats = fit["preprocessing"]

x = embedding[:, stats["mask"]]
x = (x - stats["mean"]) / stats["scale"]

# Apply ridge regression
weights = fit["model"]
score = x @ weights[:-1] + weights[-1]

# Restore the original target scale
mean, std = fit["target_transform"]
prediction = mean + std * score[0]

print(round(prediction, 3))
```

The CPU example prints `-2.335`. The following values come from the original ESOL experiment, rounded to three decimal places.

| Quantity | Value |
|---|---:|
| Predicted solubility | −2.335 |
| Experimental solubility | −2.380 |
| Absolute error | 0.045 |

### 11.4 How good is this prediction?

The prediction is 0.045 log units too high, or about **11% above** the measured concentration. How typical is that? To judge the model across molecules, we use **root mean squared error (RMSE)**. We square each error in logS, average those squares and take the square root. Larger errors carry more weight.

| Evaluation level | Error |
|---|---:|
| Chlorobenzene — absolute error | 0.045 |
| All 223 test molecules — RMSE | 0.643 |
| Mean RMSE across five repetitions | 0.659 |

We calculate an RMSE for each test set and then average the five RMSEs. The small error on chlorobenzene illustrates how the predictor works. The five-run mean tells us much more about its performance.

<a class="return-top" href="#contents">↑ Contents</a>

## 12. What did the original paper find?
{: #sec-12}

The authors compared a model trained from scratch with three pretrained variants, one for each reconstruction task in [Section 6](#sec-6). They also tested **Morgan fingerprints**, which encode local atom neighborhoods as bits, with **support vector regression (SVR)**.

### 12.1 ESOL results

The paper reports means across 20 random splits. Lower RMSE and higher R² (the coefficient of determination) indicate better predictions.

| Model | RMSE ↓ | R² ↑ |
|---|---:|---:|
| Morgan + SVR | 1.031 | 0.766 |
| Chemformer — Random initialization | 0.803 | 0.855 |
| Chemformer — Masking | 0.657 | 0.903 |
| Chemformer — Augmentation | 0.652 | 0.904 |
| **Chemformer — Combined** | **0.633** | **0.910** |

*Source: [Irwin et al. (2022), Table 3](https://iopscience.iop.org/article/10.1088/2632-2153/ac3ffb/meta).*

All three pretrained variants had lower mean RMSE than the model trained from scratch. Masking and augmentation were close, and Combined had the lowest mean. The reported averages alone cannot tell us whether the differences between objectives are statistically significant.

### 12.2 How much does pretraining help?

Moving from 0.803 to 0.633 is a **21.2% reduction in mean RMSE**. How much of that gain can we credit to pretraining?

However, an important detail appears in the paper's [supplementary material](https://iopscience.iop.org/article/10.1088/2632-2153/ac3ffb/data).

| Architecture parameter | Random initialization | Pretrained |
|---|---:|---:|
| Encoder layers | 2 | 6 |
| Hidden dimension | 256 | 512 |
| Attention heads | 8 | 8 |
| Feed-forward dimension | 1,024 | 2,048 |

The authors independently optimized the architecture of the randomly initialized model to reduce overfitting.

Consequently, although the results support the usefulness of pretraining, we cannot attribute the entire performance difference exclusively to pretraining.

### 12.3 How does this relate to our benchmark?

The paper asks how well the encoder can adapt when training on labeled molecules. We ask how much a separate predictor can learn from the encoder’s existing representations **when we leave its weights untouched**.

## 13. Did the larger model help in our benchmark?
{: #sec-13}

Chemformer Large uses approximately 101 million parameters for embedding extraction, compared with 19 million for Chemformer Base.

Does this fivefold increase in model size translate into better molecular representations?

### 13.1 Benchmark results

We compared the two checkpoints with Morgan fingerprints (radius 2, 2,048 bits). Each number below is a mean test RMSE over five repetitions.

- **Grouped-random** assigns molecular groups to partitions at random. **Scaffold** also keeps molecules with the same nonempty ring-and-linker framework together.
- **Ridge** fits a regularized linear model. **SVR** uses a radial basis function kernel. **Main-flexible** selects among ridge, random forest, XGBoost and an MLP by validation RMSE for each representation and split repetition.

| Split | Predictor | Morgan | Base | Large |
|---|---|---:|---:|---:|
| Grouped-random | Ridge | 1.195 | 0.659† | **0.651** |
| Grouped-random | Main-flexible | 1.072 | 0.620† | **0.611†** |
| Grouped-random | SVR | 1.070 | **0.640** | 0.651 |
| Scaffold | Ridge | 1.351 | **0.693** | 0.720 |
| Scaffold | Main-flexible | 1.276 | 0.694‡ | **0.687** |
| Scaffold | SVR | 1.265 | **0.676** | 0.683 |

*Bold marks the lowest mean in each row. Symbols mark improvements over Morgan with Holm-adjusted p ≤ 0.05 in the main (†) or exploratory (‡) family.*

An MLP won the validation comparison in all 20 main-flexible runs for Chemformer, across the two checkpoints, two splitting strategies and five repetitions.

### 13.2 Chemformer versus Morgan fingerprints

Both checkpoints had lower mean RMSE than Morgan in every row. Chemformer Large’s best score, **0.611**, came on the grouped-random split with main-flexible prediction. Morgan scored 1.072 in the same condition, a **43% reduction** in RMSE for Large.

We compared errors on the same five repetitions using a two-sided paired t-test with the Nadeau–Bengio correction for overlapping splits. We applied Holm correction separately across the original benchmark’s 20 main and 142 exploratory tests.

**Four of the twelve Chemformer–Morgan comparisons passed.** The three main findings were Base with ridge and both checkpoints with main-flexible prediction on grouped-random splits. The exploratory finding was Base with main-flexible prediction on scaffold splits.

Why does **0.694** carry a symbol when **0.687** is lower? On that scaffold row, Base’s advantage over Morgan varied less across the five repetitions. The standard deviation of the paired RMSE differences was 0.034 for Base and 0.097 for Large. Their adjusted p-values against Morgan were 0.0021 and 0.1132, respectively. Neither test compares Base directly with Large.

### 13.3 Chemformer Base versus Large

On that same scaffold row, the direct comparison between Base and Large gave an adjusted p-value of 1.00. Here is how the two checkpoints compared across all six conditions.

| Model | Conditions with lower mean RMSE | Statistically significant wins |
|---|---:|---:|
| Chemformer Base | 3 | 0 |
| Chemformer Large | 3 | 0 |

**Neither checkpoint showed a consistent advantage on ESOL.** None of the six direct comparisons passed Holm correction. With five repetitions per condition, the results leave room for differences in either direction.

These checkpoints also differ in depth, vector width and training settings. The comparison tells us how the released models performed, without isolating the effect of parameter count.

### 13.4 Did we outperform the original paper?

The paper reports **0.633** for fine-tuned Combined Base. Our best result was **0.611** with frozen Combined Large and an MLP. Several things changed at once.

| Experimental setting | Original paper | Our benchmark |
|---|---|---|
| Encoder for these scores | Fine-tuned Base | Frozen Large |
| Learning strategy | Multi-task | Single-task |
| ESOL molecules | 1,128 | 1,115 |
| Training/validation/test | 75/10/15% | 60/20/20% |
| Splitting strategy | Random with overlap restrictions | Grouped-random and scaffold |
| Repetitions per strategy | 20 | 5 |

The authors kept all 211 ESOL molecules shared with another task in training, so those molecules could never enter their test sets. Their Morgan SVR used a Tanimoto kernel. Ours used a radial basis function kernel.

To test whether freezing beats fine-tuning, we would need to compare both approaches on the same checkpoint, molecules and splits under matched training conditions.

For a detailed comparison with all other evaluated models, including statistical tests and uncertainty estimates, see our [complete ESOL benchmark results](https://spyrosanagnosto.github.io/ml-blog/esol-results.html).

## 14. Where did the prediction come from?
{: #sec-14}

The string `Clc1ccccc1` gives us nine SMILES tokens. Chemformer Base turns each one into a vector with 512 values. We average those nine vectors to describe a single molecule.

The link to solubility comes from the measurements on the 892 molecules used to fit ridge regression. Applied to chlorobenzene, that fit predicted **−2.335**. Its measured logS was **−2.380**.

Across ESOL, both frozen checkpoints gave lower mean errors than Morgan in every condition. Large and Base split the six comparisons evenly. For this dataset, we found useful information in both embeddings and no clear advantage for the larger model.

That leaves a question our scores alone cannot answer. **Which chemical features does Chemformer encode, and how does the predictor use them?**

<a class="return-top" href="#contents">↑ Contents</a>

## Technical appendix — Reproducing the example
{: #appendix}

For a prediction from SMILES, follow [A.1–A.4](#resources). To check the reported arithmetic using only Python 3 and the saved values, go straight to [A.5](#check-scores).

### A.1 Model checkpoints and source code
{: #resources}

Both pretrained checkpoints are publicly available through the original Chemformer repository.

| Resource | Link |
|---|---|
| Original paper | [Irwin et al. (2022)](https://doi.org/10.1088/2632-2153/ac3ffb) |
| Supplementary material | [IOPscience](https://iopscience.iop.org/article/10.1088/2632-2153/ac3ffb/data) |
| Chemformer implementation | [GitHub](https://github.com/MolecularAI/Chemformer/tree/53a2819076bd16f36131839c7fb88157cfc2ce92) |
| Chemformer Combined Base | [Download checkpoint](https://az.box.com/s/7eci3nd9vy0xplqniitpk02rbg9q2zcq/file/854845333754) |
| Chemformer Combined Large | [Download checkpoint](https://az.box.com/s/7eci3nd9vy0xplqniitpk02rbg9q2zcq/file/854845339754) |
| Tokenizer vocabulary | [bart_vocab.json](https://github.com/MolecularAI/Chemformer/blob/53a2819076bd16f36131839c7fb88157cfc2ce92/bart_vocab.json) |

### A.2 Software environment

The following software versions were used for Chemformer embedding extraction in our benchmark.

| Software | Version |
|---|---|
| Python | 3.7.11 |
| PyTorch | 1.8.1+cu111 |
| PyTorch Lightning | 1.2.3 |
| NumPy | 1.21.6 |
| SciPy | 1.7.3 |
| RDKit | 2022.9.3 |

These are historical dependencies required by the original implementation. We recommend using a dedicated environment.

The companion includes the pinned dependencies and setup instructions for Linux on x86-64. Download the pretrained weights separately.

### A.3 Extracting molecular embeddings

**[Download the Chemformer example package](./chemformer-example.zip)**

After preparing the environment and downloading the Base checkpoint, we can extract the chlorobenzene embedding using the provided Python functions.

```python
from chemformer_base import load_base
from chemformer_base import embed_chlorobenzene

model, tokenizer = load_base()

embedding = embed_chlorobenzene(model, tokenizer)

print(embedding.shape)
```

The expected output shape is `(1, 512)`.

The extraction procedure follows the settings used in our benchmark.

| Setting | Value |
|---|---|
| Input SMILES | Canonical isomeric |
| Encoder weights | Frozen |
| Model mode | Evaluation |
| SMILES augmentation | Disabled |
| Random masking | Disabled |
| Hidden representation | Final encoder layer |
| Pooling | Mean pooling |
| Boundary tokens | Excluded |
| Padding tokens | Excluded |
| Output precision | Float32 |

The companion runs on CPU. The benchmark extracted embeddings on GPU. Small numerical differences are expected.

### A.4 Ridge regression configuration

The chlorobenzene prediction presented in Section 11 corresponds to the following experimental configuration.

| Parameter | Value |
|---|---|
| Dataset | ESOL |
| Representation | Chemformer Combined Base |
| Splitting strategy | Grouped-random |
| Repetition | 5 |
| Split seed | 4 |
| Predictor | Ridge regression |
| Selected regularization λ | 0.1 |
| Final training molecules | 892 |
| Test molecules | 223 |
| Feature standardization | Enabled |
| Target standardization | Enabled |

The ZIP includes `ridge_cpu.npz`, a reconstruction of the fitted coefficients, intercept and preprocessing statistics. We used the original validation choice and refit on the same 892 molecules using CPU embeddings. In our check, the largest absolute difference from the archived predictions across the 223 test molecules was below 0.000002 log units.

We minimize the **mean** squared error plus λ times the sum of squared coefficients. For a ridge implementation that uses the **sum** of squared errors, with the same standardized inputs and unpenalized intercept, we multiply by the number of fitting examples.

<div class="equation"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block" aria-label="Alpha equals N times lambda, or 892 times 0.1, which equals 89.2"><mi>α</mi><mo>=</mo><mi>N</mi><mi>λ</mi><mo>=</mo><mn>892</mn><mo>×</mo><mn>0.1</mn><mo>=</mo><mn>89.2</mn></math></div>

### A.5 Verifying the experimental results
{: #check-scores}

Unpack the [example ZIP](./chemformer-example.zip) and run this command inside the extracted folder. It uses only the Python standard library.

```bash
python3 check_scores.py
```

**Output**

```text
Archived prediction: -2.335
Measured logS: -2.380
Absolute error: 0.045
Repetition 5 RMSE (archived): 0.643
Mean RMSE over five repetitions: 0.659
```

The script calculates the absolute error from one archived prediction and measurement, then averages five saved test RMSEs. The fifth RMSE comes from all 223 held-out molecules and cannot be calculated from chlorobenzene alone. The README also shows how to compare the five rows with the published ESOL tables.

### Further reading

- [Inside ESOL: Exploring Molecular Solubility](https://spyrosanagnosto.github.io/ml-blog/esol-audit.html)
- [Molecular Embedding Benchmark Methods](https://spyrosanagnosto.github.io/ml-blog/benchmark-methods.html)
- [Benchmarking Molecular Embeddings on ESOL](https://spyrosanagnosto.github.io/ml-blog/esol-results.html)
