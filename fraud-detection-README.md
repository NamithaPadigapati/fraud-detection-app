🛡️ Credit Card Fraud Detection Web App
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
📌 Project Overview
An end-to-end fraud detection system using unsupervised anomaly detection models, deployed as an interactive analyst-facing web application for real-time transaction investigation and scoring.
---
🎯 Problem Statement
Credit card fraud causes billions in losses annually. Traditional rule-based systems generate excessive false positives. This project aimed to:
Detect fraudulent transactions using behavioral anomaly detection
Reduce false positives compared to threshold-based approaches
Give analysts an interactive tool for real-time fraud investigation
---
🛠️ Tech Stack
Layer	Tools
Data Processing	Python, pandas, NumPy
ML Models	Isolation Forest, LOF (Local Outlier Factor)
Backend API	FastAPI
Frontend Dashboard	Streamlit
Database	PostgreSQL
---
📊 Approach
1. Anomaly Detection Models
Trained two unsupervised models on transaction behavior metrics:
Isolation Forest — isolates anomalies by randomly partitioning data
LOF (Local Outlier Factor) — detects outliers based on local density
Features used:
Transaction amount
Frequency of transactions
Time between transactions
Merchant category patterns
2. Model Evaluation
Compared precision and recall across both models
Selected best-performing model based on fraud alert precision
Reduced false positives significantly vs. rule-based baseline
3. Web App Deployment
Built a FastAPI backend to serve real-time transaction scoring
Created a Streamlit dashboard for analyst interaction
Connected to PostgreSQL for transaction data queries
Enabled interactive fraud investigation with drill-down filters
---
📈 Results
Metric	Outcome
Models Trained	Isolation Forest + LOF
Key Improvement	Improved fraud alert precision
False Positives	Significantly reduced
Deployment	Live Streamlit + FastAPI app
---
📁 Project Structure
```
fraud-detection-app/
│
├── data/
│   └── sample_transactions.csv   # Sample dataset (anonymized)
│
├── notebooks/
│   └── fraud_detection.ipynb     # Model training notebook
│
├── app/
│   ├── main.py                   # FastAPI backend
│   └── dashboard.py              # Streamlit frontend
│
├── sql/
│   └── transaction_queries.sql   # PostgreSQL queries
│
└── README.md
```
---
🚀 How to Run
```bash
# 1. Clone the repo
git clone https://github.com/NamithaPadigapati/fraud-detection-app.git

# 2. Install dependencies
pip install -r requirements.txt

# 3. Start FastAPI backend
uvicorn app.main:app --reload

# 4. Launch Streamlit dashboard
streamlit run app/dashboard.py
```
---
💡 Key Takeaways
Unsupervised models are well-suited for fraud detection where labeled data is scarce
Combining Isolation Forest + LOF improves detection robustness
Interactive dashboards reduce analyst investigation time significantly
