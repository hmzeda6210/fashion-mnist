# ECS708 – Fashion-MNIST Coursework

Classification, neural networks, regularisation, clustering and representations on Fashion-MNIST.
Everything is in one notebook: `cw_hamza.ipynb`.

## Setup

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Data

Fashion-MNIST is downloaded automatically by `torchvision` into `data/` the first time the notebook runs. `data/` is not tracked by Git.

## Run

Open `cw_hamza.ipynb` and choose **Restart → Run All**. The cells run top to bottom with no manual steps.

## Structure

```
cw_hamza.ipynb    the full coursework (Parts 0–6)
splits/           saved train / val / test and clustering indices (splits.npz)
results/          training histories, experiment registers, cached MLP features
figures/          all figures used in the notebook
requirements.txt  pinned package versions
```

## Reproducibility

- Data split: stratified, `SPLIT_SEED = 42`, indices saved in `splits/splits.npz`
- Training subset: 10,000 images (CPU option); validation 10,000; test 10,000, used once in Part 5.2
- Clustering subset: 3,000 images taken from training data never seen by the MLP
- Training seeds: 0, 1, 2 (`torch`, `numpy`, `random` and the DataLoader generator)
- K-means: K = 7, k-means++, n_init = 10, random_state = 0

## Hardware

MacBook Pro, Apple M5 Pro, 24 GB RAM, macOS Tahoe 26.6.2. Everything runs on CPU.

| Step | Approx. time |
|---|---|
| Logistic regression, C sweep (6 models) | ~4 s |
| Decision tree, depth sweep (11 trees) | ~16 s |
| Baseline MLP, 30 epochs | ~2 s |
| Large MLP, 30 epochs | ~10 s |
| K-means sweep, K = 2–20 | ~6 s |
| Ward clustering (500 images) | ~2 s |
| Feature extraction / ensemble prediction | < 1 s |
