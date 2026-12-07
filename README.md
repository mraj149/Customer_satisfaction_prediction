# Customer Satisfaction Prediction

This project investigates how accurately customer satisfaction can be predicted from written online reviews, with a focus on identifying dissatisfied customers.

The research uses Fashion Nova customer reviews and compares text representations Bag of Words, TF-IDF and Sentence Transformer embeddings combined with machine learning models. VADER is used as a baseline for comparison.

## Repository structure

The repository contains datasets used for this research and Jupyter notebooks with the experiments.

- `data/` – All datasets used.
  - `fashionnova_reviews.csv` – Original Fashion Nova customer reviews.
  - `reviews_clean.csv` – Cleaned dataset without lemmatization.
  - `reviews_lemmatized.csv` – Cleaned and lemmatized dataset.
  - `reviews_lightly_cleaned.csv` – Dataset without stopword removal and lemmatization.
  - `data_split_indices.csv` – Indices used to ensure consistent training, validation and test splits across experiments.
- `EDA.ipynb` – Data preparation and exploratory data analysis.
- `Classifications.ipynb` – Preliminary five-class classification experiments.
- `Dissatisfied customers analysis.ipynb` – Dimensionality reduction experiments, binary classification, model evaluation and threshold optimization.
- `Vader.ipynb` – VADER baseline evaluation.
- `requirements.txt` – Required Python packages.

## Installation

Install the required Python packages:

```bash
pip install -r requirements.txt
```
