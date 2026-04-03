# 🍷 Wine Quality Prediction using Machine Learning

## 📌 Overview

This project predicts the quality of red wine using physicochemical properties such as acidity, alcohol, pH, and sulphates. The model classifies wine as **Good Quality** or **Bad Quality** using a Random Forest classifier.

---

## 🚀 Tech Stack

* Python
* Pandas, NumPy
* Matplotlib, Seaborn
* Scikit-learn

---

## 📊 Dataset

* Dataset: Red Wine Quality Dataset
* Total samples: **1599**
* Features: 11 input features + 1 target (quality)

---

## ⚙️ Workflow

1. Data Collection & Loading
2. Data Analysis (EDA + Visualization)
3. Correlation Analysis
4. Data Preprocessing
5. Train-Test Split
6. Model Training (Random Forest)
7. Feature Importance
8. Model Evaluation
9. Prediction System
10. Model Saving

---

## 📈 Key Insights

* Alcohol has the strongest positive impact on wine quality
* Volatile acidity negatively affects wine quality
* Sulphates improve wine quality and stability
* Most other features have weak influence

---

## 🤖 Model Used

* Random Forest Classifier

---

## 📊 Model Performance

* Accuracy: **~93%**
* High precision for majority class
* Slightly lower recall for good quality wines due to class imbalance

---

## 🔍 Feature Importance

Top features influencing prediction:

* Alcohol
* Volatile Acidity
* Sulphates

---

## 🧪 How to Run

### 1. Clone the repository

```bash
git clone https://github.com/your-username/wine-quality-prediction.git
cd wine-quality-prediction
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the notebook

```bash
jupyter notebook
```

---

## 📁 Project Structure

```
wine-quality-prediction/
│── data/
│   └── winequality-red.csv
│── notebook/
│   └── prediction.ipynb
│── model.pkl
│── README.md
│── requirements.txt
```

---

## 🔮 Future Improvements

* Hyperparameter tuning
* Deployment using Streamlit
* Use advanced models like XGBoost

---

## 🎯 Conclusion

The model effectively predicts wine quality and can assist wine manufacturers in quality assessment and decision-making.

---

## 👤 Author

**Anmol Sharma**
B.Tech AI/ML Student
