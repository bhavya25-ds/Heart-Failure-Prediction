# ❤️ Heart Failure Prediction
Predicting patient survival (death event) from clinical health records using Logistic Regression, Random Forest and SVC, with cross-validation to pick the best performing model.

## ✨ Features
* **Exploratory Data Analysis:** Checks for missing values, examines the class balance of death events, and visualizes feature correlations using a heatmap.
* **Age Distribution Analysis:** Plots patient age against death events to spot patterns across age groups.
* **Multi-Model Cross Validation:** Compares Logistic Regression, Random Forest, and SVC using K-Fold cross validation to identify the best performing algorithm.
* **Stratified Train/Test Split:** Splits data with stratification on the target so both sets preserve the same death-event ratio.
* **Standard Scaling:** Standardizes all features to zero mean and unit variance before model training.
* **Confusion Matrix Visualization:** Evaluates false positives and false negatives using ConfusionMatrixDisplay.

## 🛠️ Tech Stack
* **Language:** Python 3.13
* **Data Analytics:** Pandas, NumPy
* **Data Visualization:** Seaborn, Matplotlib
* **Machine Learning:** Scikit-Learn (SVC, RandomForestClassifier, LogisticRegression, StandardScaler, cross_val_score)
* **Dataset:** Clinical records dataset (`clinical_records.csv`) — 12 clinical features per patient (age, anaemia, creatinine phosphokinase, diabetes, ejection fraction, high blood pressure, platelets, serum creatinine, serum sodium, sex, smoking, follow-up time)

## 🚀 Setup
1. Clone the repo.
2. Install dependencies: `pip install pandas numpy matplotlib seaborn scikit-learn`
3. Run `main.ipynb` cell by cell.
4. Find predictions in `Predictions.csv`

## 📊 Results
* **Best Model:** Random Forest Classifier
* **Cross-Validation Scores:** Logistic Regression 83.7% · Random Forest 85.4% · SVC 80.8%
* **Train Accuracy:** 100%
* **Test Accuracy:** 83.3%
* **Key Observation:** The dataset is skewed, with roughly twice as many survivors as death events. The final model made 3 false positives and 7 false negatives on the test set — the 100% train accuracy alongside 83.3% test accuracy suggests the model is overfitting slightly to the training data.
