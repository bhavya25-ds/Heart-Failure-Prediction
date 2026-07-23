# ❤️ Heart Failure Prediction

Predicting patient survival from clinical health records. In a medical context, false negatives (missing a death event) are far more costly than false positives — so recall on the death event class is the metric that actually matters, not overall accuracy.

## ✨ What I Did and Why
* **Multi-Model Cross Validation:** Compared Logistic Regression, Random Forest, and SVC. Random Forest performed best — it handles non-linear feature interactions in clinical data better than linear models.
* **Deliberately Excluded PCA:** Kept all 12 original clinical features instead of reducing dimensions. In medical data, feature interpretability matters — a doctor needs to know which clinical variable is driving a prediction, not a latent component.
* **Stratified Train/Test Split:** Stratified on the death event label to preserve the roughly 2:1 survivor-to-death ratio in both sets.
* **Confusion Matrix Analysis:** Focused on false negatives specifically — missing a death event is a more serious error than a false alarm in a clinical setting.

## 🛠️ Tech Stack
* **Language:** Python 3.13
* **Data Analytics:** Pandas, NumPy
* **Data Visualization:** Seaborn, Matplotlib
* **Machine Learning:** Scikit-Learn (SVC, RandomForestClassifier, LogisticRegression, StandardScaler, cross_val_score)
* **Dataset:** Clinical records dataset (`clinical_records.csv`) — 299 patients, 12 clinical features (age, anaemia, creatinine phosphokinase, diabetes, ejection fraction, high blood pressure, platelets, serum creatinine, serum sodium, sex, smoking, follow-up time)

## 🚀 Setup
1. Clone the repo.
2. Install dependencies: `pip install pandas numpy matplotlib seaborn scikit-learn`
3. Run `main.ipynb` cell by cell.
4. Find predictions in `Predictions.csv`.

## 📊 Results
* **Best Model:** Random Forest Classifier
* **Cross-Validation:** Logistic Regression 83.7% · Random Forest 85.4% · SVC 80.8%
* **Train Accuracy:** 100% · **Test Accuracy:** 83.3%
* **Death Event Recall:** 63.2% (7 false negatives on test set)
* **Key Observation:** 100% train vs 83.3% test accuracy indicates the Random Forest is overfitting slightly. More importantly, the model misses 7 out of ~30 actual death events — in a real clinical setting, this recall would need to be significantly higher before the model could be trusted as a decision-support tool.

## ⚠️ Limitations
* 299 rows is a small dataset for medical prediction — results have high variance and won't generalize reliably.
* 63.2% death event recall is not production-ready for a clinical tool. Techniques like SMOTE or threshold tuning could improve this.
* No feature importance analysis — doesn't identify which clinical variables are most predictive.
