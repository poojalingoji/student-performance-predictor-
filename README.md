# 🎓 Student Performance Predictor

An end-to-end Machine Learning web application built with **Python** and **Streamlit** to predict students' final academic grades (**G3**) and identify at-risk learners early using the **UCI Student Performance Dataset**.

## 📦 Full Project Files (Google Drive)
Due to GitHub's file size limits, the complete project bundle (including datasets, trained model artifacts, and full workspace files) is hosted on Google Drive:
- **[Download Complete Project Archive (Google Drive)](https://drive.google.com/file/d/1CXirhSoA6E9x_eapNfqkhqyC1czO6ptd/view?usp=sharing)**

## 🚀 Features
- **Dual Prediction Modes:**
  - **Full Semester Mode:** Uses first and second period grades (`G1`, `G2`) alongside academic and lifestyle factors for high-precision final grade forecasting.
  - **Early Warning Mode:** Evaluates pre-exam demographics, study habits, and attendance for early academic intervention.
- **Individual Risk Diagnostics:** Calculates predicted final grade (`0–20` scale) and at-risk probability with customizable alert sensitivity thresholds.
- **Cohort Batch Analytics:** Visualizes cohort grade distributions, passing rates, and flags at-risk students with downloadable scored CSV reports.
- **Model Explainability:** Highlights key factors influencing student outcomes (past failures, study time, absences, etc.).

## 🛠️ Tech Stack
- **Frontend / Deployment:** Streamlit
- **Data Processing & Visualization:** Pandas, NumPy, Plotly / Matplotlib
- **Machine Learning:** Scikit-Learn (Regression & Ensemble Learning)

## 📊 Dataset
- **Source:** UCI Student Performance Dataset (395 student records, 33 features)
- **Target Variable:** `G3` (Final Grade)

## ⚙️ How to Run Locally
1. Clone the repository (or download the full archive from the Google Drive link above):
   ```bash
   git clone [https://github.com/poojalingoji/student-performance-predictor.git](https://github.com/poojalingoji/student-performance-predictor.git)
   cd student-performance-predictor
