# bank-customer-churn-prediction
# 🤖 Customer Churn Prediction using ANN

## 📌 Overview

This project predicts whether a bank customer will churn (leave) using an **Artificial Neural Network (ANN)**. It uses the **Churn_Modelling.csv** dataset and follows a standard ML pipeline of preprocessing, training, and evaluation.

## 📂 Dataset

**File:** `Churn_Modelling.csv`

### Key Columns:

* `CreditScore` – Customer’s credit score
* `Geography` – Country (France, Spain, Germany)
* `Gender` – Male/Female
* `Age` – Customer age
* `Tenure` – Years with bank
* `Balance` – Account balance
* `NumOfProducts` – Number of products used
* `HasCrCard` – 1 = Yes, 0 = No
* `IsActiveMember` – 1 = Active, 0 = Inactive
* `EstimatedSalary` – Estimated salary
* `Exited` – **Target (1 = Churn, 0 = Not Churn)**

*(RowNumber, CustomerId, and Surname are removed before modeling.)*

## 🧹 Preprocessing

* One-Hot Encoding for `Geography` and `Gender`
* Train-test split (80:20)
* Feature Scaling using `StandardScaler`

## 🧠 Model

* Simple ANN with:

  * 1 hidden layer (3 neurons, sigmoid)
  * Output layer (1 neuron, sigmoid)
* Loss: `binary_crossentropy`
* Optimizer: `adam`

## 🚀 How to Run

1. Open `customer-churn-prediction-using-ann.ipynb` in Jupyter/Kaggle.
2. Ensure dataset path is correct.
3. Run all cells sequentially.

## 🎯 Objective

Identify customers likely to churn so banks can improve retention strategies.

## 🔮 Future Work

* Add more hidden layers
* Use ReLU activation
* Try Random Forest / XGBoost
* Hyperparameter tuning

---

Agar chaho to main isme **badges (Python, TensorFlow, Accuracy), results section, aur folder structure** bhi add kar deta hoon.
