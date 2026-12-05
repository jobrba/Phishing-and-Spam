# Phishing vs. Legitimate Email Detection Model

This project develops a machine-learning prototype that classifies email body text as phishing or legitimate. It is intended to help analysts prioritize messages for review. The prototype does not block or respond to emails.

## Repository Contents

- `IS665_Project_Code.ipynb` — data preparation, exploratory analysis, model training, internal testing, external evaluation, and the interactive demo.
- `requirements.txt` — Python dependencies for the project environment.
- `README.md` — setup, data-access, and execution instructions.

## Setup

Use the Python version associated with the project's `requirements.txt` environment.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter notebook
```

## Data Access

Download each dataset from its original source and follow its license and access terms.

| Dataset | Role | Required filename |
|---|---|---|
| [Phishing Email Detection Dataset (50k Emails)](https://www.kaggle.com/datasets/mobeenfatimah/phishing-email-detection-dataset-50k-emails)| Primary Dataset | `phishing_email_detection_dataset_v2.csv` |
| [MeAJOR dataset](https://doi.org/10.5281/zenodo.18471483) | Secondary model-development data | `meajor_cleaned_preprocessed.csv` |
| [Phishing Email Detection dataset on Kaggle](https://www.kaggle.com/datasets/subhajournal/phishingemails) | Separate external evaluation | `Phishing_Email.csv` |

The notebook currently expects the files in your `Downloads` folder. It does not download them automatically.

## Training and Analysis

Open `IS665_Project_Code.ipynb` and run the cells in order. The notebook loads and cleans the primary and secondary datasets, combines the retained records, creates template-disjoint training, validation, and test partitions, and trains the candidate models.

## Evaluation

The same notebook contains the final template-disjoint test evaluation and the separate external-dataset evaluation. The external dataset is kept out of training and threshold selection. Run the external evaluation after the training and validation sections.

## Configuration and Random Seeds

- Random seed: `42`
- Grouped cross-validation: three-fold `GroupKFold`
- Near-duplicate similarity threshold: `0.70`
- Candidate neighbors for template grouping: `30`
- Logistic Regression: word and character TF-IDF; selected `C = 1.0`
- Complement Naive Bayes: word TF-IDF; selected `alpha = 0.5`
- Validation-selected thresholds: Logistic Regression `0.0895`; Complement Naive Bayes `0.0631`
- Split proportions: approximately 70/15/15; actual row proportions were 69.76% training, 16.11% validation, and 14.13% test.

Thresholds were selected using validation data under the project's 10% false-positive-rate cap. Do not use the external evaluation set to tune thresholds.
