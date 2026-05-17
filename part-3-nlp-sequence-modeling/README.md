# Part 3: NLP and Sequence Modeling Mini Project

## Project Objective

This project focuses on customer sentiment classification using both traditional NLP techniques and deep learning sequence models.

The project compares:
- TF-IDF vectorization,
- Logistic Regression baseline modeling,
- and LSTM-based sequence learning.

---

## Dataset Overview

The dataset contains customer support messages labeled with:
- positive sentiment,
- neutral sentiment,
- negative sentiment.

The project demonstrates how raw text data is converted into machine-readable numerical representations.

---

## Text Preprocessing

The preprocessing pipeline included:
- lowercasing,
- special character removal,
- tokenization,
- sequence padding.

These steps improve text consistency and prepare data for NLP modeling.

---

## Traditional NLP Baseline

A TF-IDF + Logistic Regression model was used as a baseline classifier.

This approach converts text into sparse numerical vectors based on word importance.

---

## Sequence Modeling using LSTM

An LSTM sequence model was implemented using:
- embedding layers,
- recurrent sequence processing,
- dense classification layers.

The LSTM preserves word order and captures contextual dependencies within customer messages.

---

## Attention and Transformers

The project also discusses:
- RNN limitations,
- LSTM memory mechanisms,
- attention mechanisms,
- and transformer architectures used in modern Generative AI systems.

---

## Repository Structure

part-3-nlp-sequence-modeling/
│
├── README.md
├── notebook.ipynb
├── requirements.txt
└── results/
    ├── model_evaluation.png
    └── sample_predictions.txt