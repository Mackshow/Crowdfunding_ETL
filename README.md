# Crowdfunding ETL

A Python and SQL coursework project that converts crowdfunding spreadsheets into four related tables for analysis. The notebook uses pandas to clean the data and export CSVs, and the SQL schema defines how the tables fit together.

## What the pipeline does

1. Reads campaign and contact data from Excel workbooks.
2. Splits combined category labels into category and subcategory tables, then joins their IDs back into the campaign data.
3. Converts campaign dates and funding amounts to useful data types and parses structured contact records.
4. Exports campaign, category, subcategory, and contact tables as CSVs for loading into a relational database.

## Start here

- `ETL_Mini_Project_MMoore.ipynb`: completed Jupyter notebook with the transformation steps.
- [SQL schema](Crowdfunding_db_schema.sql): table definitions and keys.
- [Database diagram](Crowdfunding%20Quick%20DB.png): visual overview of the table relationships.

## Run locally

Open the completed notebook in Jupyter from the repository root. Use a Python environment with pandas and openpyxl, and ensure the input workbooks are in `Resources/` before running the cells. Create the tables from the SQL schema before importing the outputs, loading the lookup and contact tables before the campaign table. Use synthetic or redacted contact data for any public demo.
