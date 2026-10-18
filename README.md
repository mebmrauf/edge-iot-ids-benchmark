# Federated Tree Ensembles vs Neural and Spiking Networks for IoT Intrusion Detection under Label Skew

Code, data splits, trained models and results for the paper of the same title (B M Rauf, Azmari Sultana, Sayeba Nasir, Raiyan Rahman and Jannatun Noor Mukta; submitted to *Internet of Things*, Elsevier).

The study compares Decision Tree and XGBoost models with an artificial neural network (ANN) and a spiking neural network (SNN) for IoT intrusion detection. Every model is trained centrally and with 15 simulated federated clients, under an IID split and under Dirichlet label skew (α = 2.0, 1.0 and 0.5), on four public datasets. All four datasets are mapped to one shared 8-class label set: Benign, DDoS, DoS, Reconnaissance, BruteForce, WebAttack, Malware and Spoofing.

## Repository contents

```
.
├── Models.ipynb                  # the full pipeline: preprocessing, training, evaluation, statistics, paper figures
├── data/
│   └── splits/<dataset>/seed42/  # processed splits used in the paper
│       ├── train.parquet
│       ├── val.parquet
│       ├── test.parquet
│       └── scaler.json           # feature scaler fitted on the training split (neural models only)
└── outputs/
    ├── checkpoints/              # trained models (.pth for ANN/SNN and other neural models, .pkl for trees)
    ├── metrics/                  # per-run results: metrics, classification reports, confusion matrices, energy logs
    ├── figures/                  # per-run plots: confusion matrices, training curves, client distributions
    └── statistical_analysis/     # Friedman/Nemenyi and Wilcoxon results, macro-F1 matrices
```

`<dataset>` is one of `edgeiiot`, `cicids2017`, `ciciot2023` and `toniot_network`.

## Datasets

The raw datasets are not included here; they are available from their original sources:

| Key in the code | Dataset | Expected location under `Datasets/` |
|---|---|---|
| `edgeiiot` | Edge-IIoTset | `Edge-IIoTset.csv` |
| `cicids2017` | CICIDS2017 | `CICIDS2017/*.csv` |
| `ciciot2023` | CICIoT2023 | `CICIoT2023/*.csv` |
| `toniot_network` | ToN-IoT (Network) | `TON-IoT/Processed_Network_dataset/*.csv` |

The raw files are needed only to rebuild the splits. When `data/splits/<dataset>/seed42/train.parquet` already exists, the notebook loads the saved splits instead of rebuilding them, so the experiments can be rerun from this repository alone.

## Setup

The experiments were run with Python 3.12 on one desktop computer (Intel Core i5-12400, 32 GB RAM, NVIDIA GeForce RTX 3060 Ti). Install the libraries the notebook uses:

```bash
pip install numpy pandas pyarrow scipy scikit-learn xgboost torch snntorch matplotlib seaborn joblib tqdm jupyter codecarbon
```

`codecarbon` is optional; it is used to measure training energy, and the notebook runs without it.

The notebook finds its working folder through the `THESIS_ROOT` environment variable. Point it at this repository, so that `data/` and `outputs/` resolve to the folders above, and place the raw datasets (if you have them) in a `Datasets/` folder inside it:

```bash
export THESIS_ROOT="/path/to/edge-iot-ids-benchmark"
jupyter notebook Models.ipynb
```

## Notebook structure

| Section | What it does |
|---|---|
| Imports, Environment setup, Configuration | Libraries, paths, and all shared settings (15 clients, seed 42, α values, ANN/SNN hyperparameters) |
| Dataset configuration | Mapping of each dataset's native labels to the shared 8-class label set |
| Exploratory data analysis, Preprocessing, Data loading | Cleaning, deduplication, row capping and the 70/15/15 train/validation/test split |
| Federated learning utilities | Loss and Dirichlet client partitioning |
| Models | Gated feature-attention module and the shared ANN/SNN backbone |
| Centralized baselines, Federated learning | Centralized ANN/SNN, FedProx training, Decision Tree and XGBoost (centralized and federated ensembles, tuned and untuned) |
| SNN / ANN tuning | Grid search for the tuned neural models |
| External models | Reference architectures: Transformer, DNN, CNN+BiLSTM and LNet-SKD |
| Summary table, Statistical analysis | Result tables, Friedman/Nemenyi tests and Wilcoxon tests |
| Paper figures | Figures 1–10 of the paper, drawn from the saved outputs |

Every run uses seed 42.

## Reproducing the paper figures

The **Paper figures** section draws Figures 1–10 from the files in `outputs/`; no values are typed in by hand. Run the cells *Imports*, *Environment setup*, *Configuration*, *Seeding & split paths* and *Client partitioning*, then the *Setup* cell of the Paper figures section, followed by any figure cell. Each figure is saved to `outputs/paper_figures/` as a vector PDF and as a PNG of at least 1000 dpi.

## Citation

If you use this code or these data splits, please cite the paper:

```
B M Rauf, Azmari Sultana, Sayeba Nasir, Raiyan Rahman, Jannatun Noor Mukta.
Federated Tree Ensembles vs Neural and Spiking Networks for IoT Intrusion Detection under Label Skew.
Submitted to Internet of Things (Elsevier), 2026.
```

## License

The code is released under the [MIT License](LICENSE). The data splits are derived from Edge-IIoTset, CICIDS2017, CICIoT2023 and ToN-IoT; their use is also subject to the terms of those original datasets, and work that uses them should cite the original dataset papers.
