# Token-Efficient Data Science Agent

## Overview
This project implements a token-efficient data science agent that automates exploratory data analysis (EDA), compresses analytical prompts using the ScaleDown `/compress/raw` API, and enables interactive dataset exploration through a dataset-aware chatbot.

The goal is to reduce token usage while preserving analytical intent, making AI-assisted data analysis scalable and cost-effective.

---

## Features
- Automated exploratory data analysis (EDA)
- Dataset schema and insight compression
- Prompt compression using ScaleDown API
- Token reduction metrics (before vs after)
- Dataset-aware chatbot for interactive Q&A
- Works on large real-world datasets

---

## Architecture
Dataset
↓
Automated EDA
↓
Schema & Insight Compression
↓
Prompt Builder
↓
ScaleDown Prompt Compression
↓
Compressed Prompt + Metrics
↓
Dataset-Aware Chatbot

---

## Dataset
- Credit Card Fraud Detection Dataset (Kaggle)
- 280k+ rows, 31 features
- Highly imbalanced real-world dataset

---

## Tech Stack
- Python
- Pandas, NumPy
- Scikit-learn
- Requests
- tiktoken
- ScaleDown API
- Google Colab / Jupyter Notebook

---

## Results
- Original prompt tokens: ~371  
- Compressed prompt tokens: ~5  
- Token reduction: ~98%

---

## Usage
1. Load the dataset
2. Run automated EDA
3. Build analytical prompt
4. Compress prompt using ScaleDown
5. Chat with the dataset using the chatbot

---

## Conclusion
This project demonstrates how prompt compression combined with automated EDA can significantly reduce token usage while maintaining analytical clarity and usability.

---

## Author
Miriyam Revathi 

