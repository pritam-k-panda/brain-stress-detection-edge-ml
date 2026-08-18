# 🧠 Smart IoT Enabled Real-Time Brain Stress Level Detection Using Edge Machine Learning

## 📌 Project Overview

This project focuses on real-time brain stress level detection using **IoT data and Edge Machine Learning**.

The project evaluates multiple machine learning algorithms to identify the best-performing model for stress-level classification. After comparing KNN, SVM, Random Forest, and XGBoost, **XGBoost achieved the highest accuracy of 93.78%** and was selected for the Federated Learning implementation.

## 🎯 Objectives

- Detect brain stress levels using IoT-based physiological data.
- Compare different machine learning algorithms.
- Select the best-performing model.
- Implement Federated Learning to train a global model across multiple clients.
- Explore Edge Machine Learning for real-time stress detection.

## 📊 Machine Learning Model Comparison

| Algorithm | Accuracy |
|---|---:|
| KNN | 82.33% |
| SVM | 86.44% |
| Random Forest | 92.66% |
| **XGBoost** | **93.78%** |

Based on the comparison, **XGBoost** was selected for the Federated Learning implementation.

## 🤝 Federated Learning

Federated Learning was implemented using XGBoost with multiple clients.

- Number of clients: **3**
- Federated rounds: **3**
- Global model accuracy: **90.79%**

The approach allows models to be trained across different clients and combined into a global model without requiring all training data to be centralized.

## 📡 Input Features

The project uses IoT-related physiological/environmental measurements including:

- Temperature
- Humidity
- GSR (Galvanic Skin Response)
- Pulse

## 🛠️ Technologies Used

- Python
- Machine Learning
- Edge Machine Learning
- Federated Learning
- XGBoost
- Random Forest
- Support Vector Machine (SVM)
- K-Nearest Neighbors (KNN)
- Pandas
- NumPy
- Scikit-learn
- Matplotlib

## 📁 Project Structure

```text
brain-stress-detection-edge-ml/
│
├── brain-stress-detection.ipynb
└── README.md
