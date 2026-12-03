# Hybrid ML/DL Approach for Minority and Overlapping Attack Detection (UNSW-NB15 and BoT-IoT)

Master 2 SDSI (SSI) mini-project, Université Constantine 2 – Abdelhamid Mehri (NTIC, LIRE lab).

Reference paper: Maoudj, S. E., & Belghiat, A. (2025). *A deep learning-based approach with two-step minority classes prediction for intrusion detection in IoT networks.* Knowledge-Based Systems, 312, 113143.

## Project goal

Detect rare attack classes (Analysis, Backdoor, Shellcode, Worms, Theft) in imbalanced network-intrusion data where several classes also overlap in feature space. We compare imbalance-handling techniques (class weights, Class-Balanced Loss, Focal Loss, SMOTE, cGAN), metric learning (NCA, Triplet Loss, Prototypical Network) and a hybrid LightGBM + 1-D CNN model, and compare the results with the reference paper.

## Repository structure

```
├── README.md
├── .gitignore
├── notebooks/
│   ├── 01_Data_Inspection.ipynb              # environment, project folders, file checks
│   ├── 02_Data_Inspection_Columns.ipynb      # columns, dtypes, target columns of both datasets
│   ├── 03_EDA_Class_Distribution.ipynb       # class distributions (UNSW-NB15, BoT-IoT)
│   ├── 04_BoT_IoT_Quality_and_Models.ipynb   # data quality, splits, LightGBM models on BoT-IoT
│   └── 05_UNSW_NB15_Hybrid_Pipeline.ipynb    # full pipeline on UNSW-NB15
└── data/
    └── README.md                              # where to download and place the datasets
```

## Datasets

The datasets are **not** stored in this repository (BoT-IoT files are 180–270 MB each). See `data/README.md` for download links and the expected folder layout.

| Dataset | Files used | Target |
|---|---|---|
| UNSW-NB15 | `UNSW_NB15_training-set.csv`, `UNSW_NB15_testing-set.csv` | `attack_cat` (10 classes) |
| BoT-IoT (5% subset) | `UNSW_2018_IoT_Botnet_Full5pc_1..4.csv` | `category` (5 classes) |

## How to run

1. Clone the repository and place the datasets as described in `data/README.md`.
2. Install the libraries:
   ```
   pip install pandas numpy scikit-learn lightgbm imbalanced-learn torch matplotlib seaborn shap pyarrow joblib
   ```
3. Run the notebooks in order, 01 to 05. Notebooks 01–04 cover data inspection and BoT-IoT. Notebook 05 covers UNSW-NB15.

## Methods

**UNSW-NB15 (notebook 05)**
- Train and test files merged, duplicates removed (253,617 → 159,288 rows), then re-split 60/20/20 with stratification.
- Preprocessing: ordinal encoding, mean imputation, min-max scaling (all fitted on the training set).
- Models: LightGBM (balanced weights), MLP with Focal Loss, MLP with Class-Balanced CE and Focal loss, cGAN + LightGBM, Prototypical Network, and a hybrid (LightGBM + 1-D CNN + logistic-regression meta-learner).
- Metric learning (NCA, Triplet) was also tested for overlap reduction.
- Interpretation: confusion matrix, SHAP, t-SNE.

**BoT-IoT (notebook 04)**
- Hex-encoded ports converted to decimal, identifiers, timestamps and IP addresses dropped from the features.
- Three splits compared: random stratified, temporal, and source-IP grouped (final).
- Models: LightGBM baseline, `class_weight="balanced"`, custom sample weights.

## Results

### UNSW-NB15 (test set, 31,858 samples)

| Model | Macro F1 | Weighted F1 |
|---|---|---|
| LightGBM balanced | 0.609 | 0.814 |
| Hybrid LGB + CNN | 0.584 | 0.804 |
| LightGBM + cGAN | 0.582 | 0.821 |
| MLP + CB-CE | 0.480 | 0.759 |
| MLP + CB-Focal | 0.478 | 0.753 |
| MLP + Focal | 0.459 | 0.726 |
| ProtoNet | 0.436 | 0.725 |

Recall on minority classes (test):

| Model | Analysis | Backdoor | Shellcode | Worms |
|---|---|---|---|---|
| LightGBM balanced | 0.34 | 0.27 | 0.85 | 0.68 |
| Hybrid LGB + CNN | 0.75 | 0.67 | 0.93 | 0.94 |

The hybrid raises recall strongly but with low precision (Analysis 0.21, Backdoor 0.22, Worms 0.10).

### Comparison with the reference paper (UNSW-NB15)

| Metric | Article | Ours (LightGBM balanced) |
|---|---|---|
| Accuracy | 80.65 | 79.26 |
| Weighted F1 | 81.15 | 81.38 |
| Analysis DR | 8.8 | 34.2 |
| Backdoor DR | 9.0 | 26.6 |
| Shellcode DR | 24.3 | 84.9 |
| Worms DR | 15.9 | 67.7 |
| DoS DR | 59.9 | 38.8 |

### BoT-IoT (source-IP grouped split, LightGBM)

| Experiment | Accuracy | Macro F1 |
|---|---|---|
| Random stratified split (test) | 0.99999 | 0.9986 |
| IP-grouped split, baseline (test) | 0.943 | 0.686 |

The near-perfect random-split score is overly optimistic. Grouping by source IP gives a more realistic estimate. The Theft class is never detected on the grouped split.

## Limitations

- The UNSW-NB15 results use our own re-split after merging and de-duplicating, so the comparison with the article is indicative, not strictly like-for-like.
- About 2,100 validation and test rows match a training row exactly but carry a different label. This structural overlap limits achievable recall for Analysis and Backdoor.
- Worms has only 34 test samples, so its recall has high variance.
- The UNSW test file used here has 78,277 rows (the standard file has 82,332) and appears truncated.
- The advanced techniques (SMOTE, Focal Loss, GAN, metric learning, hybrid model, SHAP, t-SNE) were applied to UNSW-NB15 only. BoT-IoT uses LightGBM with class weights.

## Team

| Name | Role |
|---|---|
| (add member 1) | |
| (add member 2) | |
| (add member 3) | |
| (add member 4) | |
| (add member 5) | |
| (add member 6) | |

## AI usage disclosure

Code was written with the assistance of AI tools (Z.ai and Claude by Anthropic). All model results were computed on the actual datasets. Article figures come from Maoudj & Belghiat (2025).
