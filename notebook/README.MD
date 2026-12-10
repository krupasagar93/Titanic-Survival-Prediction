
# Titanic Survival Prediction | Machine Learning Project

## Project Overview
This project predicts whether a passenger survived the Titanic disaster using machine learning classification algorithms. It uses passenger information such as age, gender, passenger class, fare, family size, and cabin availability.

## Objectives
- Analyze passenger data and survival patterns.
- Handle missing values and perform data cleaning.
- Create meaningful features to improve prediction.
- Train and compare multiple machine learning models.
- Evaluate model performance using classification metrics.
- Generate predictions for unseen passenger data.

## Dataset
**Source:** [Kaggle Titanic Competition](https://www.kaggle.com/competitions/titanic/data)

- Training data: 891 records
- Test data: 418 records
- Target variable: `Survived`
  - 0 = Did not survive
  - 1 = Survived

## Technologies Used
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow
1. Data collection and loading
2. Exploratory Data Analysis (EDA)
3. Missing value treatment
4. Feature engineering
5. Categorical encoding and preprocessing
6. Model training
7. Model evaluation
8. Model comparison
9. Final prediction and Kaggle submission

## Feature Engineering
Created additional features:
- Title extracted from passenger name
- FamilySize = SibSp + Parch + 1
- IsAlone = whether the passenger travelled alone
- HasCabin = whether cabin information was available

## Machine Learning Models
1. Logistic Regression
2. Random Forest Classifier

## Model Performance

| Metric | Logistic Regression | Random Forest |
|---|---:|---:|
| Accuracy | [Add value] | [Add value] |
| Precision | [Add value] | [Add value] |
| Recall | [Add value] | [Add value] |
| F1-score | [Add value] | [Add value] |
| 5-fold CV accuracy | [Add value] | [Add value] |

*Values should come from your actual validation and cross-validation results.*

## Evaluation
- Confusion matrix
- Accuracy
- Precision
- Recall
- F1-score
- 5-fold stratified cross-validation

## Results
The models were compared using validation metrics and cross-validation. The best-performing model was selected to generate survival predictions for the 418 unseen test records.

**Best Model:** [Add model name]

**Validation Accuracy:** [Add actual percentage]

**Kaggle Score:** [Add only after submitting, if available]

## Project Structure
```text
Titanic-Survival-Prediction/
├── data/
│   ├── train.csv
│   └── test.csv
├── notebook/
│   └── Titanic.ipynb
├── README.md
└── requirements.txt
```

## How to Run
1. Clone this repository.
2. Install the required dependencies:
   `pip install -r requirements.txt`
3. Download the Titanic dataset from Kaggle.
4. Place the CSV files inside the `data` folder.
5. Open `notebook/Titanic.ipynb`.
6. Run all notebook cells.

## Future Improvements
- Hyperparameter tuning
- Advanced ensemble methods
- Improved feature selection
- Model deployment using Flask

## Author
Data Science | Machine Learning | Python

