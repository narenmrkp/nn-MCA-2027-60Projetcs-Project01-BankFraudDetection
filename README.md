# 🛡️ FraudGuard AI — Intelligent Banking Fraud Detection System

### Corporate MNC IT Projects | Project 01/60 | Data Science & Machine Learning

![Python](https://img.shields.io/badge/Python-ML-blue)
![XGBoost](https://img.shields.io/badge/XGBoost-ML-orange)
![FastAPI](https://img.shields.io/badge/FastAPI-REST_API-green)
![Gradio](https://img.shields.io/badge/Gradio-Interactive_UI-orange)
![SHAP](https://img.shields.io/badge/SHAP-Explainable_AI-purple)
![Tests](https://img.shields.io/badge/API_Tests-10%2F10_Passed-brightgreen)
![Status](https://img.shields.io/badge/Prototype-Completed-brightgreen)

## 🎯 Project Overview

FraudGuard AI is an enterprise-oriented, explainable machine learning prototype designed to identify suspicious banking transactions, assess transaction risk, simulate transaction streams, and support fraud investigation through intelligent analytics.

The project integrates machine learning, Explainable AI, interactive dashboards, REST APIs, authentication, automated testing, and database audit logging into a unified application.

## 🏦 Business Objectives

- Identify potentially fraudulent banking transactions.
- Improve fraud detection recall through threshold optimization.
- Minimize business losses using cost-sensitive decisions.
- Explain individual transaction risk using SHAP.
- Support transaction monitoring and analyst investigation.
- Enable integration with external applications through REST APIs.
- Maintain transaction audit records.

## 🚀 Key Features

- 50,000 synthetic banking transactions.
- Three machine learning classification models.
- Validation-based model selection using PR-AUC.
- Cost-sensitive threshold optimization.
- SHAP-based transaction explainability.
- Interactive fraud risk gauge.
- LOW, MEDIUM and HIGH risk classification.
- Gradio interactive application.
- Simulated transaction batch processing.
- SQLite transaction audit database.
- CSV reports and model serialization.
- FastAPI REST API backend.
- Single and batch prediction endpoints.
- API key authentication.
- Pydantic input validation.
- Swagger UI interactive API documentation.
- Automated API testing.
- Downloadable project artifacts.

## 🛠️ Technology Stack

| Layer | Technologies |
|---|---|
| Programming | Python |
| Data Processing | Pandas, NumPy |
| Machine Learning | Scikit-learn, XGBoost |
| Classification | Logistic Regression, Random Forest, XGBoost |
| Explainable AI | SHAP |
| Visualization | Plotly |
| Frontend | Gradio |
| Backend | FastAPI, Uvicorn |
| API Documentation | Swagger UI, OpenAPI |
| API Security | API Key Authentication |
| Input Validation | Pydantic |
| Database | SQLite |
| Model Serialization | Joblib |
| API Testing | Requests, Swagger UI |
| Development Environment | Google Colab |

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[Banking Transaction Data] --> B[Data Preprocessing]
    B --> C[Feature Engineering]
    C --> D[ML Model Training]
    D --> E[Model Evaluation]
    E --> F[XGBoost Model Selection]
    F --> G[Threshold Optimization]
    H[Gradio Application] --> I[Inference Engine]
    J[FastAPI REST API] --> I
    G --> I
    I --> K[Risk Classification]
    I --> L[SHAP Explainability]
    K --> M[LOW Risk]
    K --> N[MEDIUM Risk]
    K --> O[HIGH Risk]
    M --> P[SQLite Audit Database]
    N --> P
    O --> P
    P --> Q[Analytics Dashboard]
    P --> R[CSV Reports]
    J --> S[Swagger UI]
```

## 📊 Dataset Overview

| Parameter | Details |
|---|---|
| Total Transactions | 50,000 |
| Dataset Type | Synthetic Banking Data |
| Input Features | 11 |
| Target Variable | is_fraud |
| Legitimate Transactions | 90.87% |
| Fraudulent Transactions | 9.13% |
| Training Dataset | 70% |
| Validation Dataset | 15% |
| Testing Dataset | 15% |

### Input Features

| Feature | Description |
|---|---|
| amount | Current transaction amount |
| avg_amount | Historical average transaction amount |
| amount_ratio | Current amount relative to average |
| hour | Transaction hour |
| distance_km | Transaction distance |
| failed_attempts | Previous failed attempts |
| transactions_1h | Transactions within one hour |
| account_age_days | Customer account age |
| new_device | New device indicator |
| international | International transaction indicator |
| card_present | Physical card presence indicator |

## 🧠 Machine Learning Model Performance

Actual test results at a common classification threshold of 0.50:

| Model | Accuracy | Precision | Recall | F1 Score | ROC-AUC | PR-AUC |
|---|---:|---:|---:|---:|---:|---:|
| Logistic Regression | 83.24% | 32.15% | 75.18% | 45.04% | 88.32% | 54.63% |
| Random Forest | 91.49% | 53.63% | 50.66% | 52.10% | 86.74% | 50.70% |
| XGBoost | 83.84% | 32.99% | 74.60% | 45.75% | 88.19% | 56.09% |

### Selected Model: XGBoost

XGBoost was selected based on validation PR-AUC rather than accuracy alone, reflecting the importance of minority-class detection in imbalanced fraud datasets.

## 🎯 Threshold Optimization

| Metric | Result |
|---|---:|
| Default Threshold | 0.50 |
| Optimized Review Threshold | 0.43 |
| High Risk Threshold | 0.80 |
| Default Recall | 74.60% |
| Optimized Recall | 80.58% |
| Recall Improvement | +5.98 percentage points |
| Optimized Precision | 28.62% |
| Optimized F1 Score | 42.23% |
| False Positives | 1,377 |
| False Negatives | 133 |

The optimized threshold improves fraud recall at the expense of additional false alerts, demonstrating a practical business trade-off between fraud losses and investigation costs.

## 🚦 Intelligent Risk Classification

| Model Risk Score | Risk Level | Business Decision |
|---|---|---|
| Below 43% | 🟢 LOW | Allow in simulation |
| 43% to below 80% | 🟠 MEDIUM | Additional verification |
| 80% and above | 🔴 HIGH | Hold for analyst review |

Risk scores are model outputs and are not calibrated fraud probabilities.

## 🔍 Explainable AI — SHAP

SHAP explainability helps identify the contribution of individual transaction features to the model prediction.

Key explainability capabilities include:

- Transaction-level feature contributions.
- Identification of major risk drivers.
- Transparent model decisions.
- Support for fraud analyst investigation.
- Improved model interpretability.

## 🖥️ Interactive Gradio Application

The application contains five major modules:

1. Fraud Detection
2. Live Transaction Simulation
3. Model Performance
4. Dataset Analytics
5. Reports & Downloads

The dashboard supports transaction inputs, dynamic risk assessment, model comparison, explainability, simulated transaction processing and audit history.

## ⚡ FastAPI REST API

| Method | Endpoint | Functionality |
|---|---|---|
| GET | / | Application information |
| GET | /health | API health check |
| GET | /model/info | Model metadata and thresholds |
| POST | /predict | Single transaction prediction |
| POST | /predict/batch | Batch transaction prediction |
| GET | /transactions | Transaction audit history |
| GET | /metrics | Model evaluation metrics |
| GET | /docs | Swagger UI |
| GET | /openapi.json | OpenAPI specification |

Protected endpoints require an X-API-Key authentication header.

## 🧪 Automated API Test Results

| Test Case | Expected HTTP | Actual HTTP | Result |
|---|---:|---:|---|
| Health Check | 200 | 200 | PASS |
| Model Information | 200 | 200 | PASS |
| Normal Transaction | 200 | 200 | PASS |
| Suspicious Transaction | 200 | 200 | PASS |
| Batch Prediction | 200 | 200 | PASS |
| Missing API Key | 401 | 401 | PASS |
| Invalid API Key | 401 | 401 | PASS |
| Input Validation | 422 | 422 | PASS |
| Audit History | 200 | 200 | PASS |
| Model Metrics | 200 | 200 | PASS |

**Automated HTTP Tests: 10/10 Passed**

**Prediction Scenario Tests: 2/2 Passed**

**Observed Test Pass Rate: 100%**

## 📈 Actual Swagger Prediction Results

| Scenario | Transaction Amount | Risk Score | Risk Level | Inference Time |
|---|---:|---:|---|---:|
| Suspicious Transaction | ₹25,000 | 97.62% | HIGH | 3.442 ms |
| Normal Transaction | ₹1,500 | 5.73% | LOW | 3.222 ms |

### Batch Prediction Results

| Metric | Result |
|---|---:|
| HTTP Response | 200 OK |
| Total Transactions | 2 |
| High Risk | 1 |
| Medium Risk | 0 |
| Low Risk | 1 |
| High Risk Inference | 5.290 ms |
| Low Risk Inference | 4.874 ms |

These are observed model inference times from individual requests, not production latency benchmarks.

## 📥 Sample API Request

POST /predict

```json
{
  "amount": 25000,
  "avg_amount": 3500,
  "hour": 2,
  "distance_km": 120,
  "failed_attempts": 3,
  "transactions_1h": 8,
  "account_age_days": 180,
  "new_device": 1,
  "international": 1,
  "card_present": 0
}
```

## 📤 Actual API Response

```json
{
  "transaction_id": "95fb141c-2d3",
  "model": "XGBoost",
  "amount": 25000,
  "risk_score": 0.976197,
  "risk_percentage": 97.62,
  "risk_level": "HIGH",
  "decision": "Hold for analyst review",
  "inference_ms": 3.442,
  "calibrated_probability": false
}
```

## 🔐 Security & Validation

- API key authentication.
- Unauthorized request rejection.
- Pydantic request schema validation.
- Numerical range validation.
- Batch request size limits.
- Transaction audit logging.
- Unique transaction identifiers.
- HTTP error handling.

These controls demonstrate basic API security and are not a substitute for production banking security.

## 📂 Recommended Repository Structure

```text
FraudGuard-AI-Banking-Fraud-Detection/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── notebooks/
│   └── FraudGuard_Main.ipynb
│
├── models/
│   └── FraudGuard_Model.joblib
│
├── data/
│   └── Banking_Dataset_50000.csv
│
├── reports/
│   ├── FraudGuard_Transaction_Report.csv
│   ├── Model_Performance.csv
│   ├── Validation_Metrics.csv
│   ├── Optimized_Threshold_Metrics.csv
│   ├── Threshold_Optimization.csv
│   └── FraudGuard_API_Test_Report.csv
│
└── screenshots/
    ├── Project-1.1.png
    ├── Project-1.2.png
    ├── Project-1.3.png
    ├── Project-1.4.png
    ├── Project-1.5.png
    ├── Project-1.6.png
    ├── Project-1.7.png
    └── Swagger_API_Testing.png
```

## ⚙️ Installation & Execution

### Google Colab

1. Open the project notebook in Google Colab.
2. Execute the main ML and Gradio application cell.
3. Access the generated Gradio application.
4. Test normal and suspicious transactions.
5. Execute the FastAPI integration cell in the same runtime.
6. Review the automated API test report.
7. Open Swagger UI using the generated Colab proxy link.
8. Authorize using the temporary API key.
9. Test single and batch prediction endpoints.
10. Export project artifacts.

### Required Python Libraries

```bash
pip install numpy pandas scikit-learn xgboost shap plotly gradio joblib fastapi uvicorn pydantic requests
```

## 📸 Application Screenshots

Add project screenshots to the screenshots directory and display them here.

Suggested screenshots:

- High-risk transaction detection.
- Low-risk transaction detection.
- SHAP feature explainability.
- Transaction simulation dashboard.
- Model performance comparison.
- Dataset analytics.
- Reports and downloads.
- Automated API test results.
- Swagger single and batch predictions.

## 💼 Corporate Business Applications

- Banking transaction monitoring.
- Credit card fraud risk assessment.
- Digital payment risk analysis.
- FinTech fraud detection prototypes.
- Fraud investigation support.
- Financial transaction analytics.
- Risk management dashboards.

## 🎓 Engineering Skills Demonstrated

- Exploratory Data Analysis
- Imbalanced Classification
- Feature Engineering
- Ensemble Machine Learning
- Model Selection and Evaluation
- Cost-sensitive Threshold Optimization
- Explainable Artificial Intelligence
- Interactive Dashboard Development
- Model Serialization
- REST API Development
- API Authentication
- Database Integration
- Schema Validation
- Automated API Testing
- Swagger API Testing
- API Error Troubleshooting

## 🔮 Future Enhancements

- Real-world banking dataset validation.
- Probability calibration.
- Temporal model evaluation.
- Apache Kafka event streaming.
- PostgreSQL database integration.
- MLflow experiment tracking.
- Model drift monitoring.
- Docker containerization.
- Kubernetes orchestration.
- CI/CD automation.
- Cloud deployment.
- Production-grade authentication and authorization.

## ⚠️ Project Disclaimer

FraudGuard AI is an educational, enterprise-oriented portfolio prototype developed using synthetic transaction data.

The reported performance does not establish real-world banking fraud detection effectiveness. Production deployment requires additional security, compliance, scalability, monitoring and independent model validation.

## 👨‍💻 Author

**Narendra Nandyala**, 
Former Jr Works Manager (Group-B Gazetted, Ministry of Defence, Govt of India)

AI/ML | Generative AI | Agentic AI | Cloud | DevSecOps

- GitHub: [Narenmrkp](https://github.com/Narenmrkp)
- Portfolio: [Professional Portfolio](https://nn-profile2026.netlify.app/)

## 🏆 Corporate MNC IT Projects — Portfolio Series

| Domain | Planned Projects |
|---|---:|
| Data Science & Machine Learning | 15 |
| Generative AI & Agentic AI | 15 |
| DevSecOps | 10 |
| Cloud Engineering | 5 |
| Cybersecurity | 15 |
| Total | 60 |

**Project 01/60 — Core Technical Implementation Completed**

**Next Project:** Customer Churn Prediction & Retention System

---

⭐ If you find this project useful, consider starring the repository.
