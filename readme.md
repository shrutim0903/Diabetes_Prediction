Diabetes Prediction using Machine Learning

## Project Overview

This project aims to diagnose the presence of diabetes in patients based on key diagnostic measurements. It explores, preprocesses, and models the **Pima Indians Diabetes Dataset** using several classification algorithms, including **Logistic Regression** and **Random Forest Classifier**, to identify the most robust model for prediction.

The final model selected is the "Random Forest Classifier", which achieved the highest stable accuracy.

##Dataset: Diabetes Dataset

The analysis uses the `diabetes.csv` dataset, which includes diagnostic information for female patients:
* `Pregnancies`
* `Glucose` (A key predictor)
* `Blood Pressure`
* `Skin Thickness`
* `Insulin`
* `BMI`
* `Diabetes Pedigree Function`
* `Age`
* Target Variable: `Outcome` (1 = Diabetic, 0 = Non-diabetic).

##Class Distribution (Imbalance)
The dataset exhibits a mild class imbalance (500 non-diabetic vs. 268 diabetic cases). 


##Methodology and Code Implementation

### 1. Data Preprocessing (Imputation)
The initial step involved handling **missing values** represented by zeros (`0`) in columns like `Glucose`, `Blood Pressure`, `BMI`, `Skin Thickness`, and `Insulin`, as these values are biologically impossible to be zero. These zeros were replaced using median imputation of the non-zero values in their respective columns.

### 2. Model Comparison and Selection
The following algorithms were evaluated:
1.Logistic Regression
2.Decision Tree**
3.Random Forest Classifier (Selected Model)

The Random Forest model achieved the best balance of performance metrics (Accuracy, Precision, Recall).

###3.Handling Class Imbalance (SMOTE)
The dataset exhibits a mild class imbalance (significantly more non-diabetic cases than diabetic cases). To investigate the impact of balancing the dataset, the Synthetic Minority Over-sampling Technique (SMOTE) was applied.

Observation: After applying SMOTE, all three models (Logistic Regression, Decision Tree, and Random Forest) showed a decrease or minimal change in overall accuracy. This suggested that for this specific dataset and feature set, the imbalance was minor enough that oversampling introduced noise rather than predictive signal.


Final Model Performance
Model                      Accuracy(Before SMOTE)  Accuracy (After SMOTE)    Selected?
Logistic Regression        0.7619047619047619      0.7337662337662337          No
Decision Tree              0.7402597402597403      0.7337662337662337          No
Random Forest Classifier   0.7835497835497836      0.7597402597402597          Yes

###Interpretation
| Final Model| Random Forest | Selected for its stability and high performance.|
| Accuracy| 78.35% | The model correctly classified the patient status 78.35% of the time.|
| ROC AUC Score | 0.84 | Indicates excellent discriminatory power.|

Confusion Matrix
The confusion matrix highlights the specific correct and incorrect predictions made by the model. 


How to Run the Project

1. Clone the Repository:

   git clone https://github.com/shrutim0903/Diabetes-Prediction-Random-Forest.git 
   cd Diabetes-Prediction

2. Install Dependencies:
    
    pip install -r requirements.txt
    

3.  Run the Notebook:
    Launch Jupyter and open the file `Diabetes_Prediction.ipynb`. Execute the cells            sequentially to reproduce the data loading, preprocessing, model comparison, and  final results.




##Future Improvements
- Apply balanced techniques (class weights)
- Test more ML models (XGBoost)
- Hyperparameter tuning
- Deploy using Streamlit or Flask

Author
**Shruti Mandale**

Feel free to contribute or raise issues!
