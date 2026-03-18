# CSL7110-Assignment-3
#  Recommender Systems Project (Tasks 1–12)

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
![License](https://img.shields.io/badge/License-Academic-lightgrey)

---

##  Overview

This project implements a **complete recommender system pipeline**, progressing from traditional approaches to advanced techniques including **deep learning, reinforcement learning, and explainability**.

It is structured as a sequence of tasks (1–12), each building on the previous.

---

##  Features

*  Collaborative Filtering (User & Item-based)
*  Content-Based Filtering (TF-IDF)
*  Hybrid Recommender System
*  Neural Network Recommender (TensorFlow)
*  Reinforcement Learning (Multi-Armed Bandit + Q-Learning)
*  Explainability:

  * SHAP (feature importance)
  * k-NN explanations (neighborhood-based)
  * LIME (model-agnostic explanations)

---

##  Project Structure

```bash
.
├── Assignment 3 main.ipynb          # Main implementation (Tasks 1–12)
├── README.md               # Project documentation
├── links.csv
├── movies.csv
├── ratings.csv
└── tags.csv
```

---

##  Setup & Installation

###  1. Create Environment (Recommended)

```bash
python -m venv venv
source venv/bin/activate      # Mac/Linux
venv\Scripts\activate         # Windows
```

---

###  2. Install Dependencies

```bash
pip install numpy pandas scikit-learn matplotlib seaborn tensorflow shap lime
```

---

##  Dataset

This project uses the **MovieLens dataset**.

###  Download:

* [https://grouplens.org/datasets/movielens/](https://grouplens.org/datasets/movielens/)

###  Place files in:

```bash
data/
```

Required files:

* `movies.csv`
* `ratings.csv`

---

##  How to Run

### 1. Start Jupyter

```bash
jupyter notebook
```

---

### 2. Open Notebook

```bash
notebook.ipynb
```

---

### 3. Run All Cells (Top → Bottom)

Execution order:

1. Data preprocessing
2. Feature engineering
3. Traditional models
4. Hybrid model
5. Neural model
6. Reinforcement learning
7. Explainability

---

##  Models Implemented

###  Traditional Models

* User-based Collaborative Filtering
* Item-based Collaborative Filtering
* Matrix Factorization (SVD)

---

###  Hybrid Model (Task 7)

Combines:

* Collaborative Filtering
* Content-Based Filtering

**Goal:** Improve accuracy by leveraging both user behavior and item features.

---

###  Neural Recommender (Task 8)

* Built using **TensorFlow**
* Learns:

  * User embeddings
  * Movie feature representations

**Output:** Predicted user ratings

---

###  Reinforcement Learning (Task 9)

#### Multi-Armed Bandit

* ε-Greedy strategy (exploration vs exploitation)

#### Q-Learning

* Learns optimal policy for long-term rewards

---

###  Explainability (Tasks 10–12)

####  SHAP (Task 10)

* Feature contribution analysis
* Identifies key drivers of recommendations

---

####  k-NN Explanations (Task 11)

* “Users similar to you liked this movie”
* Provides intuitive reasoning

---

####  LIME (Task 12)

* Explains individual predictions
* Highlights positive & negative feature impact

---

## Evaluation Metrics

* RMSE (Root Mean Square Error)
* Precision@K
* Recall@K
* RL Average Reward
* Exploration vs Exploitation Ratio

---

##  Notes

*  TensorFlow GPU not supported natively on Windows (CPU execution is expected)
*  SHAP may show warnings for newer TensorFlow versions (safe to ignore)
*  Results may slightly vary due to randomness in:

  * Neural networks
  * Reinforcement learning

---

##  Key Insights

* Hybrid and neural models outperform traditional approaches
* Reinforcement learning optimizes **long-term engagement**
* Explainability improves:

  * Transparency
  * User trust
  * Bias detection

---

##  Outcomes

✔ Built multiple recommender systems
✔ Compared different modeling approaches
✔ Implemented explainability techniques
✔ Identified biases in recommendations

---

##  Acknowledgements

* MovieLens Dataset — GroupLens Research
* Libraries: NumPy, Pandas, Scikit-learn, TensorFlow, SHAP, LIME

---

#  Ready to Run!

If everything is set up correctly:

```bash
jupyter notebook
```

Run all cells and you’re good to go 

---
