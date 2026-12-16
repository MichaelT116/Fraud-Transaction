# Fraud Transaction Detection

## Project Overview
- This project uses exploratory data analysis and machine learning to identify potentially fraudulent financial transactions.

- The objective is to analyze transaction patterns, investigate factors associated with fraudulent activity, and develop classification models that distinguish fraudulent transactions from legitimate ones. 

- Because fraudulent transactions represent a very small proportion of the dataset, this project addresses a highly imbalanced binary classification problem.

## Dataset
- The project consists of two CSV files containing financial transaction records:
    - `fraudTrain.csv`: 1,296,675 transactions
    - `fraudTest.csv`: 555,719 transactions
- The training dataset contains 7,506 fraudulent transactions, representing roughly 0.58% of its records.
- The dataset includes transaction amounts, timestamps, merchant categories, geographic information, customer attributes, and a binary fraud indicator (`is_fraud`).
- Data availability: The original CSV files are stored locally and excluded from this repository because they exceed GitHub's individual file-size limit.
- Evaluation note: The notebook loads `fraudTrain.csv` and creates a stratified 80/20 training and testing split for model evaluation. The file `fraudTest.csv` is not used in the notebook's current model evaluation.

## Exploratory Data Analysis
- The analysis examines transaction characteristics and patterns associated with fraudulent activity, such as:
    - Transaction amount distributions
    - Fraud activity by transaction hour and day of the week
    - Fraud rates across merchant categories
    - Geographic patterns across states and cities
    - Relationships between numerical variables and fraud activity
    - Customer age and transaction characteristics

- The notebook examines the difference between fraudulent and legitimate transaction frequencies.

## Data Preparation and Feature Engineering
- The preprocessing workflow is as follows:
    - Converting transaction timestamps into datetime values
    - Extracting transaction hour and day of the week
    - Applying a logarithmic transformation to transaction amounts
    - Deriving customer age and transaction year
    - Encoding categorical variables using binary and one-hot encoding
    - Preparing training and testing datasets using stratified sampling
    - Scaling selected numerical features

## Machine Learning Models
- Five classification approaches were created and compared:
    1. Logistic Regression
    2. Weighted Logistic Regression
    3. Decision Tree 
    4. Random Forest 
    5. Gradient Boosting

- Model performance was evaluated using precision, recall, F1-score, and ROC-AUC.
- Due to the highly imbalanced target variable, attention was focused on identifying fraudulent transactions while limiting false positive predictions.
- Random Forest achieved the strongest overall F1-score among the evaluated models.

## Conclusion
- The project demonstrates the use of exploratory data analysis, feature engineering, and supervised machine learning on a highly imbalanced dataset. 
- Among the five evaluated models, Random Forest provided the strongest balance between precision and recall, resulting in the highest F1-score.
- The analysis highlights the importance of evaluating multiple metrics rather than relying on accuracy alone when working with imbalanced datasets.

## Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Category Encoders
- Jupyter Notebook