# bank_customer_churn_prediction
Bank Customer Churn Prediction using Logistic Regression

## About the project

I worked on this project to predict whether a bank customer is likely to leave the bank. I used Logistic Regression for the prediction.

## Dataset

The dataset contains 10,000 customer records. It includes details such as credit score, country, gender, age, account balance, number of products and whether the customer is active.

The "churn" column is the target:
- "0" – Customer did not leave
- "1" – Customer left

## What I did

- Loaded the dataset and checked the data.
- Checked for missing values and duplicate records.
- Used charts to understand the churn distribution and explore the data.
- Checked numerical columns for outliers.
- Removed the customer ID column because it is not useful for prediction.
- Converted the gender and country columns into numerical form.
- Split the data into training and testing sets while keeping the churn ratio similar.
- Scaled the features using StandardScaler.
- Trained a Logistic Regression model.
- Checked the model using accuracy, precision, recall, F1-score and the confusion matrix.

## Tools used

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- Jupyter Notebook

## How to run

1. Download or clone this repository.
2. Install the required libraries:

   pip install -r requirements.txt

3. Open Jupyter Notebook:

   jupyter notebook

4. Open "Bank_Customer_Churn_Prediction.ipynb" and run the cells in order.
