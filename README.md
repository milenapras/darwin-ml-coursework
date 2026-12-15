
# Machine Learning for Alzheimer's Disease Classification

**A machine learning project based on the DARWIN handwriting dataset.**

This project explores the use of machine learning algorithms to distinguish between participants with Alzheimer's disease and a healthy control group using digital handwriting features.

## Project Overview

The study is based on the **DARWIN dataset**, which contains handwriting-related measurements collected from 174 participants.

- **174 observations**
- **450 numerical features**
- **2 classes:** Alzheimer's disease group (P) and healthy control group (H)

The task is formulated as a binary classification problem.

## Objectives

- Explore and analyze the DARWIN dataset.
- Perform data preprocessing and exploratory data analysis.
- Investigate correlations and multicollinearity between features.
- Build and compare machine learning classification models.
- Evaluate model performance using cross-validation and classification metrics.
- Analyze feature importance and classification errors.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Jupyter Notebook

## Machine Learning Models

| Model | Description |
|---|---|
| Logistic Regression | Linear classification model |
| Support Vector Machine (SVM) | Classification using separating hyperplanes |
| Random Forest | Ensemble of decision trees |

A Dummy Classifier was also used as a baseline.

## Model Evaluation

The models were evaluated using stratified and repeated stratified cross-validation.

The main evaluation metrics included:

- Accuracy
- Balanced Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC

### Results

Random Forest achieved the best average performance in repeated stratified cross-validation:

| Metric | Score |
|---|---:|
| Accuracy | 0.890 |
| Balanced Accuracy | 0.889 |
| F1-score | 0.889 |
| ROC-AUC | 0.962 |

Additional nested cross-validation was performed to obtain a more robust estimate of model performance.

## How to Run

1. Clone the repository:

```bash
git clone <repository-url>
cd darwin-ml-coursework
```

2. Install the required libraries:

```bash
pip install pandas numpy scikit-learn matplotlib ucimlrepo jupyter
```

3. Start Jupyter Notebook:

```bash
jupyter notebook
```

4. Open the notebook and run the cells.

The dataset is retrieved from the [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/732/darwin).

## Limitations

The dataset contains a relatively small number of observations compared with the number of input features. Therefore, the risk of overfitting must be considered.

The results represent research-based classification performance and should not be interpreted as a medical diagnosis. Further validation on independent datasets is required.

## Author

**Milena Prasolova**

Applied Informatics Student  
Kuban State University

*Academic machine learning project, 2026.*
