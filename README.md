
# Task 9 – Exploratory Data Analysis (EDA)

## Project Overview
This project performs Exploratory Data Analysis (EDA) on the House Sales Dataset using Python. It focuses on understanding the dataset, handling missing values, correcting invalid data, and creating new useful features.

## Dataset
- Dataset Name: KC House Sales Dataset
- Total Records: 21,613
- Original Columns: 21
- Dataset File: kc_house_data (1).csv

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

## Steps Performed

### 1. Import Libraries
Imported Pandas, NumPy, Matplotlib, and Seaborn for data analysis and visualization.

### 2. Load Dataset
Loaded the KC House Sales dataset using Pandas.

### 3. Data Exploration
- Displayed the first five rows.
- Checked dataset information.
- Checked the number of rows and columns.
- Generated statistical summaries.

### 4. Missing Value Analysis
- Checked missing values in each column.
- Filled missing numerical values using the median.

### 5. Invalid Value Handling
- Identified zero values in bedrooms and bathrooms.
- Replaced invalid zero values with median values.

### 6. Date Conversion
Converted the date column into datetime format.

### 7. Feature Engineering
Created new columns:
- sale_year – Extracted the year from the sale date.
- house_age – Calculated the age of the house.
- renovation_age – Calculated the age since renovation.
- is_renovated – Identified whether the house was renovated.

### 8. Price Calculation
Created two new columns:
- price_per_sqft_living – Price per square foot of living area.
- price_per_sqft_lot – Price per square foot of lot area.

### 9. Duplicate Removal
Checked for duplicate records and removed duplicates.

## Final Results
- Original Records: 21,613
- Missing Values After Handling: 0
- Zero Bedrooms Handled: 13
- Zero Bathrooms Handled: 10
- Duplicate Records Found: 0
- Final Records: 21,613
- Final Columns: 27

## Conclusion
Successfully performed Exploratory Data Analysis on the KC House Sales dataset. Missing values and invalid values were handled, date conversion was performed, and new features were created to prepare the dataset for further analysis.
