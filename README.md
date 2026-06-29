# 🧹 Netflix Dataset Cleaning using Python

## 📌 Project Overview

This project focuses on cleaning the Netflix Titles dataset using Python and Pandas. The objective is to prepare the raw dataset for Exploratory Data Analysis (EDA), visualization, and machine learning by improving data quality and consistency.

---

## 📂 Dataset

- **Dataset:** Netflix Titles Dataset
- **Format:** CSV
- **Source:** Kaggle

---

## 🛠️ Tools & Libraries Used

- Python 3
- Pandas
- NumPy
- Jupyter Notebook

---

# Data Cleaning Process

## Step 1: Import Required Libraries

Imported the necessary Python libraries.

```python
import pandas as pd
import numpy as np
```

---

## Step 2: Load the Dataset

Read the CSV file into a Pandas DataFrame.

```python
df = pd.read_csv("netflix_titles.csv")
```

---

## Step 3: Explore the Dataset

Checked the structure and basic information.

```python
df.head()
df.info()
df.describe()
```

Purpose:
- Understand the dataset
- Identify missing values
- Check data types
- View the number of records and columns

---

## Step 4: Identify Missing Values

Checked for null values in every column.

```python
df.isnull().sum()
```

Purpose:
- Find incomplete records
- Decide whether to fill or remove missing values

---

## Step 5: Handle Missing Values

Filled missing text values with **"Unknown"**.

Example:

```python
df.fillna("Unknown", inplace=True)
```

Purpose:
- Remove null values
- Make the dataset complete

---

## Step 6: Remove Duplicate Rows

Checked and removed duplicate records.

```python
df.duplicated().sum()

df.drop_duplicates(inplace=True)
```

Purpose:
- Eliminate repeated records
- Improve data quality

---

## Step 7: Standardize Text Values

Removed unnecessary spaces and standardized text formatting.

Example:

```python
df["country"] = df["country"].str.strip()
df["type"] = df["type"].str.title()
```

Purpose:
- Ensure consistency
- Prevent duplicate categories caused by spacing or capitalization

---

## Step 8: Convert Date Format

Converted the **date_added** column into datetime format.

```python
df["date_added"] = pd.to_datetime(df["date_added"])
```

Then formatted it as:

```python
df["date_added"] = df["date_added"].dt.strftime("%d-%m-%Y")
```

Purpose:
- Standardize dates
- Make date analysis easier

---

## Step 9: Rename Column Headers

Converted all column names into lowercase and replaced spaces with underscores.

Example:

```python
df.columns = df.columns.str.lower().str.replace(" ", "_")
```

Result:

Before

```
Show ID
Release Year
Date Added
```

After

```
show_id
release_year
date_added
```

Purpose:
- Improve readability
- Follow Python naming conventions

---

## Step 10: Check and Fix Data Types

Verified the datatype of every column.

```python
df.dtypes
```

Converted numeric columns where necessary.

Example:

```python
df["release_year"] = df["release_year"].astype(int)
```

Purpose:
- Ensure correct data types
- Improve performance during analysis

---

## Step 11: Verify the Cleaned Dataset

Performed final validation.

```python
df.info()
df.isnull().sum()
df.duplicated().sum()
```

Checklist:

- No missing values
- No duplicate rows
- Standardized text values
- Consistent date format
- Proper column names
- Correct data types

---

## Step 12: Save the Cleaned Dataset

Exported the cleaned dataset.

```python
df.to_csv("netflix_titles_cleaned.csv", index=False)
```

---

# Final Output

✔ Clean dataset

✔ No missing values

✔ No duplicate records

✔ Standardized text

✔ Consistent date format

✔ Clean column names

✔ Correct data types

---

# Project Workflow

```
Raw Dataset
      │
      ▼
Load Dataset
      │
      ▼
Explore Data
      │
      ▼
Check Missing Values
      │
      ▼
Handle Missing Values
      │
      ▼
Remove Duplicates
      │
      ▼
Standardize Text
      │
      ▼
Convert Date Format
      │
      ▼
Rename Columns
      │
      ▼
Fix Data Types
      │
      ▼
Validate Dataset
      │
      ▼
Export Clean Dataset
```

---

## Learning Outcomes

Through this project, I learned how to:

- Import and inspect datasets
- Identify and handle missing values
- Remove duplicate records
- Standardize categorical text
- Convert date formats
- Rename columns for better readability
- Fix incorrect data types
- Prepare data for analysis and visualization

---

## Author

**Jeevan Naidu**

Aspiring Data Analyst | Python | SQL | Excel | Power BI | Data Visualization

⭐ If you found this project useful, consider giving it a star!
