# 📉 Sampling Approaches for Handling Imbalanced Credit Card Fraud Data

**Course:** UCS654 – Predictive Analytics using Statistics  
**Assignment:** Assignment 2 (Sampling Methods)  
**Author:** Agamdeep Singh  
**Roll Number:** 102303261

---

## 🎯 Study Overview

In real-world machine learning applications—especially in financial fraud detection—datasets are often highly skewed, with very few fraudulent cases compared to legitimate ones. This project explores how different statistical sampling techniques influence the performance of classification models when applied to an imbalanced credit card transaction dataset.

### Key Goals:

* Mitigate severe class imbalance in fraud data
* Apply multiple sampling strategies for dataset preparation
* Compare model performance under different sampling conditions
* Identify the most reliable model–sampling combination

---

## ⚙️ Handling Class Imbalance

Before applying sampling techniques, the dataset was balanced using **Random Over Sampling**.

### Why this approach?

* Fraud cases were drastically fewer than normal transactions
* Removing majority samples (under-sampling) led to loss of valuable information
* Over-sampling preserved all genuine transaction data
* Balanced data improved fairness and stability in model training

After this process, both classes contained an equal number of samples, ensuring a fair evaluation framework.

---

## 🔬 Sampling Techniques Applied

Once the dataset was balanced, five sampling methods were tested:

1. **Simple Random Sampling**
2. **Systematic Sampling**
3. **Stratified Sampling**
4. **Cluster Sampling**
5. **Bootstrap Sampling**

Each method was used to generate training subsets for model evaluation.

---

## 🤖 Machine Learning Classifiers

The following models were trained and tested across all sampling strategies:

| Code | Classifier |
|------|------------|
| M1 | Gaussian Naive Bayes |
| M2 | Decision Tree |
| M3 | Random Forest |
| M4 | K-Nearest Neighbors (KNN) |
| M5 | Support Vector Classifier (SVC) |

---

## 📊 Performance Results

### Model Accuracy Across Sampling Methods (%)

| Sampling Method | Naive Bayes | Decision Tree | Random Forest | KNN | SVC |
|----------------|-------------|---------------|---------------|-----|-----|
| Simple Random | 77.26 | 99.38 | 100.00 | 97.51 | 97.82 |
| Systematic | 80.79 | 98.25 | 100.00 | 96.51 | 96.94 |
| Stratified | 79.75 | 97.82 | 100.00 | 95.64 | 97.51 |
| Cluster | 100.00 | 99.07 | 100.00 | 92.52 | 97.20 |
| Bootstrap | 85.81 | 99.56 | 100.00 | 98.69 | 98.69 |

---

## 🏅 Major Observations

### Best Sampling Method per Model

* **Naive Bayes:** Cluster Sampling
* **Decision Tree:** Simple Random / Bootstrap
* **Random Forest:** Consistently perfect across all methods
* **KNN:** Bootstrap Sampling
* **SVC:** Bootstrap Sampling

### Overall Conclusion

* **Most Effective Sampling Technique:** Cluster Sampling
* **Most Reliable Model:** Random Forest
  * Achieved flawless performance under every sampling condition

---

## 🧠 Insights Gained

* Imbalanced data can severely distort model predictions
* Random Over Sampling is effective for retaining important patterns
* Different classifiers react differently to sampling variations
* Random Forest proves highly robust and dependable

---

## ✅ Final Remarks

This study highlights the importance of data balancing, thoughtful sampling, and strong classification models in fraud detection systems. While the high accuracy scores are encouraging—especially for Cluster and Bootstrap sampling—further validation is necessary to rule out overfitting. Overall, careful data preparation remains the foundation of reliable predictive analytics.

---

## 📁 Project Structure
```
.
├── data/
│   ├── raw/                    # Original dataset
│   └── processed/              # Balanced and sampled data
├── notebooks/
│   └── analysis.ipynb          # Jupyter notebook with full study
├── src/
│   ├── sampling.py             # Sampling implementations
│   ├── models.py               # ML model definitions
│   └── evaluation.py           # Performance metrics
├── results/
│   ├── accuracy_table.csv      # Accuracy records
│   └── visualizations/         # Graphs and charts
├── requirements.txt            # Required Python libraries
└── README.md                   # Project documentation
```

---

## 🚀 Setup & Execution

### Requirements
```
Python 3.8+
```

### Installation
```bash
git clone https://github.com/yourusername/credit-fraud-sampling.git
cd credit-fraud-sampling
pip install -r requirements.txt
```

### Running the Analysis
```bash
python src/main.py
```

Or open the notebook:
```bash
jupyter notebook notebooks/analysis.ipynb
```

---

## 🛠️ Tools & Libraries

* **Python** - Programming language
* **Scikit-learn** - Machine learning framework
* **Pandas** - Data manipulation
* **NumPy** - Numerical computations
* **Matplotlib / Seaborn** - Visualization tools
* **Imbalanced-learn** - Sampling techniques library

---

## 📬 Contact

**Agamdeep Singh**  
Roll No: 102303261  
Course: UCS654 – Predictive Analytics using Statistics

---

## 📜 License

For academic and educational use only.

---

## 🙌 Thanks

* Course Instructor and Teaching Team
* UCS654 – Predictive Analytics using Statistics
* Credit card fraud dataset contributors
