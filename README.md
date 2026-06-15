# Colon Cancer Gene Expression Analysis — Feature Selection & Dimensionality Reduction

A comparative study of feature selection and dimensionality reduction techniques on a high-dimensional colon cancer gene expression dataset. The project investigates which genes are most informative for classification and how different selection strategies behave when the number of features vastly exceeds the number of samples.

> **Dataset**: Colon Cancer Gene Expression Dataset
> **Features**: ~2000 gene expression measurements
> **Samples**: 62 tissue samples
> **Challenge**: High-dimensional, low-sample-size classification problem
> **Goal**: Identify the most relevant genes and evaluate dimensionality reduction techniques

---

## Repository Structure

```text
cc2-FS.ipynb           # Feature selection benchmarking (filter, wrapper, embedded)
coloncancer.ipynb      # PCA analysis and dimensionality reduction experiments
```

---

## Notebooks

### 1. `cc2-FS.ipynb` — Feature Selection Benchmarking

This notebook compares multiple feature selection approaches to determine which genes contribute most strongly to class discrimination.

The study evaluates representatives from the three major categories of feature selection:

#### Filter Methods

Feature relevance is evaluated independently of any predictive model.

**Methods explored**

* Variance Threshold
* Correlation-based filtering
* Univariate statistical tests
* Information-theoretic scoring methods

**Advantages**

* Fast computation
* Model agnostic
* Suitable for extremely high-dimensional datasets

---

#### Wrapper Methods

Feature subsets are evaluated directly using a predictive model.

**Methods explored**

* Recursive Feature Elimination (RFE)
* Sequential Forward Selection
* Sequential Backward Selection

**Characteristics**

* Captures feature interactions
* Typically higher computational cost
* Often yields stronger predictive subsets

---

#### Embedded Methods

Feature selection is performed during model training.

**Methods explored**

* LASSO (L1 Regularization)
* Tree-Based Feature Importance
* Regularized classifiers

**Advantages**

* Balances performance and computational efficiency
* Produces interpretable rankings of genes

---

#### Analysis Performed

* Feature ranking comparison across methods
* Identification of consistently selected genes
* Evaluation of selected feature subsets
* Reduction of dimensionality prior to classification

**Output**

The notebook highlights genes repeatedly identified as important across multiple selection strategies, providing a more robust estimate of biological relevance than any single method alone.

---

### 2. `coloncancer.ipynb` — PCA Exploration

This notebook investigates dimensionality reduction using Principal Component Analysis (PCA).

The primary objective is to determine how much information contained in thousands of genes can be represented by a smaller set of orthogonal components.

#### Workflow

**Data Preparation**

* Dataset loading
* Missing value verification
* Feature standardization

**Principal Component Analysis**

* Computation of principal components
* Explained variance analysis
* Cumulative variance curves

**Visualization**

* Projection onto principal component space
* Two-dimensional sample visualization
* Class separation analysis

---

#### Key Questions

* How many principal components capture most of the dataset variance?
* Can PCA reveal natural clustering of cancer samples?
* How much dimensionality reduction is possible without major information loss?

---

#### Outputs

* Explained variance ratios
* Scree plots
* Cumulative variance plots
* PCA projections of the samples

These visualizations provide insight into the intrinsic structure of the gene expression space and the feasibility of dimensionality reduction before model training.

---

## Dataset Characteristics

| Property  | Value                             |
| --------- | --------------------------------- |
| Samples   | 62                                |
| Features  | ~2000 genes                       |
| Data Type | Gene Expression                   |
| Task      | Cancer Classification             |
| Domain    | Bioinformatics / Machine Learning |

The dataset exhibits the classic **"large p, small n"** problem:

* Thousands of features
* Very few samples
* High risk of overfitting
* Strong need for feature selection and dimensionality reduction

---

## Requirements

```bash
pip install numpy pandas matplotlib seaborn scikit-learn
```

---

## Research Objectives

* Compare filter, wrapper, and embedded feature selection methods.
* Identify genes consistently ranked as important.
* Study the effect of dimensionality reduction using PCA.
* Improve model interpretability by reducing feature space.
* Explore preprocessing strategies for high-dimensional biological data.

---

## Notes

* The project focuses on **feature discovery and dimensionality reduction**, rather than building a final production classifier.
* Due to the extremely small sample size relative to the number of genes, feature selection plays a critical role in preventing overfitting.
* The notebooks are intended as exploratory and comparative studies, allowing different methodologies to be evaluated on the same dataset.
* Results should be interpreted as statistical indicators of importance rather than definitive biological conclusions.
