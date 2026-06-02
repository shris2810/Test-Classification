# 📰 Automated Text Classification Pipeline with Reproducible Training

## What It Does
A production-ready NLP pipeline that classifies text into multiple categories (news topics / user intents) with full experiment reproducibility. Every training run is versioned, tracked, and automatically evaluated for data drift — so results are always explainable and replicable.

---

## 🛠 Tech Stack

| Layer | Tools |
|---|---|
| Modeling | PyTorch · Scikit-learn |
| Data & Model Versioning | DVC · AWS S3 |
| Drift Detection | Evidently AI |
| CI/CD | GitHub Actions |
| Dataset | AG News · CLINC150 |

---

## 🏗 Architecture

Raw Data (S3) 

│

▼

[DVC Pull] ──► Versioned Dataset

│

▼

[Training] ──► PyTorch / Scikit-learn Model

│

▼

[DVC Push] ──► Versioned Model Artifact (S3)

│

▼

[GitHub Actions CI] ──► Evaluation + Evidently AI Drift Report

- **DVC** tracks dataset and model versions, linked to **AWS S3** as remote storage
- Every `git push` triggers the **GitHub Actions** pipeline
- Pipeline runs model evaluation and generates an **Evidently AI** drift report to flag distribution shifts in incoming text

---

## 📊 Results

> 🚧 **In Progress**

---

## 🚀 How to Run

> 🔜 **Coming Soon**
