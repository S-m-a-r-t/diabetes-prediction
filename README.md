# diabetes-prediction
This project predicts diabetes using machine learning models—Decision Tree, MLP, and KNN. Trained on the Pima Indians Diabetes dataset, it analyzes health parameters like glucose, BMI, and age to classify outcomes. Models are compared for accuracy to aid early detection of diabetes.
# 🩺 Diabetes Prediction Model

## 📌 Overview
This project aims to build a **machine learning-based diabetes prediction system** using patient health data.  
The models implemented include:
- Decision Tree Classifier 🌳
- Multi-Layer Perceptron (MLP) Classifier 🤖
- K-Nearest Neighbors (KNN) Classifier 👥

The models predict whether a patient has diabetes (`1`) or not (`0`) based on features such as glucose level, BMI, insulin, and other health parameters.

---

## 📂 Dataset
The dataset used is the **Pima Indians Diabetes Database**, which contains:
- **Rows:** 768 samples  
- **Features:** 8 medical predictor variables (e.g., Glucose, Insulin, BMI, Age)  
- **Target:** Outcome (0 = No Diabetes, 1 = Diabetes)  

---

## ⚙️ Installation & Requirements
Clone this repository and install dependencies:

```bash
git clone https://github.com/your-username/diabetes-prediction.git
cd diabetes-prediction
pip install -r requirements.txt
```
| Model             | Training Accuracy | Testing Accuracy |
| ----------------- | ----------------- | ---------------- |
| Decision Tree 🌳  | 85%               | 75%              |
| MLP Classifier 🤖 | 88%               | 78%              |
| KNN Classifier 👥 | 84%               | 76%              |
