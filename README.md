
# FactoryGuard AI

## Intelligent Predictive Maintenance System

A Machine Learning Capstone Project focused on industrial
condition monitoring, machine failure detection, torque
prediction, and operating pattern discovery.

## Project Objectives

- Predict machine torque using Linear Regression.
- Detect machine failures using Logistic Regression.
- Improve failure classification using Decision Tree.
- Discover machine operating patterns using K-Means.
- Analyze operating conditions associated with machine failures.

## Dataset

AI4I 2020 Predictive Maintenance Dataset.

- Source: UCI Machine Learning Repository
- Records: 10,000
- Original Features and Labels: 14 columns
- Missing Values: 0
- Machine Failures: 339
- Normal Records: 9,661

Dataset Source:
https://archive.ics.uci.edu/dataset/601/ai4i+2020+predictive+maintenance+dataset

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Google Colab

## Machine Learning Models

### Linear Regression

- MSE: 23.9845
- RMSE: 4.8974 Nm
- R2 Score: 0.7566

### Logistic Regression

- Accuracy: 82.50%
- Precision: 14.21%
- Recall: 82.35%
- F1-Score: 24.24%

### Decision Tree

- Accuracy: 98.30%
- Precision: 77.42%
- Recall: 70.59%
- F1-Score: 73.85%

### K-Means Clustering

- Number of Clusters: 3
- Silhouette Score: 0.2622
- Inertia: 28305.6936

## Model Visualization

![Models Overview](results/combined_models.png)

## Industrial Insights

Cluster 0 showed the highest observed machine failure rate
of 5.24%, compared with 2.17% and 2.24% in the other clusters.

Decision Tree provided the best classification F1-score,
while Logistic Regression achieved higher failure recall.

## Project Structure

    ML-Capstone-Project/
    |-- data/
    |-- notebooks/
    |-- results/
    |-- models/
    |-- requirements.txt
    |-- README.md
    |-- project_report.pdf

## How to Run

1. Clone or download the repository.
2. Install the required libraries:

       pip install -r requirements.txt

3. Open notebooks/FactoryGuard_AI.ipynb using Google Colab.
4. Upload the ai4i2020.csv dataset when requested.
5. Run all notebook cells sequentially.

## Project Report

[View Full Project Report](project_report.pdf)

## Limitations

- Synthetic industrial dataset.
- Imbalanced machine failure classes.
- Nonlinear relationships limit Linear Regression performance.
- Clustering results show noticeable overlap.
- Failure detection does not establish future failure timing.
- Real-world deployment requires further validation.

## Future Work

- Advanced machine learning algorithms.
- Classification threshold optimization.
- Interactive industrial monitoring dashboard.
- Real-time sensor integration.
- Validation using real industrial data.

## Conclusion

FactoryGuard AI demonstrates the application of regression,
classification, and clustering to industrial condition
monitoring and data-driven maintenance planning.
