# MNIST Handwritten Digit Classification using SVM

This project implements a **Support Vector Machine (SVM)** classifier to recognize handwritten digits from the **MNIST dataset**.  
The implementation uses **offline CSV files (`mnist_train.csv`, `mnist_test.csv`)** instead of fetching the dataset online.  

## 📌 Features
- Preprocessing of MNIST CSV data
- Normalization of pixel values (0–255 → 0–1)
- Training on a **subset of 10,000 images** (to improve speed)
- Evaluation metrics:
  - Confusion Matrix (heatmap)
  - Classification Report (Precision, Recall, F1-score)
  - ROC-AUC score (One-vs-Rest strategy)
  - ROC Curves (for selected classes)

## ⚙️ Requirements
Install the required Python libraries:


