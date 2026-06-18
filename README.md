# Distributional Semantics: Character Similarity

This project explores distributional semantics for character identification using dialogue from EastEnders scripts. Each character is represented as a document made from their spoken lines, then transformed into a vector representation for similarity-based matching.

## Project Overview

The aim is to compare character documents across training, validation, and test splits using vector-space similarity. The notebook builds a text-processing pipeline, evaluates different feature configurations, and measures whether each held-out character document is closest to the correct training character vector.

## Techniques Used

- Text preprocessing with NLTK
- Tokenisation, lowercasing, punctuation removal, stop-word removal, and lemmatisation
- Unigram, bigram, trigram, and POS-tag feature extraction
- Sparse feature dictionaries with `DictVectorizer`
- TF-IDF transformation
- Grid search over preprocessing and feature settings
- Cosine similarity for document comparison
- Information retrieval evaluation using mean rank and accuracy
- Similarity heatmap visualisation

## Repository Structure

```text
.
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   └── distributional_semantics_character_similarity.ipynb
├── docs/
│   └── project_report.md
└── data/
    └── README.md
```

## Data Requirements

The notebook expects the following tab-separated files to be available in the project root:

```text
training.csv
val.csv
test.csv
```

These files are not included in the repository. Place them in the root folder before running the notebook.

## How to Run

Create and activate a virtual environment, then install the dependencies:

```bash
pip install -r requirements.txt
```

Open the notebook:

```bash
jupyter notebook notebooks/distributional_semantics_character_similarity.ipynb
```

The notebook downloads the required NLTK resources when it runs.

## Key Results

The final configuration used lowercasing, NLTK tokenisation, punctuation removal, stop-word removal, lemmatisation, unigram and bigram features, and TF-IDF weighting.

The best validation configuration reached a mean rank of approximately **1.375**. On the final test evaluation, the system achieved a mean rank of **2.375**, mean cosine similarity of approximately **0.7644**, and **10 correct matches out of 16**.

## Notes

The project demonstrates how small changes in preprocessing and feature engineering can significantly affect text-similarity performance. It also shows that intuitive features such as scene context and POS tags can introduce noise when they are not sufficiently discriminative between characters.
