# Handwritten Digits Clustering with K-Means

[فارسی](README.md)

A classroom-ready Jupyter workshop introducing **unsupervised learning** through K-Means clustering on the handwritten digits dataset included in Scikit-learn.

The notebook combines conceptual explanations, mathematical foundations, visualizations, evaluation metrics, controlled experiments, and student exercises.

> **Important:** This is an **unsupervised clustering** project, not a digit-recognition or classification model. K-Means groups samples based on pixel-feature similarity without using digit labels during fitting. True labels are used afterward for evaluation and interpretation only.

## Learning objectives

By completing this workshop, learners will be able to:

- Explain the difference between supervised classification and unsupervised clustering.
- Load and explore the built-in `sklearn.datasets.load_digits` dataset.
- Understand the 8×8 image representation and 64-dimensional feature vectors.
- Fit K-Means with `k-means++` initialization and reproducible settings.
- Visualize cluster centroids as 8×8 grayscale images.
- Explain why cluster IDs do not inherently correspond to digit labels.
- Evaluate clustering with ARI, NMI, Silhouette, and qualified matched accuracy.
- Use the Hungarian algorithm for one-to-one cluster/label matching.
- Visualize the data in 2D and 3D with PCA.
- Inspect disagreements and compare experimental configurations.
- Recognize the limitations of dimensionality reduction and unsupervised evaluation.

## Dataset

The notebook uses Scikit-learn's built-in Digits dataset. No external download is required.

| Property | Value |
|---|---:|
| Samples | 1,797 |
| Classes | 10 (digits 0–9) |
| Image dimensions | 8 × 8 |
| Features per sample | 64 |
| Pixel intensity range | 0–16 |

## Repository structure

```text
handwritten-digits-kmeans-workshop/
├── handwritten_digits_kmeans_workshop.ipynb
├── README.md
├── README.en.md
├── LICENSE
├── requirements.txt
└── .gitignore
```

## Quick start

### 1. Clone the repository

```bash
git clone https://github.com/farahbakhsh3/handwritten-digits-kmeans-workshop.git
cd handwritten-digits-kmeans-workshop
```

### 2. Create and activate a virtual environment

```bash
python -m venv .venv
```

**Windows PowerShell:**

```powershell
.venv\Scripts\Activate.ps1
```

**Linux / macOS:**

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Launch Jupyter

```bash
jupyter lab
```

Open `handwritten_digits_kmeans_workshop.ipynb` and run the notebook from top to bottom. You can also launch the classic interface with `jupyter notebook`.

## Notebook contents

1. Environment setup and imports
2. Dataset loading and structure
3. Exploratory data analysis
4. K-Means intuition and objective function
5. Baseline clustering in the original 64-dimensional space
6. Centroid visualization
7. Clustering evaluation
8. Confusion matrix and Hungarian matching
9. PCA 2D and 3D visualization
10. Disagreement and error inspection
11. Experiments with different values of K
12. Raw pixels vs. StandardScaler
13. PCA before K-Means vs. PCA for visualization
14. Initialization sensitivity
15. Optional supervised KNN comparison
16. Discussion questions and student exercises

## Evaluation: important caveats

### Cluster labels are arbitrary

K-Means cluster IDs are identifiers, not semantic digit labels. Cluster 0 does not inherently mean digit 0. Therefore, directly comparing `clusters == y` is not a valid digit-accuracy calculation.

### Hungarian-matched accuracy

The notebook uses `scipy.optimize.linear_sum_assignment` to find a one-to-one mapping between clusters and true labels. This matched accuracy is useful for classroom interpretation, but it is **not equivalent to ordinary supervised classification accuracy**. A one-to-one mapping can conceal the fact that a cluster may contain multiple digits or that one digit may be split across multiple clusters.

### Complementary metrics

- **Adjusted Rand Index (ARI):** Measures agreement between two partitions while adjusting for chance.
- **Normalized Mutual Information (NMI):** Measures shared information between cluster assignments and true labels.
- **Silhouette Score:** Measures geometric cohesion and separation without requiring true labels.

Use multiple metrics and inspect the samples. No single score fully describes clustering quality.

### PCA in the baseline experiment

The main K-Means model is fitted on the original 64-dimensional feature vectors. PCA is then used to project samples into 2D or 3D for visualization. These projections preserve only part of the original variance; apparent overlap in a plot does not necessarily imply the same degree of overlap in the original feature space.

The notebook also includes a separate experiment in which PCA is applied **before** K-Means. These are two different pipelines and should not be confused.

### Train/test caveat

The primary experiment clusters the complete dataset and uses labels afterward for descriptive evaluation. It is not a held-out generalization benchmark. An optional section demonstrates a more careful train/test workflow: fit K-Means on the training split, learn the cluster-to-digit mapping using training labels only, and apply that mapping unchanged to the test split.

## Suggested classroom plan

| Session | Topic | Suggested time |
|---|---|---:|
| 1 | Classification vs. clustering; dataset exploration | 20 min |
| 2 | K-Means intuition and baseline implementation | 25 min |
| 3 | Centroids and evaluation metrics | 25 min |
| 4 | PCA 2D/3D visualization | 20 min |
| 5 | Error analysis and experiments | 30 min |
| 6 | Student exercises and discussion | 20 min |

## Student exercises

1. Before running K-Means, predict which digits may be grouped together.
2. Change K from 2 to 15 and compare ARI and NMI.
3. Compare raw pixel features with StandardScaler.
4. Visualize the centroids and explain why some are ambiguous.
5. Inspect the cluster with the highest mixture of true labels.
6. Explain why 3D PCA is not a complete representation of the original 64D space.
7. Compare K-Means with Agglomerative Clustering or Gaussian Mixture Models.
8. Repeat experiments with different random seeds and discuss stability.

## Requirements

See [`requirements.txt`](requirements.txt) for the Python dependencies. The project is designed for **Python 3.10 or newer**.

## References

- [Scikit-learn Digits dataset](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_digits.html)
- [Scikit-learn clustering guide](https://scikit-learn.org/stable/modules/clustering.html)
- [Scikit-learn PCA guide](https://scikit-learn.org/stable/modules/decomposition.html)
- [SciPy linear_sum_assignment](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.linear_sum_assignment.html)

## License

This project is licensed under the **GNU General Public License v3.0 only** (`GPL-3.0-only`). See [`LICENSE`](LICENSE).

The correct SPDX identifier is `GPL-3.0-only`.
