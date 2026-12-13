# Multi-Model Ensemble for Noisy Data Classification

## Project Overview
This project focuses on classifying noisy real-world data using multiple supervised machine learning algorithms and ensemble learning techniques.

The Titanic Survival dataset is used to predict whether passengers survived or not.

## Dataset
- Dataset: Titanic Survival Dataset
- Source: Public GitHub repository
- Total Records: 891
- Target Variable: Survived
- Dataset is loaded directly using Pandas without manual downloading.

## Data Preprocessing
The following preprocessing techniques are used:
- Median imputation for missing numerical values.
- Most frequent imputation for missing categorical values.
- IQR method for outlier handling.
- RobustScaler for numerical feature scaling.
- OneHotEncoder for categorical features.
- Removal of irrelevant features.

## Machine Learning Models
1. Decision Tree
2. Gaussian Naive Bayes
3. Support Vector Machine (SVM)
4. Bagging Ensemble

## Model Evaluation
Models are evaluated using:
- 5-Fold Cross-Validation
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

## Ensemble Learning
Bagging is implemented using 50 Decision Tree estimators to compare ensemble performance with individual models.

## Best Performing Model
SVM was selected based on its highest cross-validation accuracy and F1-score.

## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Files
- `Multi_Model_Ensemble_Noisy_Data_Classification.ipynb` — Complete Google Colab implementation with code, comments and visualizations.
- `Project_Report.pdf` — Project report containing methodology, model comparison and conclusion.

## Conclusion
This project demonstrates the importance of data preprocessing, model comparison and ensemble learning for noisy data classification. The experimental results show that ensemble learning does not always outperform individual machine learning models.

