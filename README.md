# Titanic Survival Prediction

This repository contains a portfolio-ready notebook project based on the Kaggle competition [Titanic - Machine Learning from Disaster](https://www.kaggle.com/competitions/titanic).

The goal of the project is to predict passenger survival using exploratory data analysis, feature engineering, and a comparison of several classical machine learning models.

## Project Overview

The notebook follows a compact end-to-end workflow:

- inspect the training data
- explore patterns related to survival
- engineer more useful features from raw passenger data
- build a shared preprocessing pipeline
- tune multiple models with cross-validation
- generate submission files for leaderboard comparison

## Main File

- `Titanic_Survival_Prediction.ipynb` - the main notebook with analysis, model training, outputs, and written commentary

## Features Used

In addition to the original Titanic columns, the notebook creates several engineered features, including:

- `Family_Size`
- `Family_Size_Group`
- `Age_Group`
- `Fare_Group`
- `Title`
- `Name_Length`
- `Name_Size_Group`
- `Ticket_Number_Counts`
- `Cabin_Assigned`

## Models Compared

The project compares several models under the same preprocessing setup:

- Random Forest
- Decision Tree
- K-Nearest Neighbors
- Support Vector Classifier
- Logistic Regression
- Gaussian Naive Bayes
- XGBoost
- AdaBoost
- Extra Trees
- Gradient Boosting
- Voting Classifiers

## Results

The notebook includes both cross-validation results and saved Kaggle submission outputs.

Public leaderboard scores from the saved submissions:

| Submission | Model | Public Score |
| --- | --- | --- |
| submission 1 | Random Forest | 0.76555 |
| submission 2 | Decision Tree | 0.78229 |
| submission 3 | KNN | 0.75598 |
| submission 4 | SVC | 0.76794 |
| submission 5 | Logistic Regression | 0.76555 |
| submission 6 | Gaussian Naive Bayes | 0.72488 |
| submission 7 | XGBoost | 0.75358 |
| submission 8 | AdaBoost | 0.77033 |
| submission 9 | Extra Trees | 0.77511 |
| submission 10 | Gradient Boosting | 0.76315 |
| submission 11 | Voting Classifier 1 | 0.76555 |
| submission 12 | Voting Classifier 2 | 0.76794 |

Best public leaderboard score in this project: `0.78229` from the Decision Tree submission.

## Repository Structure

- `Titanic_Survival_Prediction.ipynb` - main project notebook
- `requirements.txt` - Python dependencies
- `data/` - local folder for Kaggle dataset files (`train.csv` and `test.csv`)
- `submissions/` - generated submission files created by the notebook

## How to Run

1. Create and activate a Python environment.
2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Download the competition data from Kaggle:

[Titanic competition data](https://www.kaggle.com/competitions/titanic/data)

4. From the Kaggle data page, download at least:

- `train.csv`
- `test.csv`

5. Create a local `data/` folder in the project root and place both files there:

```text
data/
  train.csv
  test.csv
```

6. Open `Titanic_Survival_Prediction.ipynb` in Jupyter Notebook, JupyterLab, or VS Code.
7. Run the notebook from top to bottom.

The notebook is set up to read the dataset from the local `data/` folder.

## Notes

- This project is intended as a concise portfolio example rather than a production ML package.
- The notebook has been cleaned up for presentation and includes markdown explanations alongside outputs.
- Dataset files and generated submissions are ignored in Git and are not intended to be committed to the repository.
