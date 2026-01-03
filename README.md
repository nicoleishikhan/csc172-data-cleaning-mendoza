# Data Cleaning with AI Support

## Student Information
- Name: Nicole Ishi Khan P. Mendoza
- Course Year: BSCS 4
- Date: 2026-01-04

## Dataset
- Source: (paste Kaggle/UCI link)
- Name: Titanic Dataset (train.csv)

## Issues found
- Missing values: Age, Cabin, Embarked
- Duplicates: checked and removed
- Inconsistencies: text formatting in Sex and Embarked
- Outliers: extreme Age values

## Cleaning steps
1. Missing values: Age (median), Embarked (mode), Cabin dropped
2. Duplicates: drop_duplicates()
3. Inconsistencies: standardized text (strip/lower/upper)
4. Outliers: removed using IQR method on Age

## AI prompts used
- Prompt 1: "Generate Pandas code to handle missing values, remove duplicates, standardize text columns, and remove outliers using the IQR method."
- Generated code:
```python
df["Age"] = df["Age"].fillna(df["Age"].median())
df = df.drop_duplicates()
Q1 = df["Age"].quantile(0.25)
Q3 = df["Age"].quantile(0.75)
IQR = Q3 - Q1

# csc172-data-cleaning-mendoza
CSC172 Assignment 0: Data cleaning using Pandas with AI-assisted code generation.
