🧬 Breast Cancer Detection & Explainable AI (XAI)
This project focuses on the classification of breast cancer tumors (Malignant vs. Benign) using advanced Machine Learning algorithms. The primary goal is to achieve high diagnostic accuracy while ensuring model interpretability through SHAP analysis.

📌 Project Overview
Dataset: Breast Cancer Wisconsin (Diagnostic) dataset.

Objective: Develop a robust pipeline to classify tumors and identify the most critical biological markers.

Core Focus: Reducing the "Black Box" nature of AI in medical diagnostics.

🛠️ Tech Stack
Language: Python.

Machine Learning: XGBoost, Random Forest, Logistic Regression, Naive Bayes.

Data Science: Scikit-learn, Pandas, NumPy.

XAI Tools: SHAP (SHapley Additive exPlanations).

Visualization: Matplotlib, Seaborn.

⚙️ Key Workflow
1. Preprocessing & Feature Engineering
* Robust Scaling: Applied RobustScaler to handle outliers effectively by using the median and Interquartile Range (IQR).
  
* Outlier Management: Implemented capping to preserve extreme diagnostic signals without skewing the model.

2. Dimensionality Reduction (PCA vs. LDA)
   
* PCA: Reduced 30 features to 6 principal components while retaining 88% of the total variance.

* LDA: Projected data onto a single discriminative dimension, maximizing class separability for binary classification.

3. Model Performance (Top Results)

<img width="637" height="72" alt="image" src="https://github.com/user-attachments/assets/2e1bf33c-5cf0-4a10-a61f-7171deabefaf" />

Note: Minimizing False Negatives (only 1 case missed) was a priority to ensure patient safety in a clinical context.

🔍 Explainable AI (SHAP Analysis)

We utilized SHAP to interpret the XGBoost model's logic:

Global Importance: worst perimeter, worst texture, and area error were identified as the most influential features.

Feature Impact: High values of worst concave points and worst perimeter showed a strong positive correlation with Malignant predictions.
