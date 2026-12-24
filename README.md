# NGO-contact-search
Python and Pandas-based project for managing NGO donation records and identifying missing contact information..

## Project Overview

The project uses a CSV dataset containing 10,000 fictional NGO records, including donor names, addresses, contact numbers, donation types, pick-up incharges and donation amounts.

Python and Pandas are used to import, inspect and process the dataset.

## Features

- Importing CSV files into Pandas DataFrames.
- Inspecting and organising structured NGO records.
- Checking whether specified contact numbers exist in the dataset.
- Identifying and listing contact numbers that are missing from the records.

## Concepts and Technologies Used

**Programming Language:** Python

**Library:** Pandas

**Python Concepts:**
- Functions
- For loops and nested iteration
- Conditional statements (`if-else`)
- `break` statements
- `for-else` loop structure
- Lists and list manipulation

## Dataset

- File: `NGO_Duummy_Data.csv`
- Records: 10,000
- Format: CSV

The dataset contains entirely synthetic records created for educational and demonstration purposes. No actual NGO or personal records are included.

## How to Run

1. Clone or download this repository.
2. Ensure Python is installed.
3. Install the required library:

   ```bash
   pip install pandas
   ```

4. Keep the Python script and CSV dataset in the same directory.
5. Run the Python script:

   ```bash
   python ngo_data_management.py
   ```

## Purpose

This project demonstrates the application of Python programming fundamentals and Pandas for basic administrative data handling and record verification.
