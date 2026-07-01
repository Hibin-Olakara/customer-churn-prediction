# Customer Churn Prediction

## Project Overview

**Churn**: The rate at which customers stop using a company's product or service

In this project, I've attempted to develop, optimize and compare 3 distinct machine learning models to predict customer churn using the IBM Telco Customer Churn dataset. I've attempted to inculcate a proper workflow into this project, starting from Exploratory Data Analysis (EDA), data preprocessing work, model development, optimization, evaluation and finally, comparsion.

---

## Dataset description

**Source:** IBM Telco Customer Churn Dataset (Kaggle)

I have downloaded this data set from the Kaggle website. The data set can be found at the following url:-
https://www.kaggle.com/datasets/blastchar/telco-customer-churn

The dataset contains information about telecom customers, including:

* Customer demographics
* Account information
* Services subscribed
* Billing details
* Customer churn status

---

## Project Structure


```text
customer-churn-prediction/
│
├── .venv/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── images/
├── model/
│
├── notebooks/
│   ├── 01_data cleaning and EDA.ipynb
│   ├── 02_data preprocessing.ipynb
│   ├── 03_logistic regression.ipynb
│   ├── 04_logistic regression optimization.ipynb
│   ├── 05_random forest.ipynb
│   ├── 06_XGBoost.ipynb
│   └── 07_model comparison.ipynb
│
├── .gitignore
├── README.md
└── requirements.txt
```



---

## Project Workflow

1. Data Cleaning and Exploratory Data Analysis (EDA)
2. Data Preprocessing
3. Logistic Regression
4. Logistic Regression Optimization
5. Random Forest
6. XGBoost
7. Final Model Comparison

---

## Machine Learning Models

I trained, optimized and evaluated 3 different machine learning models to see which one suits the given situation best:

1. Logistic Regression
2. Random Forest
3. XGBoost

---

## Evaluation Metrics

Each of these models were evaluated using:

* Accuracy
* Precision
* Recall
* F1-Score
* ROC-AUC
* Average Precision
* Confusion Matrix
* ROC Curve
* Precision-Recall Curve
* Overfitting Analysis

---

## Results Summary

The final comparison showed that each model performed well but excelled in different aspects.

| Model                        | Key Strength                          |
| ---------------------------- | ------------------------------------- |
| Balanced Logistic Regression | Highest Recall                        |
| Optimized Random Forest      | Highest Accuracy                      |
| Optimized XGBoost            | Highest ROC-AUC and Average Precision |

The most appropriate model depends on the business objective. If identifying as many potential churners as possible is the priority, the Balanced Logistic Regression model is preferred due to its high recall. If maximizing overall prediction accuracy is more important, the Optimized Random Forest model is an excellent choice. The Optimized XGBoost model provides a strong balance between discrimination performance and generalization.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* XGBoost
* Jupyter Notebook

---

## Installation

Clone the repository:

```bash
git clone https://github.com/hibin-olakara/customer-churn-prediction.git
```

Navigate to the project directory:

```bash
cd customer-churn-prediction
```

Install the required packages:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

---

## Running the Notebooks

Each notebook in this project showcases distinct phases of the data analysis and model training process, and can be run **independently** and executed without relying on variables or outputs from previous notebooks.

To run each notebook:

1. Open the desired notebook.
2. **Restart the Jupyter kernel** before running a different notebook.
3. Run all cells from top to bottom.

Restarting the kernel makes sure that no cached data from the previously executed notebooks interfere with the results, making each notebook fully reproducible.

---

## Future Improvements

Possible extensions of this project include:

* SHAP model explainability
* Deployment using Streamlit or Flask (for which I have saved the optimal model)