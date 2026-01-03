# ML ASSIGNMENT- CLASSIFICATION

OBJECTIVE:
To demonstrates the application of supervised machine learning classification
techniques on a real-world medical dataset

- Apply classification algorithms on Breast Cancer dataset
- Preprocess and scale data for better performance
- Compare different classifiers and identify the best model

Technologies Used:
- Python
- Jupyter Notebook
- Pandas
- Numpy
- scikit-learn
- matplotlib / seaborn (for visualization)

Dataset:
- Source: sklearn.datasets.load_breast_cancer
- Samples: 569
- Features: 30 numerical features
- Target Classes:
   0 → Malignant
   1 → Benign

Data Preprocessing:
- Checked for missing values (none found)
- Split dataset into training and testing sets
- Applied StandardScaler for feature scaling

Algorithms Implemented
1. Logistic Regression
2. Decision Tree (with max_depth and min_samples_leaf = 20)
3. Random Forest Classifier
4. Support Vector Machine (RBF Kernel)
6. k-Nearest Neighbors

Model Evaluation:
Models were evaluated using accuracy score and classification report

Results:
Best Performing Model: Support Vector Machine (RBF Kernel)
Lowest Performing Model: k-Nearest Neighbors

Conclusion:
SVM and Random Forest provided the highest accuracy, proving effective for medical
classification tasks.
