# Network-Intrusion-Detection-System


This repository contains a complete machine learning solution for detecting and classifying malicious network behavior using a rich, feature-based dataset.  
The project focuses on building a **robust, interpretable, and high-performing multi-class classifier** to identify various network intrusion types — including rare and critical attack classes.

---

## 📘 Overview

The primary goal is to develop a **multi-class classification model** capable of identifying different network intrusion types based on session-level features.  
The task required careful attention to **data preprocessing**, **class imbalance**, and **model interpretability** to ensure performance stability across both common and rare attack types.

---

## 🎯 Problem Statement

The dataset consists of **session-level network traffic data** containing metrics such as packet counts, byte volumes, protocol types, and timing features.  
The major challenge was **extreme class imbalance** — most records belonged to benign categories (Normal, Generic), while dangerous classes like **Worms**, **Shellcode**, and **Backdoor** were significantly underrepresented.

---

## ⚙️ Approach

### 🔹 Data Preprocessing
- Missing values handled using **KNN Imputer** (multivariate approach).  
- **Label encoding** applied to categorical features with consistent mappings across train and test sets.  
- Target labels encoded numerically for compatibility with multi-class objectives.  
- All transformations encapsulated in a **data pipeline** for reproducibility.  

### 🔹 Class Imbalance Handling
- Computed **class weights** inversely proportional to class frequencies and applied during training.  
- Used **SMOTE** oversampling to boost minority class representation.  

### 🔹 Model
- Implemented **XGBoost** with `multi:softprob` objective for multi-class probability outputs.  
- Tuned key hyperparameters:  
  - `max_depth`, `learning_rate`, `n_estimators`  
  - `subsample`, `colsample_bytree`  
  - `scale_pos_weight`, `reg_lambda`, `reg_alpha`  
- Applied **early stopping** on stratified validation folds to prevent overfitting.  

---

## 📈 Evaluation Metrics

Performance was measured across multiple evaluation metrics:

- **Weighted F1 Score** *(Primary metric)*  
- **Multiclass Log Loss (mlogloss)**  
- **Multiclass ROC AUC**  
- **Per-class precision, recall, and F1-score**  
- **Confusion Matrix** for visual analysis of misclassifications  

---

## 🔍 Error Analysis

- Utilized **SHAP values** to interpret feature importance and class-level decision patterns.  
- Identified confusion between similar attack types (e.g., **DoS** and **Exploits**) caused by overlapping feature patterns.  
- Trained an additional **binary XGBoost model** to better separate frequently confused class pairs.  

---

## 🧪 Results

- Significant improvement in **recall and precision** for minority attack classes.  
- Noticeable reduction in **false negatives** for critical categories (DoS, Exploits, Shellcode, Worms).  
- Final model achieved **balanced and stable performance**, validated by a strong **Weighted F1 Score**.  

---

## 🚀 Future Improvements

- Apply **dimensionality reduction (PCA)** to improve class separability.  
- Explore **alternative encoding strategies** such as one-hot encoding for categorical features.  
- Develop **stacked ensemble models** combining XGBoost, LightGBM, and CatBoost with meta-model voting for enhanced performance.  

---
