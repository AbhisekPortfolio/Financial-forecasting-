# Financial Forecasting Frontier: Distributed Machine Learning Pipeline

An end-to-end big data processing and distributed machine learning pipeline built using **Apache Spark (PySpark)**, **Spark MLlib**, **Apache Hive**, and **HDFS** to analyze large-scale banking customer and transaction records for term-deposit subscription and churn prediction.

---

## 📌 Problem Statement & Business Objective
Modern financial institutions generate massive volumes of customer demographic, balance, and campaign interaction data that exceed the processing limits of traditional single-node analytics tools. 

This project demonstrates how distributed computing and scalable machine learning can:
- Ingest, clean, and query large-scale banking datasets (`bank.csv`) efficiently using **HDFS**, **Apache Hive**, and **Spark SQL**.
- Identify key behavioral and demographic drivers influencing customer term-deposit subscriptions.
- Predict high-propensity banking customers using **Spark MLlib** classification models to improve marketing campaign ROI and customer retention.

---

## 🏗️ System Architecture & Workflow

1. **Data Ingestion & Storage:** Raw banking datasets loaded into **HDFS** and structured into external/managed **Apache Hive** tables for scalable warehousing.
2. **Distributed ETL & Exploratory Analysis:** Performed distributed data cleaning, missing-value imputation, outlier handling, and analytical aggregations via **PySpark** and **Spark SQL**.
3. **Feature Engineering Pipeline:** Built reproducible Spark ML `Pipeline` stages (`StringIndexer`, `OneHotEncoder`, `VectorAssembler`, and `StandardScaler`) to transform categorical and numerical banking features.
4. **Distributed Model Training & Tuning:** Trained and benchmarked multiple distributed classifiers using **Spark MLlib** with cross-validation (`CrossValidator`) and hyperparameter grid search (`ParamGridBuilder`).
5. **Evaluation & Business Insights:** Evaluated models using **ROC-AUC**, **PR-AUC**, **F1-Score**, and **Confusion Matrices** to extract actionable targeting recommendations.

---

## 🛠️ Tech Stack
- **Big Data & Distributed Processing:** Apache Spark (PySpark), Spark SQL, Apache Hive, HDFS
- **Distributed Machine Learning:** Spark MLlib (Logistic Regression, Random Forest, Gradient-Boosted Trees)
- **Languages & Libraries:** Python, SQL, Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn

---

## 📊 Key Results & Insights
- **Scalable Feature Pipeline:** Automated categorical encoding and feature vector assembly across multi-dimensional customer demographics, account balances, loan statuses, and prior campaign contacts.
- **Model Performance:** Tree-based ensemble classifiers (**Random Forest** and **Gradient-Boosted Trees** in Spark MLlib) outperformed baseline linear models on **ROC-AUC** and **Recall** for minority positive responders.
- **Business Impact:** Identified call duration, previous campaign outcome, account balance tiers, and contact month as top predictors—enabling targeted outreach that reduces telemarketing costs while boosting conversion rates.

---

## 🚀 How to Run Locally / on Spark Cluster

```bash
# 1. Clone the repository
git clone https://github.com
cd Financial-Forecasting-Spark-ML

# 2. Install required dependencies
pip install pyspark pandas numpy matplotlib seaborn jupyter

# 3. Launch Jupyter Notebook or submit via spark-submit
jupyter notebook
```

---

## 📁 Repository Structure
```text
├── data/                   # Sample or schema reference for bank.csv
├── notebooks/              # PySpark ETL, Hive SQL queries & MLlib modeling notebooks
├── README.md               # Project documentation
└── requirements.txt        # Python & PySpark dependencies
```

---

## 👤 Author
**Abhisek Das**  
- **GitHub:** [@AbhisekPortfolio](https://github.com)  
- **LinkedIn:** [Abhisek Das](https://linkedin.com)  
- 
