# customer-conversion-prediction
Predicting customer conversions using Random Forest and Artificial Neural Networks with Python, Scikit-learn, TensorFlow, and Keras.
# Customer Conversion Prediction Using Machine Learning and Deep Learning

## Author
Ernest Dela Cruz

## Course
CISB 60 – Machine Learning and Deep Learning, Fall 2026

## Project Overview

This project explores how machine learning and deep learning can help businesses predict customer conversions. The objective is to determine whether a customer will subscribe to a bank's term deposit based on customer information and marketing campaign history.

## Dataset

The Bank Marketing dataset was obtained from the UCI Machine Learning Repository.

- Records: 45,211
- Columns: 17
- Target variable: y
- Classification type: Binary classification

Dataset: https://archive.ics.uci.edu/dataset/222/bank+marketing

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow
- Keras
- Jupyter Notebook

## Methodology

1. Exploratory data analysis
2. Data cleaning and preprocessing
3. Random Forest classification
4. Artificial Neural Network development
5. Hyperparameter tuning using GridSearchCV
6. Model evaluation and comparison

## Results

| Metric | Random Forest | Neural Network | Tuned Random Forest |
|---|---:|---:|---:|
| Accuracy | 89.68% | 89.34% | 89.68% |
| Precision | 65.66% | 58.25% | 65.66% |
| Recall | 24.59% | 31.15% | 24.59% |
| F1-Score | 0.3578 | 0.4059 | 0.3578 |
| ROC AUC | 0.7781 | 0.7760 | 0.7781 |

## Hyperparameter Tuning

GridSearchCV evaluated eight parameter combinations using three-fold cross-validation.

The best Random Forest parameters were:

- n_estimators = 100
- max_depth = None
- min_samples_leaf = 1

These settings matched the baseline model, resulting in identical evaluation metrics.

## Key Findings

- Only 11.70% of customers subscribed to a term deposit.
- Account balance, age, and contact day were the most important Random Forest features.
- The Random Forest achieved higher precision.
- The neural network achieved higher recall and F1-score.
- The neural network showed signs of overfitting after approximately five epochs.

## Business Applications

Businesses could use predictive models to prioritize potential customers, improve marketing strategies, and allocate advertising and outreach resources more efficiently.

## How to Run

1. Download the repository.
2. Install Python 3.11 and the required libraries.
3. Keep bank-full.csv in the same directory as the notebook.
4. Open the notebook in Jupyter.
5. Run all cells in order.

## References

Moro, S., Rita, P., & Cortez, P. (2014). Bank Marketing. UCI Machine Learning Repository.

https://doi.org/10.24432/C5K306

## Acknowledgments

The project follows the CISB 60 course template. ChatGPT assisted with coding, troubleshooting, and documentation.
