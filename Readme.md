# 🔐 IoT Intrusion Detection System

A machine learning project for detecting and classifying network intrusions in IoT environments. Built using the **CICIoT2023 dataset** (~2.3M records, 33 attack types), this system implements and compares four supervised learning models — achieving over **97% accuracy** across all of them.

**Student:** Sarmad Ali (i22-1997)

---

## 📌 What This Project Does

This project builds an end-to-end ML pipeline that:

- Loads and preprocesses **169 CSV files** from the CICIoT2023 dataset (~2.3M network traffic records)
- Selects the **top 40 most informative features** using mutual information
- Trains and evaluates **4 ML classifiers** to detect malicious IoT traffic
- Prevents data leakage using **group-based train/test splitting** by source file

---

## 📁 Project Structure

```
Iot-Intrusion-Detection/
│
├── iot_intrusion_detection.ipynb   # Main Jupyter notebook (full pipeline)
└── README.md                        # Project documentation
```

---

## 📊 Dataset — CICIoT2023

**Source:** [Kaggle — CICIoT2023](https://www.kaggle.com/datasets/akashdogra/cic-iot-2023)

| Property | Details |
|---|---|
| Total records | ~2.3 Million (5% sample used for training) |
| CSV files | 169 part files |
| Features | 47 network traffic features |
| Attack types | 33 unique attacks across 7 categories |

**Attack Categories:**
- DDoS (ICMP, UDP, TCP, SYN, PSH-ACK floods, etc.)
- DoS (UDP, TCP, SYN floods)
- Mirai malware variants
- Reconnaissance
- Web-based attacks (Browser Hijacking, Command Injection, etc.)
- Brute Force
- Spoofing (ARP, DNS)

---

## ⚙️ ML Pipeline

| Step | Details |
|---|---|
| **1. Data Loading** | Load & concatenate 169 CSV files, 5% sampling |
| **2. Preprocessing** | Drop ID/IP columns, handle missing values, encode labels |
| **3. Feature Engineering** | Keep numeric features, standardize with `StandardScaler` |
| **4. Feature Selection** | `SelectKBest` with mutual information → top 40 features |
| **5. Train/Test Split** | `GroupShuffleSplit` by source file (prevents leakage) |
| **6. Model Training** | 4 classifiers with balanced class weights |
| **7. Evaluation** | Accuracy, balanced accuracy, confusion matrix, ROC, PR curves |

**Top 40 Selected Features include:** `Protocol Type`, `Rate`, `Srate`, `HTTP`, `HTTPS`, `DNS`, `TCP`, `UDP`, `ICMP`, `Variance`, `Covariance`, TCP flags (`SYN`, `FIN`, `RST`, `ACK`, `PSH`), and more.

---

## 🏆 Results

| Model | Accuracy | Balanced Accuracy | Training Time |
|---|---|---|---|
| **Random Forest** | 99.69% | 96.86% | 42.28s |
| **Decision Tree** | 99.63% | 97.04% | 7.49s |
| **KNN** | 99.11% | 92.39% | 0.32s |
| **Linear SVC** | 97.62% | **98.56%** | 39.24s |

**Cross-Validation (Random Forest, 5-fold Stratified):**
- Mean Accuracy: **99.68%**
- Std Deviation: **0.01%** (extremely stable)

> **Train/Test split:** 1,872,085 train rows / 462,166 test rows

---

## 🔧 Prerequisites

- Python 3.7+
- Jupyter Notebook

**Install dependencies:**
```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

---

## 🚀 How to Run

**1. Download the dataset:**
- Go to [Kaggle CICIoT2023](https://www.kaggle.com/datasets/akashdogra/cic-iot-2023)
- Extract all CSV files into a local directory

**2. Update the dataset path in the notebook:**
```python
DATA_DIR = "/path/to/your/ciciot2023/csv/files"
```

**3. Launch the notebook:**
```bash
jupyter notebook iot_intrusion_detection.ipynb
```

**4. Adjust parameters (optional):**
```python
SAMPLE_FRAC = 0.05        # 5% sample (set to 1.0 for full dataset)
TOP_K_FEATURES = 40       # Number of features to select
RANDOM_FOREST_EST = 100   # Trees in Random Forest
```

**5. Run all cells** to execute the full pipeline.

---

## 🤖 Model Details

### Decision Tree
- Max depth: 20 | Random state: 42
- Fastest interpretable model

### Random Forest
- 100 estimators | Balanced class weights | Parallel processing
- Best overall accuracy + feature importance scores

### Linear SVC
- Max iterations: 5000 | Balanced class weights
- Best balanced accuracy (handles class imbalance well)

### K-Nearest Neighbors
- K=5 neighbors | Parallel processing
- Fastest training time (0.32s)

---

## 📝 Notes

- Full dataset processing (~2.3M rows) requires **~16GB RAM** — use `SAMPLE_FRAC=0.05` for lighter runs
- `GroupShuffleSplit` by source file prevents data leakage between train/test sets
- All models use `class_weight='balanced'` to handle the heavily imbalanced dataset (benign traffic is a small minority)
