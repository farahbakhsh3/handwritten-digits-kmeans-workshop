# Handwritten Digits Clustering with K-Means

A Persian, classroom-ready Jupyter workshop introducing **unsupervised learning** through K-Means clustering on the Scikit-learn handwritten digits dataset.

> **Important:** This project does not train a digit recognizer. K-Means discovers groups from pixel similarity without seeing digit labels. Ground-truth labels are used only after clustering to evaluate and interpret the groups.

## Learning objectives

By completing the notebook, learners will be able to:

- Explain the difference between classification and clustering.
- Load and explore the built-in `sklearn.datasets.load_digits` dataset.
- Understand the 8×8 image representation and 64-dimensional feature vectors.
- Fit K-Means with `k-means++` initialization and reproducible settings.
- Visualize cluster centroids as 8×8 grayscale images.
- Explain why cluster IDs do not correspond to digit labels.
- Evaluate clustering using ARI, NMI, Silhouette, and a carefully qualified matched accuracy.
- Use the Hungarian algorithm to find a one-to-one cluster/label mapping for descriptive evaluation.
- Visualize the data in 2D and 3D using PCA.
- Inspect disagreement cases and compare experimental configurations.
- Understand the limitations of dimensionality reduction and unsupervised evaluation.

## Dataset

The notebook uses the dataset bundled with Scikit-learn; no external dataset download is required.

| Property | Value |
|---|---:|
| Samples | 1,797 |
| Classes | 10 (digits 0–9) |
| Image dimensions | 8 × 8 |
| Features per sample | 64 |
| Pixel intensity range | 0–16 |

## Repository layout

```text
handwritten-digits-kmeans-workshop/
├── handwritten_digits_kmeans_workshop.ipynb
├── README.md
├── LICENSE
├── requirements.txt
└── .gitignore
```

## Quick start

### 1. Clone

```bash
git clone https://github.com/<YOUR-USERNAME>/handwritten-digits-kmeans-workshop.git
cd handwritten-digits-kmeans-workshop
```

### 2. Create and activate a virtual environment

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Linux/macOS:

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

Open `handwritten_digits_kmeans_workshop.ipynb` and run the notebook from top to bottom.

You can also use Jupyter Notebook:

```bash
jupyter notebook
```

## Notebook contents

1. Environment setup and imports
2. Dataset loading and structure
3. Exploratory data analysis
4. K-Means intuition and objective function
5. Baseline clustering in the original 64-dimensional feature space
6. Centroid visualization
7. Clustering evaluation
8. Confusion matrix and Hungarian matching
9. PCA 2D and 3D visualization
10. Disagreement / error inspection
11. Experiments with different values of K
12. Raw pixels vs. StandardScaler
13. PCA-before-K-Means vs. PCA-for-visualization
14. Initialization sensitivity
15. Optional supervised KNN comparison
16. Discussion questions and student exercises

## Evaluation: read this carefully

### Cluster labels are arbitrary

K-Means cluster IDs are identifiers, not semantic digit labels. Cluster 0 is not inherently digit 0. Comparing `clusters == y` directly is therefore invalid as a digit accuracy calculation.

### Hungarian-matched accuracy

The notebook uses `scipy.optimize.linear_sum_assignment` to find a one-to-one mapping between clusters and true labels. The resulting matched accuracy is useful as a classroom illustration, but it is not equivalent to ordinary supervised classification accuracy. It assumes a one-to-one correspondence and can hide the fact that a real cluster may contain multiple digits or a digit may be split across clusters.

### Recommended complementary metrics

- **Adjusted Rand Index (ARI):** agreement between two partitions, adjusted for chance.
- **Normalized Mutual Information (NMI):** shared information between predicted clusters and true labels.
- **Silhouette Score:** geometric cohesion/separation, without requiring true labels.

Use multiple metrics and inspect the data. No single score fully describes clustering quality.

### PCA is a visualization tool in the baseline experiment

The main K-Means model is fitted on the original 64-dimensional vectors. PCA is then used to project the samples into 2D or 3D for visualization. The 3D projection preserves only part of the dataset variance; apparent overlap in the plot does not necessarily mean the original-space clusters overlap to the same degree.

The notebook also contains a separate experiment in which PCA is applied before K-Means. Do not confuse these two pipelines.

### Train/test caveat

The primary notebook experiment clusters the complete dataset and uses labels afterward for descriptive evaluation. It is not a held-out generalization benchmark. An optional section demonstrates a more careful train/test workflow where the cluster-to-digit mapping is learned on the training split and then applied unchanged to the test split.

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

1. Predict which digits may be grouped together before running K-Means.
2. Change K from 2 to 15 and compare ARI and NMI.
3. Compare raw pixel features with StandardScaler.
4. Visualize the centroids and explain why some are ambiguous.
5. Inspect the cluster with the highest mixture of true labels.
6. Explain why 3D PCA is not a complete representation of the original 64D space.
7. Compare K-Means with Agglomerative Clustering or Gaussian Mixture Models.
8. Repeat experiments with different random seeds and discuss stability.

## Requirements

See [`requirements.txt`](requirements.txt). The project is designed for Python 3.10+.

## References

- [Scikit-learn Digits dataset](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_digits.html)
- [Scikit-learn clustering guide](https://scikit-learn.org/stable/modules/clustering.html)
- [Scikit-learn PCA guide](https://scikit-learn.org/stable/modules/decomposition.html)
- [SciPy linear_sum_assignment](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.linear_sum_assignment.html)

## License

This project is licensed under the **GNU General Public License v3.0 only** (`GPL-3.0-only`). See [`LICENSE`](LICENSE).

The correct license identifier is **GPL-3.0-only** (not “GNU3” as a formal SPDX identifier).

---

Educational material. Results can vary with library versions and algorithm initialization.