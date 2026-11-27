# Network Intrusion Detection: Supervised vs Unsupervised Anomaly Detection

Comparing shallow and deep, supervised and unsupervised methods for detecting attacks in **network connection records** (KDD-style features).

## Approach

| Notebook | What it covers |
|---|---|
| [`01_unsupervised_clustering.ipynb`](01_unsupervised_clustering.ipynb) | Dataset characterisation and correlation analysis (Cramér's V); K-Means and DBSCAN clustering; PCA and t-SNE visualisation |
| [`02_shallow_vs_deep.ipynb`](02_shallow_vs_deep.ipynb) | Supervised baselines vs one-class models; an autoencoder trained on normal traffic; One-Class SVM on the autoencoder bottleneck; hyper-parameter search |

**Key takeaway:** unsupervised detectors trained only on normal traffic generalise poorly to unseen attack types. Comparing validation and test performance shows how quickly detection degrades under distribution shift, which is a familiar problem in real SOC detection engineering.

## Stack
`Python` · `PyTorch` · `scikit-learn` · `Pandas` · `SciPy`

## Run
```bash
pip install -r requirements.txt
jupyter lab
```

*Course project, MSc Cybersecurity Engineering, Politecnico di Torino.*
