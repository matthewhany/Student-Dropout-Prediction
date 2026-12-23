# Student Dropout Prediction

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-orange)
![Data Mining](https://img.shields.io/badge/Data%20Mining-blue)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter)

## Project Overview

An educational data mining project designed to identify students at risk of withdrawal using their activity during the first 28 days of a course.

The project aims to support early intervention and help educational institutions identify students who may need additional academic support.

## Project Objectives

- Predict student withdrawal using early activity data.
- Identify patterns in student engagement.
- Prevent data leakage from future information.
- Compare different machine learning algorithms.
- Support data-driven educational decisions.

## Dataset

This project uses the Open University Learning Analytics Dataset (OULAD).

The original dataset contains student registration, academic information, and virtual learning environment interactions.

[Download the OULAD Dataset](https://archive.ics.uci.edu/dataset/349/open+university+learning+analytics+dataset)

Only information available during days 0–27 is used for predictive features.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Mlxtend
- Jupyter Notebook

## Project Methodology

1. Data Understanding
2. Data Cleaning and Preprocessing
3. Data Integration
4. Data Warehouse and Star Schema
5. OLAP Operations
6. Attribute-Oriented Induction (AOI)
7. Association Rule Mining using FP-Growth
8. Feature Selection and Scaling
9. Principal Component Analysis (PCA)
10. Machine Learning Classification
11. Model Evaluation

## Machine Learning Models

- Majority Class Baseline
- Decision Tree
- Naive Bayes
- K-Nearest Neighbors (KNN)

Model selection was performed using stratified 5-fold cross-validation with F1-score as the selection metric.

## Model Performance

| Model | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Majority Baseline | 82.34% | 0.00% | 0.00% | 0.00% | 0.500 |
| Decision Tree | 51.15% | 21.62% | 67.25% | 32.72% | 0.606 |
| Naive Bayes | 44.91% | 19.82% | 69.60% | 30.86% | 0.567 |
| KNN | 79.71% | 23.22% | 6.46% | 10.11% | 0.545 |

### Selected Model: Decision Tree

The Decision Tree achieved the highest cross-validation F1-score among the evaluated models.

- Correctly identified withdrawals: 885
- Missed withdrawals: 431
- False positive predictions: 3,209
- Withdrawal recall: 67.25%

Although the majority baseline achieved higher accuracy, it failed to identify any withdrawn students.

## Results and Visualizations

### Data Warehouse Star Schema

![Star Schema](Results/01_star.png)

### Association Rule Mining

![Association Rules](Results/02_rules.png)

### Principal Component Analysis

![PCA](Results/03_pca.png)

Four principal components retained approximately 94.93% of the training variance.

### Classification Results

![Classification Results](Results/04_counts.png)

### ROC Curve

![ROC Curve](Results/05_roc.png)

## Project Structure

    Student-Dropout-Prediction/
    ├── Results/
    │   ├── Visualizations
    │   └── CSV Results
    ├── OULAD_Reviewed.ipynb
    ├── OULAD_Final_Report.pdf
    ├── requirements.txt
    └── README.md

## Installation and Usage

Clone the repository:

    git clone https://github.com/matthewhany/Student-Dropout-Prediction.git

Navigate to the project directory:

    cd Student-Dropout-Prediction

Install the required dependencies:

    pip install -r requirements.txt

Download the original OULAD dataset ZIP file and place it alongside the notebook.

Open OULAD_Reviewed.ipynb in Jupyter Notebook or Google Colab and run all cells.

## Project Report

[View the Full Project Report](OULAD_Final_Report.pdf)

[View the Jupyter Notebook](OULAD_Reviewed.ipynb)

[View Classification Results](Results/classification_results.csv)

## Limitations and Future Work

- Improve model precision and reduce false alerts.
- Explore additional early behavioral features.
- Evaluate more advanced classification algorithms.
- Validate performance on future academic cohorts.

The current model is an academic prototype and should not be used for automatic intervention without further validation.

## Academic Project

Course: DSC4101 — Data Mining

Domain: Educational Data Mining and Machine Learning
