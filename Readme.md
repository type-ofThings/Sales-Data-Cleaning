📊 Sales Data Cleaning Project
🔹 Project Overview

This project focuses on cleaning and preparing raw sales transaction data for analysis.
The goal is to transform messy retail data into a clean, structured, and analytics-ready dataset using Python and Pandas.

🔹 Tools & Technologies

Python
Pandas
NumPy
Jupyter Notebook (VS Code)
Virtual Environment


🔹 Project Structure
<!-- sales-data-cleaning/
│
├── data/
│   ├── raw/
│   │   └── sales_raw.csv
│   └── processed/
│       └── sales_cleaned.csv
│
├── notebooks/
│   └── sales_data_cleaning.ipynb
│
├── README.md
└── requirements.txt -->

🔹 Data Cleaning Steps Performed

Removed missing values

Removed duplicate records

Filtered invalid quantities (Quantity ≤ 0)

Removed invalid prices (UnitPrice ≤ 0)

Handled cancelled invoices

Converted InvoiceDate to datetime format

Removed non-product stock codes (POST, BANK CHARGES, etc.)

Standardized text fields

Created derived columns:

TotalAmount = Quantity × UnitPrice

Year from InvoiceDate

🔹 Key Features

Business-aware data cleaning

Revenue calculation

Time-based feature extraction

Analytics-ready output dataset

🔹 Output

Cleaned dataset saved as:

data/processed/sales_cleaned.csv

🔹 How to Run

Create and activate a virtual environment

Install dependencies:

pip install -r requirements.txt


Open the notebook:

notebooks/sales_data_cleaning.ipynb

🔹 Future Improvements

Monthly and country-wise sales analysis

Customer segmentation

Dashboard creation

Data warehouse loading

🔹 Author

Kunal Sharma