# Customer Satisfaction Prediction

This project investigates how accurately customer satisfaction can be predicted from written online reviews, with a focus on identifying dissatisfied customers.

The research uses Fashion Nova customer reviews and compares different text representations (Bag of Words, TF-IDF and Sentence Transformer embeddings) and machine learning models. VADER is used as a baseline for comparison.

## Repository structure

The repository contains datasets used for this research and Jupyter notebooks with the experiments.

- `data/` – Original and preprocessed datasets and data split indices.
- `EDA.ipynb` – Data preparation and exploratory data analysis.
- `Classifications.ipynb` – Preliminary five-class classification experiments.
- `Dissatisfied customers analysis.ipynb` – Binary classification, model evaluation and threshold optimization.
- `Vader.ipynb` – VADER baseline evaluation.
- `requirements.txt` – Required Python packages.

## Installation

Install the required Python packages:

```bash
pip install -r requirements.txt
```
