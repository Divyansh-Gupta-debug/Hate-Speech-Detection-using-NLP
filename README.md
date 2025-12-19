## Overview
This project implements a hate speech detection system using Natural Language Processing
(NLP) and classical machine learning techniques. The task is to classify text as hate
speech or non-hate speech based on linguistic patterns.

This project was developed as part of the *Introduction to Intelligent Systems* course.

---

## Files
├── Hate Speech Detection.ipynb
├── data/
│ ├── train_data.csv
│ └── test.csv
├── solution.csv
└── README.md


## Workflow
- Loaded and explored the dataset using Pandas
- Preprocessed text using:
  - Tokenization
  - Stopword removal
  - Stemming / Lemmatization
- Extracted features using:
  - Bag-of-Words (CountVectorizer)
  - TF-IDF (TfidfVectorizer)
- Trained machine learning classifiers
- Evaluated models using accuracy, precision, recall, and F1-score


## Output
- `solution.csv` containing predicted labels for the test dataset


## Tech Stack
- Python
- Pandas
- NLTK
- Scikit-learn
- Matplotlib

## How to Run
```bash
jupyter notebook "Hate Speech Detection.ipynb"
Notes
The dataset included in the data/ directory was provided as part of the course assignment
and is included for reproducibility.
