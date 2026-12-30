&#x20;***Problem Set 02: Bank Marketing Subscription Prediction Using Logistic Regression***



**1. Introduction**

This project uses Logistic Regression, a supervised machine learning classification algorithm, to predict whether a bank customer will subscribe to a term deposit based on customer information and previous marketing campaign details.



&#x20;**2. Dataset**

\- Dataset: Bank Marketing Dataset (bank-full.csv)

\- Total records: 45,211

\- Total original features: 16

\- Target column: y

\- Target classes: yes and no



The target column indicates whether a customer subscribed to a term deposit.



**3. Methodology**



**Step 1: Data Loading and Inspection**

The dataset was loaded using Pandas. Its shape, data types, missing values, duplicate records, and target distribution were inspected.



**Step 2: Data Preprocessing**

\- The target column `y` was separated from the input features.

\- The `duration` feature was excluded to avoid data leakage because call duration is only known after the marketing call.

\- Numerical features were standardized using StandardScaler.

\- Categorical features were converted into numerical form using OneHotEncoder.



**Step 3: Train-Test Split**

The dataset was divided into:

\- 80% training data

\- 20% testing data



Stratified splitting was used to preserve the target class distribution.



**Step 4: Model Training**

A Logistic Regression model was trained using a Scikit-learn Pipeline.



The model used:

\- Maximum iterations: 1000

\- Class weight: balanced

\- Random state: 42



**Step 5: Model Evaluation**

The model was evaluated using:

\- Accuracy

\- Precision

\- Recall

\- F1-score

\- Confusion Matrix

\- ROC Curve and ROC-AUC Score



**4. Results**



\- Test Accuracy: 75.48%

\- ROC-AUC Score: 0.77



***Classification Report***



| Class | Precision | Recall | F1-score |

|---|---:|---:|---:|

| No | 0.94 | 0.77 | 0.85 |

| Yes | 0.27 | 0.62 | 0.37 |



&#x20;***Confusion Matrix***



| | Predicted No | Predicted Yes |

|---|---:|---:|

| Actual No | 6166 | 1819 |

| Actual Yes | 398 | 660 |



**5. Findings**

The model achieved 75.48% test accuracy and a ROC-AUC score of 0.77.



It identified 660 actual subscribers correctly out of 1,058 subscribers in the test dataset. However, its precision for the Yes class was 0.27, meaning many customers predicted as subscribers did not actually subscribe.



The results show that the model can identify potential subscribers to some extent, but its predictions are not perfect.



&#x20;**6. Conclusion**

This project demonstrates how Logistic Regression can be used for a binary classification problem. Data preprocessing, feature encoding, model training, and evaluation were performed using Python and Scikit-learn.



The results also show why accuracy alone is not sufficient for evaluating a classification model when the target classes are imbalanced.



**7. Technologies Used**

\- Python

\- Google Colab

\- Pandas

\- NumPy

\- Matplotlib

\- Seaborn

\- Scikit-learn

