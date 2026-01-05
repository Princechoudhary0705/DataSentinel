# 🛡️ DataSentinel  
### Intelligent Dataset Quality Validation & Preprocessing System for Machine Learning

---

## 📖 Introduction

**DataSentinel** is a production-focused dataset inspection and preprocessing platform designed to operate **before any machine learning model training begins**.

Instead of blindly cleaning data, DataSentinel evaluates dataset quality, exposes hidden risks, and applies preprocessing steps only with **explicit user approval**.  
The system emphasizes **transparency, reversibility, and auditability**, similar to enterprise-grade ML pipelines.

> In short: *No model should be trained on untrusted data.*

---

## 🎯 Problem Statement

Many ML models fail in real-world deployment due to:
- Hidden target leakage
- Poor feature quality
- Silent data loss during preprocessing
- Lack of traceability in data transformations

**DataSentinel** addresses these issues by acting as a **quality gate** that ensures datasets are safe, explainable, and ML-ready.

---

## ✨ Key Features

- 📊 **Automated Dataset Quality Score (0–100)**
- 🔍 **Column-level diagnostics and risk tagging**
- 🚨 **Target leakage detection**
- 🔗 **Multicollinearity analysis using VIF**
- 🧠 **Explainable preprocessing recommendations**
- ▶️ **User-controlled execution engine**
- 🔄 **Undo & rollback with dataset versioning**
- 📈 **Before vs After quality comparison**
- 📥 **Downloadable cleaned datasets**
- 📄 **Auto-generated PDF & JSON reports**
- 🎨 **Minimal, professional UI**

---

## 🧪 Dataset Quality Evaluation

The quality score is computed using weighted statistical and structural checks:

- Missing value ratio
- Duplicate records
- Low variance features
- Skewness
- Class imbalance
- Multicollinearity (VIF)
- Target leakage probability

### Feature Risk Labels
- ✅ Safe  
- ⚠️ Needs Attention  
- 🔴 High Risk  
- 🚨 Leakage-Prone  

---


---

## 🖼️ Application Demo Screenshots

Below are sample screenshots demonstrating the core features and UI of **DataSentinel**.

### 📌 Dataset Upload & Initial Analysis
![Dataset Upload](frontend/p.png)

---

### 📊 Dataset Quality Dashboard
![Quality Dashboard](frontend/p1.png)

---

### 🔍 Feature-Level Risk Diagnostics
![Feature Diagnostics](frontend/p2.png)

---

### ⚙️ Preprocessing Recommendations & Execution
![Preprocessing Execution](frontend/p3.png)

---

### 📥 Cleaned Dataset Download & Reports
![Dataset Download](frontend/p4.png)

---

## ⚙️ Supported Preprocessing Actions

| Category | Methods |
|--------|--------|
| Missing values | Mean, Median, Mode |
| Skewness | Log transformation |
| Scaling | StandardScaler |
| Leakage | Feature removal |
| Redundancy | Feature dropping |
| Multicollinearity | Drop or transform (user choice) |

> ⚠️ Destructive operations are **never executed automatically**.

---

## 🔁 End-to-End Workflow

1. Upload CSV dataset  
2. Optional target column selection  
3. Schema & data validation  
4. Dataset quality scoring  
5. Risk & leakage analysis  
6. Recommendation generation  
7. User-approved execution  
8. Dataset re-scoring  
9. Report generation  
10. Dataset download & rollback support  

---

## 🧱 System Architecture

### Frontend
- React
- Material UI (MUI)
- Axios
- Modular component design

### Backend
- Python
- FastAPI
- Pandas & NumPy
- Pydantic
- ReportLab (PDF generation)
- RESTful API architecture

---

## 🚀 Running the Project Locally

### Backend Setup
```bash
cd backend
python -m venv venv
venv\Scripts\activate   # Windows
pip install -r requirements.txt
uvicorn app.main:app --reload

```

### 🔧 Backend API Documentation

Once the backend server is running, you can access the interactive API documentation (Swagger UI) at:

```text
http://127.0.0.1:8000/docs
``` 

### 🎨 Frontend Setup

To start the frontend application locally, run the following commands:

```bash
cd frontend
npm install
npm start
```

## 🧠 Design Principles

- **Transparency over automation**  
  Every preprocessing step is explainable and visible to the user.

- **Reversibility by default**  
  All dataset transformations support rollback and version recovery.

- **No silent data loss**  
  Destructive actions are never applied without explicit confirmation.

- **Human-in-the-loop preprocessing**  
  Users remain in control of all critical data decisions.

- **Production-ready API contracts**  
  Designed for integration into real-world ML and MLOps pipelines.

---

## 🌱 Future Enhancements

- Visual comparison of datasets (before vs after)
- Batch execution for low-risk preprocessing actions
- ML model readiness and reliability scoring
- Docker-based containerized deployment
- Cloud integration (AWS / GCP)
- Support for Excel and Parquet file formats

---

## 👤 Author

**Prince Chaudhary**  
Machine Learning & Data Engineering Enthusiast  

- **GitHub:** https://github.com/Princechoudhary0705/DataSentinel  
- **LinkedIn:** https://www.linkedin.com/in/prince-choudhary-9937b02a0/



