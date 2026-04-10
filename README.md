# ❤️ ECG Arrhythmia Classification Using Deep Learning  

An end-to-end deep learning pipeline for automated classification of cardiac arrhythmias from ECG signals using a 1D Convolutional Neural Network (1D-CNN).

---

## 📌 Overview  

Cardiac arrhythmias are abnormalities in heart rhythm that can lead to serious health risks if not detected early. Manual ECG analysis is time-consuming and requires expert interpretation.  

This project leverages deep learning to **automatically classify ECG heartbeats** into clinically relevant categories using the MIT-BIH Arrhythmia Dataset.

---

## 📂 Dataset  

- **Name:** MIT-BIH Arrhythmia Dataset  
- **Source:** Kaggle
- **Records:** 48  
- **Total Beats:** 110,000+ annotated heartbeats  
- **Sampling Frequency:** 360 Hz  

---

## ⚙️ Pipeline  

### 1. Signal Preprocessing  
- Z-score normalization  
- R-peak detection  
- Beat segmentation (fixed length: 300 samples per beat)  

### 2. Handling Class Imbalance  
- ~83% of data belongs to Normal class  
- Applied:
  - Oversampling of minority classes  
  - Class weights using Scikit-learn  

### 3. Data Splitting  
- Patient-level split (important for clinical ML)  
  - Train: 60%  
  - Validation: 20%  
  - Test: 20%  
- Prevents **data leakage**  

---

## 🧠 Model Architecture  

**1D Convolutional Neural Network (1D-CNN)**  

- 3 Convolutional Blocks:
  - Conv1D  
  - BatchNormalization  
  - ELU Activation  
  - MaxPooling  

- Regularization:
  - Dropout (0.2 – 0.5)  
  - L2 Regularization  

---

## 🧪 Training Strategy  

- Optimizer: Adam  
- Callbacks:
  - EarlyStopping  
  - ReduceLROnPlateau  

---

## 📊 Results  

| Metric        | Value  |
|--------------|--------|
| Accuracy      | 84.5%  |
| AUC (Class V) | 0.995  |
| AUC (Class N) | 0.928  |

### Evaluation Metrics  
- Precision  
- Recall  
- F1-Score  
- Confusion Matrix  
- ROC-AUC Curves  

---

## 🫀 Classes (AAMI Standard)  

| Label | Description            |
|------|------------------------|
| N    | Normal                 |
| S    | Supraventricular       |
| V    | Ventricular            |
| F    | Fusion                 |

---

## 🛠️ Tech Stack  

- **Language:** Python  
- **Libraries:**  
  - TensorFlow / Keras  
  - NumPy  
  - Pandas  
  - Scikit-learn  
  - Matplotlib  

---

## 📁 Project Structure  
