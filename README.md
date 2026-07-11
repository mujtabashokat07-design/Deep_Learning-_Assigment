# 📊 Customer Churn Prediction using ANN

## 🚀 Project Overview

This project focuses on predicting customer churn using an Artificial Neural Network (ANN). Customer churn means identifying whether a customer is likely to leave a company or not.

The goal of this project is to build a complete deep learning pipeline including data preprocessing, model training, and evaluation.

---

## 🧠 Problem Statement

Companies want to know which customers are likely to leave so they can take action in advance. This project uses machine learning and deep learning techniques to solve that problem.

---

## 🛠️ Technologies Used

* Python 🐍
* Pandas & NumPy
* Scikit-learn
* TensorFlow / Keras
* Matplotlib & Seaborn

---

## 📂 Dataset

We used the **Telco Customer Churn Dataset**, which contains:

* Customer details (gender, tenure, etc.)
* Services (internet, phone, etc.)
* Billing information
* Target variable: Churn (Yes/No)

---

## ⚙️ Project Steps

### 1️⃣ Data Preprocessing

* Converted `TotalCharges` to numeric
* Removed missing values
* Applied One-Hot Encoding for categorical data
* Converted target variable into 0 and 1
* Feature scaling using StandardScaler

---

### 2️⃣ Train-Test Split

* 80% data used for training
* 20% data used for testing

---

### 3️⃣ Model Architecture (ANN)

* Input Layer
* Hidden Layer 1 → 32 neurons (ReLU)
* Hidden Layer 2 → 16 neurons (ReLU)
* Output Layer → 1 neuron (Sigmoid)

---

### 4️⃣ Model Training

* Optimizer: Adam
* Loss Function: Binary Crossentropy
* Epochs: 50
* Batch Size: 32
* Validation Split: 20%

---

### 5️⃣ Model Evaluation

* Accuracy
* Precision
* Recall
* F1 Score
* Confusion Matrix

---

### 📈 Results

The model successfully predicts whether a customer will churn or not.
Performance is evaluated using multiple metrics to ensure balanced results.

---

## 📊 Visualizations

* Accuracy vs Validation Accuracy graph
* Loss vs Validation Loss graph
* Confusion Matrix

---

## 💾 Model Saving

The trained model is saved in `.h5` format for future use.

---

## ⚠️ Challenges Faced

* Handling missing values in dataset
* Converting categorical data into numeric form
* Dealing with class imbalance

---

## 🎯 Conclusion

This project demonstrates how deep learning can be used to solve real-world business problems like customer churn prediction. The ANN model provides a good baseline and can be improved further with tuning.

---

## 🔮 Future Improvements

* Hyperparameter tuning
* Use of Dropout layers
* Trying other models (Random Forest, XGBoost)
* Deployment using Streamlit

---

## 👨‍💻 Author

**Mujtaba Shokat**
Aspiring Data Scientist & AI Enthusiast 🚀
