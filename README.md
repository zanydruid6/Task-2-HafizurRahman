# SYNAPSE-AI PRO

**DecodeLabs Project 2 — Clinical Classification & Imaging Workstation**

SYNAPSE-AI PRO (MEDCLASS) is a desktop teaching application that combines a Synapse-inspired dual-viewport imaging workspace, a multi-model clinical classifier, and a decision-boundary laboratory. It is built for coursework, demonstration, and self-study. It is not a clinical product and must not be used for real patient care.

---

## 1. Project summary

Many student AI projects stop at:

- load a table
- train 2–3 models
- print accuracy

This project is designed as a **workstation**:

1. Review chest radiographs in a clinical-style viewer
2. Train and inspect a research-style multi-model ensemble
3. Score structured clinical cases with uncertainty and model disagreement
4. Stress-test predictions with counterfactual and fragility analysis

The central distinctive idea is the **Boundary Laboratory**: the system does not only answer “what is the prediction?” — it also helps answer “how close is this case to a different prediction, and do the models agree?”

---

## 2. Application modules

### 2.1 Viewer

The Viewer tab is a dual-viewport imaging workspace.

**Worklist**
- Seeded with open research chest X-ray samples
- Supports local import through **Add files**
- Supports remove study from the session worklist
- Shows study id, size, source, and LOCAL/OPEN tags

**Dual viewport**
- Viewport A: primary radiograph
- Viewport B: secondary view for GhostLink overlay or prior comparison

**Image tools**
- **W/L (Window/Level)**
  - Select W/L tool
  - Left-drag on viewport A to change contrast/brightness
  - Horizontal drag adjusts window
  - Vertical drag adjusts level
  - Sliers and presets are also available
- **Presets**
  - Default
  - Lung
  - Mediastinum
  - Bone-ish
- **Zoom**
  - Mouse wheel on viewport A
- **Pan**
  - Middle-mouse drag
  - or Shift + left-drag
- **Measure**
  - Select Measure
  - Click point 1 on viewport A
  - Move mouse for rubber-band preview
  - Click point 2 to finalize
  - Shows on-image line and approximate pixel length
- **Reset**
  - Restores pan/zoom/W/L defaults and reloads the active study
- **Invert**
  - Inverts image polarity
- **GhostLink**
  - Builds a saliency ghost for viewport B
- **Hist EQ**
  - Toggles histogram equalization
- **Compare previous**
  - Places the previous worklist item on viewport B

**Intelligence rail**
- GhostLink controls
- Live histogram
- Image statistics
- Measure readout
- Optional linked ensemble hint for the open session

### 2.2 GhostLink™

GhostLink is a teaching saliency module.

- Computes gradient-based structure emphasis
- Adds local contrast energy
- Displays a heat-style ghost over the radiograph on viewport B
- Intended to support visual discussion of “where the image is structurally busy”
- Not a certified diagnostic AI heatmap and not a deep-learning Grad-CAM product by itself

### 2.3 Classifier

The Classifier tab trains a multi-model supervised stack on structured clinical features.

**Feature space (35 inputs)**
- Demographics: age, sex, bmi
- Symptoms: fever, cough, chest_pain, fatigue, dyspnea, wheeze, edema
- Vitals: spo2, hr, sbp, dbp, temp_c, rr
- Labs: wbc, neutrophil_pct, lymphocyte_pct, crp, procalcitonin, glucose, creatinine, bnp, troponin, d_dimer, lactate
- History: smoker, comorbidity, diabetes, hypertension, copd, ckd
- Imaging proxies: cxr_opacity_score, cxr_cardiomegaly_idx

**Classes**
- Normal
- Respiratory
- Cardiac
- Systemic

**Models**
1. Distance-weighted k-NN
2. Gaussian Naive Bayes
3. Decision Tree
4. Logistic Regression (one-vs-rest SGD)
5. Random Forest (bagged shallow trees)
6. Multilayer Perceptron (small neural net)

**Ensemble method**
- Each model is evaluated with internal cross-validation on the training split
- Soft-vote weights are derived from CV accuracy
- Final ensemble probabilities are weighted averages of base-model probabilities

**Metrics shown after training**
- Hold-out accuracy
- Macro-F1
- Macro-AUC
- Brier score
- ECE-style calibration proxy
- Per-class precision, recall, F1, support
- Confusion matrix
- Model-by-model comparison
- Permutation feature importance (top features)

**Important data note**
- The default training cohort is synthetic and class-conditional
- This keeps the demo reproducible without private hospital data
- For research claims, replace it with approved real clinical datasets

### 2.4 Case score

The Case score tab performs inference on one structured case.

**Inputs**
- Grouped feature form for all 35 variables
- Load teaching case button for a default demonstration profile

**Outputs**
- Primary predicted class
- Confidence of the top class
- Uncertainty from predictive entropy
- Probability bars for all classes
- Per-model vote list
- Agreement summary across base models

**Interpretation guidance**
- High confidence + low uncertainty + high model agreement → more stable demo decision
- High confidence but high dissent → inspect Boundary Laboratory
- Low confidence / high uncertainty → treat as ambiguous teaching case

### 2.5 Boundary Laboratory

This is the distinctive analysis module.

#### Counterfactual Flip Engine
- Starts from the current case vector
- Searches small feature edits inside physiological bounds
- Tries to move the prediction toward a runner-up class
- Reports:
  - original class
  - target class
  - whether a flip occurred
  - relative edit cost
  - ranked feature levers (deltas)

#### Fragility Spectrum
- Estimates relative flip cost toward each alternative class
- Helps visualize whether the decision is brittle or stable
- Lower cost to another class means the boundary is nearby

#### Model Courtroom
- Treats each base model as a juror
- Reports majority vote
- Reports consensus percentage
- Lists dissenting models and their preferred classes

#### Case Fingerprint
- Creates a stable teaching signature of the feature vector
- Useful for referring to a case configuration during demos

#### Nearest Archetypes
- Finds nearest training prototypes in standardized feature space
- Returns label and distance for closest examples

#### SCX (Saliency–Clinic Coupling Index)
- Compares image saliency energy with clinical imaging proxies
- Reports coupling and tension
- Highlights whether image emphasis and structured imaging features appear aligned

---

## 3. Why this project is distinctive

### Compared with typical coursework projects
- Not only accuracy printing
- Full desktop workstation UI
- Imaging + tabular AI in one application
- Uncertainty, dissent, and counterfactual analysis included

### Compared with ordinary image viewers
- Not only open and pan/zoom
- Adds GhostLink teaching saliency
- Adds structured clinical scoring in the same app

### Compared with ordinary “AI prediction” demos
- Not only a single label
- Adds:
  - multi-model votes
  - fragility spectrum
  - counterfactual flip path
  - image–clinic coupling index

**Short unique claim**  
A dual-viewport teaching workstation that predicts and also stress-tests its own decision boundary.

---

## 4. Requirements

- Python 3.10 or newer
- A desktop environment able to run Qt / PySide6 windows
- Dependencies:

```bash
pip install PySide6 numpy matplotlib pillow
