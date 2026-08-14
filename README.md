# SYNAPSE-AI PRO

**DecodeLabs Project 2 — Clinical Classification & Imaging Workstation**

> ⚠️ **EDUCATIONAL USE ONLY** — Not a medical device. Not for clinical diagnosis or patient care.

---

## 📖 Overview

SYNAPSE-AI PRO (MEDCLASS) is a desktop teaching application that combines:

- **Dual-viewport imaging workspace** — DICOM-style viewer with W/L, zoom, pan, measure, invert, and GhostLink saliency
- **Multi-model clinical classifier** — 6-model ensemble trained on 35 structured clinical features
- **Boundary Laboratory** — Counterfactual flip engine, fragility spectrum, model courtroom, and SCX (image–clinic coupling)

Unlike typical student projects that stop at "load data → train models → print accuracy," this is designed as a complete **workstation** for coursework, demonstration, and self-study.

---

## ✨ Key Features

| Module | Description |
|--------|-------------|
| **Viewer** | Clinical-style dual-viewport with W/L presets, zoom, pan, measure, invert, Hist EQ, and GhostLink saliency |
| **Classifier** | 6-model ensemble (k-NN, Naive Bayes, Decision Tree, Logistic Regression, Random Forest, MLP) with CV-weighted soft voting |
| **Case Score** | Single-case inference with uncertainty, model agreement, and probability visualization |
| **Boundary Laboratory** | Counterfactual flip engine, fragility spectrum, model courtroom, case fingerprint, nearest archetypes, and SCX |

### Models
1. Distance-weighted k-NN
2. Gaussian Naive Bayes
3. Decision Tree
4. Logistic Regression (one-vs-rest SGD)
5. Random Forest (bagged shallow trees)
6. Multilayer Perceptron

### Feature Space (35 inputs)
- **Demographics:** age, sex, bmi
- **Symptoms:** fever, cough, chest_pain, fatigue, dyspnea, wheeze, edema
- **Vitals:** spo2, hr, sbp, dbp, temp_c, rr
- **Labs:** wbc, neutrophil_pct, lymphocyte_pct, crp, procalcitonin, glucose, creatinine, bnp, troponin, d_dimer, lactate
- **History:** smoker, comorbidity, diabetes, hypertension, copd, ckd
- **Imaging:** cxr_opacity_score, cxr_cardiomegaly_idx

### Classes
- Normal · Respiratory · Cardiac · Systemic

---

## 🚀 Quick Start

### Requirements
- Python 3.10+
- Desktop environment (Qt / PySide6)

### Installation

```bash
git clone https://github.com/yourusername/synapse-ai-pro.git
cd synapse-ai-pro

python -m venv .venv

# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate

pip install PySide6 numpy matplotlib pillow
