# Titanic Survival Prediction

## Project Overview
Developed a Machine Learning classification model to predict whether a passenger survived the Titanic disaster using passenger information such as age, gender, passenger class, fare, and family details.

## Dataset Information
- Training Records: 891
- Features Used: 11
- Target Variable: Survived
- Survival Classes:
  - 0 = Not Survived
  - 1 = Survived

### Target Distribution

| Category | Passengers | Percentage |
|---|---:|---:|
| Not Survived (0) | 549 | 61.62% |
| Survived (1) | 342 | 38.38% |
| Total | 891 | 100% |

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Data Preprocessing
- Identified and analyzed missing values.
- Handled missing numerical values using Median Imputation.
- Handled missing categorical values using Most Frequent Imputation.
- Applied StandardScaler to numerical features.
- Applied OneHotEncoder to categorical features.
- Used ColumnTransformer and Pipeline for preprocessing.

### Missing Values Analysis

| Feature | Missing Values |
|---|---:|
| Age | 177 |
| Cabin | 687 |
| Embarked | 2 |

## Feature Engineering
Created additional features to improve model performance:

- Title: Extracted passenger titles from names.
- FamilySize: Combined siblings, spouses, parents, and children.
- IsAlone: Identified passengers travelling alone.
- HasCabin: Identified passengers with cabin information.

### Selected Features (11)
1. Pclass
2. Sex
3. Age
4. Fare
5. SibSp
6. Parch
7. FamilySize
8. IsAlone
9. HasCabin
10. Embarked
11. Title

## Model Development

Developed and compared two classification algorithms:

1. Logistic Regression
2. Random Forest Classifier

### Model Configuration

**Logistic Regression**
- Maximum Iterations: 1000

**Random Forest**
- Number of Estimators: 300
- Maximum Depth: 8
- Random State: 42

## Train-Test Split
- Training Records: 712
- Validation Records: 179
- Validation Size: 20%
- Random State: 42
- Stratified Sampling: Enabled

## Model Performance

Evaluated both models using Accuracy, Precision, Recall, and F1 Score.

| Evaluation Metric | Logistic Regression | Random Forest |
|---|---:|---:|
| Accuracy | 83.24% | 81.01% |
| Precision | 0.800 | 0.787 |
| Recall | 0.754 | 0.696 |
| F1 Score | 0.776 | 0.738 |

### 5-Fold Cross-Validation

| Model | Mean CV Accuracy |
|---|---:|
| Logistic Regression | 82.83% |
| Random Forest | 83.28% |

## Final Model Selection

**Selected Model: Random Forest Classifier**

Random Forest was selected based on its higher mean 5-fold cross-validation accuracy.

- Cross-validation Accuracy: 83.28%
- Logistic Regression Cross-validation Accuracy: 82.83%

The final selected pipeline was retrained using all 891 labelled training records and used to generate predictions for the separate test dataset.

## Project Workflow
1. Data Collection and Loading
2. Exploratory Data Analysis
3. Missing Value Analysis
4. Data Preprocessing
5. Feature Engineering
6. Model Training
7. Model Evaluation
8. Cross-Validation
9. Final Model Selection
10. Test Dataset Prediction

## Project Structure

```text
Titanic-Survival-Prediction/
│
├── data/
│   ├── train.csv
│   └── test.csv
│
├── Titanic-Survival-Prediction.ipynb
│
├── README.md
│
└── requirements.txt
```

## Key Skills Demonstrated
- Exploratory Data Analysis (EDA)
- Data Cleaning
- Missing Value Treatment
- Feature Engineering
- Data Preprocessing
- Classification Algorithms
- Model Evaluation
- Cross-Validation
- Scikit-learn Pipelines

## Conclusion

Built an end-to-end Titanic survival classification workflow, compared Logistic Regression and Random Forest models, and selected Random Forest based on cross-validation performance of 83.28%.
