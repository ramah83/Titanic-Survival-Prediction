# 🚢 Titanic Survival Prediction Using Random Forest

A machine learning project to predict Titanic passenger survival using the Titanic dataset.
The pipeline covers data exploration, preprocessing, visualization, model training with Random Forest, and evaluation (accuracy, precision, recall, F1, confusion matrix).

---

## 🚀 Features

📊 **Exploratory Data Analysis (EDA):** Dataset overview, missing values check, categorical distributions (pie charts), scatter plots, pairplots, correlation heatmap

🧮 **Preprocessing:** Handling missing values (Age → median, Embarked → mode, drop Cabin), encoding categorical variables (Sex, Embarked)

🌲 **Model Training:** RandomForestClassifier with reproducible settings

📈 **Evaluation Metrics:** Accuracy, Precision, Recall, F1 Score, Confusion Matrix

🔎 **Visualization:** Pie charts for Sex/Pclass/Embarked, correlation heatmap, scatter plots, pairplot, confusion matrix heatmap

---

## 🧠 Machine Learning Workflow

- Import libraries (Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn)

- Load Titanic dataset (CSV file)

- Explore dataset (shape, info, describe, value counts)

- Handle missing values and encode categorical features

- Visualize categorical and numerical feature distributions

- Split into train & test sets (80% / 20%)

- Train RandomForestClassifier

- Evaluate model (Accuracy, Precision, Recall, F1)

- Visualize confusion matrix

---

## 🛠️ Tech Stack

| Layer       | Technology       |
|-------------|------------------|
| Language    | Python 3.12      |
| Framework   | Scikit-learn     |
| Dataset     | Red Wine Quality (CSV)|
| Tools       | NumPy, Pandas, Matplotlib, Seaborn|

---

## 📁 Project Structure

```text
├── Data/
│   └── titanic.csv                      ← Main dataset
├── Titanic.ipynb                        ← Jupyter Notebook (main workflow)
├── Summary EDA with Pandas in Python.pdf← Extra reference file
├── vedio.txt                            ← Notes / helper text
└── README.md                            ← Project documentation

