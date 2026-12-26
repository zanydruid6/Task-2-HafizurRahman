<div align="center">

![SYNAPSE-AI PRO cover](cover.png)

# SYNAPSE-AI PRO: Clinical Classification and Imaging Workstation

**DecodeLabs Project 2: a desktop teaching workstation that predicts, and also stress-tests its own decision boundary**

[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue)](https://www.python.org/)
[![Domain](https://img.shields.io/badge/domain-clinical_AI-blue)](#overview)
[![Use](https://img.shields.io/badge/use-coursework_and_self--study-orange)](#disclaimer)
[![Author](https://img.shields.io/badge/author-Hafizur_Rahman_Chowdhury-success)](#author)

</div>

---

## Overview

SYNAPSE-AI PRO (MEDCLASS) combines a Synapse-inspired dual-viewport imaging workspace, a multi-model clinical classifier, and a decision-boundary laboratory in one desktop application. It is built for coursework, demonstration, and self-study.

Many student AI projects stop at loading a table, training 2 or 3 models, and printing accuracy. This project is designed as a workstation:

1. Review chest radiographs in a clinical-style viewer
2. Train and inspect a research-style multi-model ensemble
3. Score structured clinical cases with uncertainty and model disagreement
4. Stress-test predictions with counterfactual and fragility analysis

The central idea is the **Boundary Laboratory**: the system does not only answer "what is the prediction?", it also helps answer "how close is this case to a different prediction, and do the models agree?"

## Features

### Viewer (dual-viewport imaging)

- Worklist seeded with open research chest X-ray samples, with local import and remove
- Viewport A for the primary radiograph, viewport B for GhostLink overlay or prior comparison
- Window/level by drag, sliders, and presets (Default, Lung, Mediastinum, Bone-ish)
- Zoom, pan, measure, reset, invert, histogram equalization, compare previous
- Intelligence rail with live histogram, image statistics, and measure readout

### GhostLink (teaching saliency)

- Gradient-based structure emphasis plus local contrast energy, shown as a heat-style ghost on viewport B
- Supports discussion of where the image is structurally busy
- Not a certified diagnostic AI heatmap and not a deep-learning Grad-CAM product by itself

### Classifier (multi-model ensemble)

- **35 input features:** demographics, symptoms, vitals, labs, history, and imaging proxies
- **4 classes:** Normal, Respiratory, Cardiac, Systemic
- **6 models:** distance-weighted k-NN, Gaussian Naive Bayes, Decision Tree, Logistic Regression (one-vs-rest SGD), Random Forest (bagged shallow trees), and a small Multilayer Perceptron
- Soft-vote ensemble with weights derived from internal cross-validation accuracy
- Metrics: hold-out accuracy, macro-F1, macro-AUC, Brier score, calibration proxy, per-class precision/recall/F1, confusion matrix, model comparison, and permutation feature importance
- The default training cohort is **synthetic and class-conditional**, so the demo is reproducible without private hospital data

### Case score

- Grouped form for all 35 variables, plus a loadable teaching case
- Predicted class, confidence, predictive-entropy uncertainty, probability bars, per-model votes, and agreement summary

### Boundary Laboratory

- **Counterfactual Flip Engine:** searches small feature edits inside physiological bounds to flip the prediction toward a runner-up class, reporting edit cost and ranked feature levers
- **Fragility Spectrum:** relative flip cost toward each alternative class
- **Model Courtroom:** each base model as a juror, with majority vote, consensus, and dissenters
- **Case Fingerprint:** a stable teaching signature of the feature vector
- **Nearest Archetypes:** closest training prototypes in standardized feature space
- **SCX (Saliency-Clinic Coupling Index):** compares image saliency energy with clinical imaging proxies

## Tech stack

- Python 3.10+
- PySide6 (Qt desktop UI)
- NumPy, Matplotlib, Pillow

The application is a single large file: `PythonProject2/project2.py`.

## How to run

```bash
git clone https://github.com/zanydruid6/Task-2-HafizurRahman.git
cd Task-2-HafizurRahman
pip install PySide6 numpy matplotlib pillow
python PythonProject2/project2.py
```

A desktop environment able to run Qt / PySide6 windows is required. Start in the Viewer with a seeded chest X-ray sample, then train the ensemble in the Classifier tab, score a case, and open the Boundary Laboratory to stress-test the decision.

## Disclaimer

SYNAPSE-AI PRO is a teaching application for coursework, demonstration, and self-study. It is not a clinical product and must not be used for real patient care. The default training data is synthetic; research claims would require approved real clinical datasets.

## Author

**Hafizur Rahman Chowdhury**
GitHub: [@zanydruid6](https://github.com/zanydruid6)

DecodeLabs Project 2 (coursework Task 2).
