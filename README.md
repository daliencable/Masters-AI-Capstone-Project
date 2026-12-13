# Predicting Diabetes with Social Determinants of Health

DSCI 598 Capstone, Maryville University

This project examines whether adding social determinants of health (SDoH), such as income, education, food security and access to care, improves the prediction of diabetes beyond clinical measures alone. It uses NHANES data (2013 to 2018) and compares four model types (logistic regression, decision tree, random forest and neural network), each built on clinical features only and on clinical + SDoH features.

## Start here

[05 Summary Report](05_Summary_Report.ipynb) describes the work, the results and the challenges, and links to the other notebooks.

## Contents

- `01_EDA_Available_Data.ipynb`: which NHANES files and variables were available.
- `02_EDA_Detailed_Data_Exploration.ipynb`: cleaning, building the label and the datasets.
- `03_EDA_Risk_and_Bias_Analysis.ipynb`: diabetes rates across social factors and groups.
- `04_Models_and_Evaluation.ipynb`: model building, selection and evaluation, the cutoff and the undiagnosed example.
- `05_Summary_Report.ipynb`: the summary report.
- `data/`: the NHANES files and the datasets built from them.

## Data

NHANES (National Health and Nutrition Examination Survey), 2013 to 2018 cycles pooled. The label is whether a person has been informed of a diabetes diagnosis (positive or negative). People with an HbA1c of 6.5 or higher who were not informed of a diagnosis are treated as undiagnosed, kept out of training and testing, and used for an example at the end.

The NHANES public-use files are published by the National Center for Health Statistics (CDC) and are used here for statistical analysis only, under the NCHS Data User Agreement (https://www.cdc.gov/nchs/data_access/restrictions.htm). No attempt was made to identify any participant.

## How to run

The notebooks run in order, 01 to 04. They need Python 3 with Jupyter, pandas, numpy, matplotlib and scikit-learn.

## Main result

The clinical neural network at a cutoff of 0.20 is the recommended model. It found approx 7 in 10 people with diabetes in the test group, however approx 2 in 3 of the people it flagged did not have diabetes. Adding the SDoH features made little difference to performance.
