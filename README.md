# LOS Prediction — ML Model (MIMIC Dataset)

A concise machine-learning project for predicting **hospital Length-of-Stay (LOS)** using the **MIMIC clinical dataset**. Designed for research, benchmarking, and reproducible experimentation.

## Features
- LOS prediction as **regression (days)** or **classification (short/medium/long)**
- Data extraction and preprocessing workflows tailored for **MIMIC-III / MIMIC-IV**
- Supports standard tabular ML models
- Evaluation with clinically relevant metrics
- Optional lightweight API for serving predictions

## Workflow
1. Extract required tables from **MIMIC** (e.g., admissions, patients, labs, vitals)
2. Build model-ready features at or near time of admission
3. Train baseline LOS models
4. Evaluate performance and interpret key predictors
5. Optionally serve predictions via API

## Requirements
Access to the **MIMIC dataset** (credentialed) and a working environment for processing large clinical datasets.

## Data Notes
No raw MIMIC data is included.  
Users must comply with **PhysioNet** data use policies and ensure patient privacy.

## Ethics
Intended for research use. LOS predictions should **not** replace clinical judgment; validate models carefully before any operational deployment.

## License
MIT License.

## Author
**Dr. Akshaya Tharankini A**  
Healthcare Data & AI Specialist | SQL | Python | Power BI  
*Email: drakshayatharankini@gmail.com*  
*LinkedIn: https://www.linkedin.com/in/dr-akshaya-tharankini/*
