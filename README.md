
# 📚 NLP Classification Analytics
### From Naive Bayes to Explainable AI: Understanding How Machines Learn Language

<p align="center">
  <img src="images/project_summary_dashboard.png" width="90%">
</p>

---

## 🎯 Project Overview

Text classification is often treated as a simple prediction problem:

> "Which category does this document belong to?"

This project goes further.

Instead of focusing only on prediction accuracy, it investigates:

- How machine learning models interpret language
- Which words influence decisions
- Why certain categories are confused
- How much training data is actually needed
- Which algorithms generalize best
- How explainable AI can reveal model reasoning

Using the **20 Newsgroups dataset**, this project combines Natural Language Processing, Machine Learning, Explainable AI, and Error Analysis into a complete analytical workflow.

---

## 🌟 Key Results

| Metric | Best Result |
|----------|----------|
| Best Model | LinearSVC |
| Test Accuracy | **70.8%** |
| Macro F1 Score | **0.696** |
| Number of Categories | 20 |
| Documents Analysed | 18,846 |
| Baseline Accuracy | 5.2% |
| Improvement Over Baseline | **+64.5 Percentage Points** |

---

# 📂 Dataset

The project uses the famous **20 Newsgroups Dataset**, containing nearly 19,000 documents across twenty discussion groups.

Categories include:

- Technology
- Hardware
- Software
- Politics
- Religion
- Sports
- Science
- Recreation
- Marketplace Discussions

The dataset presents a challenging multi-class classification problem due to overlapping topics and vocabulary.

---

# 🔍 Project Workflow

```text
Raw Documents
      │
      ▼
Text Cleaning
      │
      ▼
Lemmatization
      │
      ▼
TF-IDF Feature Engineering
      │
      ▼
Model Benchmarking
      │
      ▼
Hyperparameter Optimization
      │
      ▼
Explainable AI (LIME)
      │
      ▼
Misclassification Analysis
      │
      ▼
Performance Analytics
      │
      ▼
Insights & Predictions
```

---

# 📊 Exploratory Data Analysis

## Dataset Distribution

<p align="center">
  <img src="images/class_distribution.png" width="90%">
</p>

### Insights

- Dataset is relatively balanced across all 20 categories.
- No resampling techniques were required.
- Sports, technology, and science topics are evenly represented.
- Class imbalance is minimal, allowing fair model comparison.

---

## Document Length Analysis

<p align="center">
  <img src="images/doc_lengths.png" width="90%">
</p>

### Insights

- Median document length is approximately **83 words**.
- Average document length is approximately **186 words**.
- Distribution is heavily right-skewed.
- Certain categories such as religion and politics contain significantly longer discussions.

---

# 🤖 Model Benchmarking

## Multi-Model Comparison

<p align="center">
  <img src="images/model_comparison.png" width="90%">
</p>

### Models Evaluated

| Model | Accuracy | Macro F1 |
|---------|---------|---------|
| Naive Bayes | 0.692 | 0.678 |
| Logistic Regression | 0.696 | 0.684 |
| LinearSVC | **0.708** | **0.696** |
| Baseline | 0.052 | 0.052 |

### Key Finding

LinearSVC consistently outperformed other approaches and became the final production model.

---

# ⚙️ Hyperparameter Optimization

## Naive Bayes Smoothing Search

<p align="center">
  <img src="images/hyperparam_search.png" width="85%">
</p>

### Findings

Grid search revealed:

```python
alpha = 0.01
```

provided the best cross-validated performance.

The experiment demonstrates how Laplace smoothing directly impacts text classification performance.

---

# 📈 Learning Curve Analysis

<p align="center">
  <img src="images/learning_curves.png" width="90%">
</p>

### Insights

- Additional training data continues improving validation performance.
- Both models exhibit moderate overfitting.
- Validation scores stabilize as sample size increases.
- More data would likely improve generalization further.

---

# 🎯 Category-Level Performance

<p align="center">
  <img src="images/per_category_performance.png" width="90%">
</p>

### Strongest Categories

- hockey
- baseball
- mideast
- cryptography
- space

### Most Challenging Categories

- religion vs atheism
- miscellaneous discussions
- hardware-related categories

Performance differences reveal varying levels of topic separability within the corpus.

---

# 🔍 Misclassification Forensics

## Confusion Matrix

<p align="center">
  <img src="images/confusion_matrix.png" width="90%">
</p>

The confusion matrix reveals which categories share similar vocabulary and context.

---

## Top Confusion Pairs

<p align="center">
  <img src="images/confusion_pairs.png" width="85%">
</p>

### Most Common Confusions

- Miscellaneous Religion ↔ Christianity
- Atheism ↔ Christianity
- Hardware Categories ↔ Electronics
- Politics Categories ↔ Miscellaneous Discussions

These errors provide valuable insight into semantic overlap between categories.

---

# 🧠 Explainable AI with LIME

<p align="center">
  <img src="images/lime_explanation.png" width="90%">
</p>

Machine learning predictions should not be black boxes.

LIME explanations reveal:

- Which words support the prediction
- Which words oppose the prediction
- Prediction confidence
- Alternative category probabilities

Example findings show how specific domain vocabulary strongly influences classification outcomes.

---

# ☁️ Linguistic Fingerprints

## TF-IDF Word Clouds

<p align="center">
  <img src="images/wordclouds.png" width="100%">
</p>

Each category develops a unique linguistic signature.

Examples:

- Hockey → game, season, team
- Cryptography → encryption, chip, government
- Autos → engine, car, oil
- Hardware → drive, controller, disk

The visualization highlights how TF-IDF captures category-specific vocabulary.

---

# 📋 Project Dashboard

<p align="center">
  <img src="images/project_summary_dashboard.png" width="90%">
</p>

The dashboard consolidates:

- Model performance
- Category-level metrics
- Confusion analysis
- Final project statistics

into a single analytical overview.

---

# 🛠️ Tech Stack

### Core Libraries

- Python
- Pandas
- NumPy

### NLP

- NLTK
- TF-IDF Vectorization

### Machine Learning

- Scikit-Learn
- LinearSVC
- Logistic Regression
- Multinomial Naive Bayes

### Explainability

- LIME

### Visualization

- Matplotlib
- Seaborn
- WordCloud

---

# 🎓 Key Learning Outcomes

Through this project I explored:

- Natural Language Processing
- Text Preprocessing
- Lemmatization
- TF-IDF Feature Engineering
- Multi-Class Classification
- Hyperparameter Optimization
- Model Benchmarking
- Learning Curves
- Error Analysis
- Explainable AI
- LIME Interpretability
- Data Visualization
- NLP Analytics

---

# 🚀 Future Enhancements

- Transformer-based models (BERT)
- SHAP explanations for NLP
- Streamlit deployment
- Topic modelling with LDA
- Semantic embeddings
- Active learning workflows
- Interactive document classification dashboard

---

# 💡 Why This Project Matters

Most NLP projects stop after reporting an accuracy score.

This project focuses on understanding:

- Why models make decisions
- Where models fail
- Which categories are difficult
- How language influences predictions

The result is a more transparent and explainable machine learning system.

---

## 📚 NLP Classification Analytics

**Understanding not only what machines predict, but why they predict it.**
=======


