# 24ADI003_24BAD020_EXP-05
SCENARIO 1 – K-NEAREST NEIGHBORS (KNN)
Problem Statement
Predict whether a tumor is benign or malignant based on medical measurements.
Dataset (Kaggle – Public)
Breast Cancer Dataset Dataset Link: https://www.kaggle.com/datasets/yasserh/breast-cancer-dataset.
Discription of the code:
In this experiment, the Breast Cancer dataset is loaded and inspected using Python libraries such as pandas and sklearn. The input features include radius, texture, perimeter, area, and smoothness, and the target variable is Diagnosis (Benign/Malignant). The target labels are encoded into numerical form. Since KNN is a distance-based algorithm, feature scaling is applied to normalize the data.
The dataset is split into training and testing sets, and a KNN classifier is trained. Different values of K are tested to observe performance changes. The model predicts diagnosis labels and is evaluated using accuracy, precision, recall, and F1-score. Misclassified cases are identified by comparing predictions with actual labels. Visualizations such as the confusion matrix, accuracy vs K plot, and decision boundary help analyze model performance and sensitivity to K.

SCENARIO 2 – DECISION TREE CLASSIFIER
Problem Statement
Predict whether a loan application should be approved or rejected.
Dataset (Public / Standard Dataset)
Loan Prediction Dataset Dataset Link: https://www.kaggle.com/datasets/ninzaami/loan-predication
Discription of the code:
In this experiment, the Loan Prediction dataset is loaded and preprocessed by handling missing values and encoding categorical variables into numerical form. The dataset is then split into training and testing sets. A Decision Tree classifier is trained to predict loan status based on applicant details.
The model’s performance is evaluated using accuracy, precision, recall, and F1-score. Tree depth is adjusted to study pruning and control overfitting. Feature importance is analyzed to identify the most influential factors in loan approval. Overfitting is detected by comparing training and testing accuracy, and shallow and deep trees are compared. Visualizations include the confusion matrix, tree structure plot, and feature importance plot.
