# Pandas Practice - Titanic Dataset Analysis

This repository contains Pandas practice notebooks demonstrating essential data manipulation and analysis techniques using the Titanic dataset.

## Contents
- **practice2.ipynb** - Data cleaning and handling missing values

## practice2.ipynb Overview

This notebook demonstrates key data manipulation operations:

### Topics Covered

1. **Data Loading & Exploration**
   - Loading the Titanic dataset using Seaborn
   - Viewing and selecting specific columns
   - Basic data inspection

2. **Data Filtering**
   - Filtering rows by single conditions (e.g., female passengers)
   - Filtering rows by multiple conditions (e.g., first-class females)
   - Filtering by numeric values (e.g., age > 30)

3. **Data Cleaning**
   - Dropping specific columns (single and multiple)
   - Removing rows with missing values using `dropna()`
   - Identifying missing values with `isna().sum()`

4. **Handling Missing Values**
   - Filling missing age values with the mean
   - Filling missing embarked values with the mode (most frequent value)

## Requirements

- Python 3.x
- pandas
- seaborn

## Installation

```bash
pip install pandas seaborn
```

## Usage

Open the notebooks in Jupyter Notebook or JupyterLab:

```bash
jupyter notebook practice2.ipynb
```

## Learning Outcomes

After working through this notebook, you'll understand:
- How to load and explore data in Pandas
- How to filter and select data using boolean indexing
- How to clean data by removing and handling missing values
- How to impute missing values using statistical measures (mean, mode)

## Dataset

The Titanic dataset includes passenger information such as:
- Survival status
- Passenger class
- Age
- Sex
- Embarkation port
- And other features

---
*Muhammad Abdullah*
