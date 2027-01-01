# 200-Day AI Engineering Challenge

## About This Project
This repository documents my 200-day journey toward becoming an AI Engineer. I am developing practical skills in Python, data analysis, machine learning, deep learning, and AI agents through hands-on projects.

## Project 1: Python Automation & Data Analysis Toolkit

### Day 1 — Distance Converter
Built a Python function to convert distances from miles to kilometers.

### Day 2 — Python Testing
Practiced automated testing, debugging, and protecting original input lists from unintended changes.

### Day 3 — Distance Summary Analyzer
Created a Python notebook to analyze distances using functions, loops, accumulators, and dictionaries.

Features:
- Convert miles into kilometers
- Calculate total distance
- Calculate average distance
- Identify the longest distance
- Handle empty input lists

## My Goal
Build four significant AI engineering portfolio projects and develop the skills needed for an entry-level technology career.

## Day 4 — Data Cleaning

Built a Python function called clean_distances() to remove negative distance values while preserving the original dataset.

Features:
- Remove negative distances.
- Keep zero and positive numbers.
- Use for loops and conditional statements.
- Use .append() to build a new list.
- Preserve the original list.
- Verify functionality using automated tests.

What I learned:

I practiced Python functions, loops, list accumulation, and automated testing. I also learned why keeping original data unchanged is important in data preprocessing and machine learning.

## Day 5 - export clean distances
I created a python fuction that clean a list of distances, create a csv file and return a clean list of distances.
I tested if it works with a list of values without changing the original list, and that work with and empty list.
### Day 6 — CSV Statistics

The function `summarize_distances_csv(filename)`:

- Reads distance measurements from a CSV file.
- Skips the header and converts distance strings into numbers.
- Counts the number of distances.
- Calculates the total distance in miles.
- Calculates the average distance in miles.
- Handles empty datasets without division-by-zero errors.
- Returns the statistics in a dictionary.
- Preserves the original CSV file.

**What I learned:** I practiced reading CSV files, using Python functions, converting data types, calculating summary statistics, and testing my code.
## Day 7: Add CSV data validation and manual accumulators
Return a dictionary containing:
- valid_distances
- rejected_rows
- total_miles

Test:
- Mixed valid and invalid data
- Empty dataset
- Original CSV unchanged
### Day 8 — Data Quality Report

The function `create_quality_report()` analyzes a dataset audit and produces a data quality summary.

It:
- Counts valid and rejected rows.
- Calculates the total number of records.
- Calculates the percentage of valid records.
- Calculates the average valid distance.
- Handles empty datasets.
- Returns the results as a dictionary without modifying the original input.

**Tests performed:**
- Normal dataset
- Empty dataset
- Original input remains unchanged
  
## Day_09_Data_Quality_Gate

_ The function check wheter a dataset passes a quality threshold
_ Test five different datasets
1- Test a dataset with a quality_percentage less than the threshold and return "REJECT"
2- Test a dataset with exactly the threshold and return "PASS"
3- Test a dataset containing 0 rows and return "EMPTY"
4- Test a dataset with a custom threshold and return "pASS"
5- verify the original dictionary remains unchanged

## Day_10_Duplicate_Detection

- The function find_duplication(records) creates two lists seen and duplicates
- seen stores each unique value encountered while looping through the records.
- duplicates stores values that appear again, but each duplicate is added only once. into duplicates

## Day 11 — Data Cleaning Pipeline

### Function: `clean_delivery_pipeline(records)`

**Purpose:** This function cleans delivery records, removes duplicate values, and returns a summary report.

### How the function works

1. The function creates two empty lists: `cleaned_records` and `duplicates`. It also initializes `rejected_count` to zero.
2. It uses a `for` loop to process each record.
3. It replaces commas with periods and uses `float()` to convert records into numbers.
4. If a record cannot be converted or its value is less than or equal to zero, the function counts it as rejected.
5. If a valid value already exists in `cleaned_records`, the function adds it to `duplicates` only if it has not already been recorded there.
6. Otherwise, the function adds the new valid value to `cleaned_records`.
7. Finally, it returns a dictionary containing the cleaned records, duplicate values, and rejected count.

### Testing

I tested the function using valid values, invalid values, repeated duplicates, and an empty list. I also verified that the original list remains unchanged after calling the function.

### What I learned

I learned how to combine loops, conditionals, exception handling, and lists into one data-cleaning pipeline. I also learned that a nested `if` statement helps prevent repeated duplicates from being added more than once.

## Day 12 — Regression Tests

### Purpose

We run regression tests on the `clean_delivery_pipeline()` function to verify that it handles different types of records correctly and that previously fixed bugs do not return.

### Tests Performed

- **Test 1:** Test a list containing four repeated values.
- **Test 2:** Test a list containing duplicate values.
- **Test 3:** Test an empty dataset.
- **Test 4:** Test a list containing invalid values.
- **Test 5:** Verify that the original input list remains unchanged after calling the function.

### Results

All five test scenarios passed successfully.
### What I Learned

I learned how to identify and fix a bug using a nested `if` statement. I also learned why regression tests are important: they help us verify that previously fixed bugs do not return when we modify our code.

## Day 13 — Data Quality Visualization

The `visualize_data_quality(report)` function extracts information from a report dictionary and displays it using a Matplotlib bar chart.

### What the function does

- Displays three bars representing cleaned records, duplicate values, and rejected records.
- Shows the category names on the X-axis and their corresponding counts on the Y-axis.
- Uses the report dictionary to determine the height of each bar.

### Testing

- Tested whether the function displays the correct counts.
- Tested whether an empty dataset can be visualized without raising an error.
- Verified that the original report dictionary remains unchanged after calling the function.

### What I learned

I learned how to use Matplotlib to visualize data quality and how to test a visualization function with different datasets.

## Day 14 — Data Quality Summary

### Purpose
The `summarize_data_quality()` function generates a summary of the quality of a delivery dataset.

### Inputs
The function accepts two parameters:
- `records`: The original list of delivery records.
- `report`: A dictionary returned by `clean_delivery_pipeline()`.

### Process
The function:
1. Counts the total number of records.
2. Counts the unique cleaned records.
3. Retrieves the number of rejected records.
4. Counts the unique duplicate values.
5. Calculates the quality percentage.
6. Handles an empty dataset to prevent division by zero.

### Output
The function returns a new dictionary containing `total_records`, `cleaned_count`, `rejected_count`, `duplicate_count`, and `quality_percentage`.

### Testing
The function was tested with a delivery dataset containing valid, invalid, and duplicate records. Additional tests will verify empty inputs and ensure that the original data remains unchanged.

### What I Learned
I practiced working with dictionaries, function parameters, counting records with `len()`, calculating percentages, and handling division by zero.

## Day_ 15_Data_Quality_validator()

The function validate_summary_report() checks that all raport dictionaries are valid before any process

The function uses the parameter summary verify whether it's a dictionary or not also the function cheks whether the the raport contains all required keys.
- Then checks the data types of all count fields
- validate the quality_ percentage
- Return the validation result
- protect the original report

  Then test
- Valid summary dictionary	True
- Missing duplicate_count	(False)
- Negative rejected_count	(False)
cleaned_count is "3"	(False)
quality_percentage is 120	(False)
Empty dictionary {}	 (False)
quality_percentage = float("nan")	False
total_records = True	False
Input isn't a dictionary

I Learned how to verify a database class using the function isisntance and i practice isinstance() and Python data types
for loops and dictionary keys
if statements and early return
Data validation and input preservation
Automated tests using assert

# Day 16 — Data Quality Consistency Checker

## 1. Purpose

The purpose of this project is to create a function called `check_report_consistency()` that checks whether the values in a data-quality report are mathematically consistent.

The function verifies that the record counts add up correctly and that the reported quality percentage matches the calculated percentage.

## 2. Inputs

The `summary` parameter receives a dictionary containing five keys:

- `total_records`: The total number of records.
- `cleaned_count`: The number of cleaned records.
- `rejected_count`: The number of rejected records.
- `duplicate_count`: The number of duplicate records.
- `quality_percentage`: The percentage of cleaned records.

## 3. Process

The function performs the following steps:

1. It calls `validate_summary_report()` to check whether the input is a valid dictionary containing the required keys and acceptable values.
2. It extracts the values associated with the five keys from the `summary` dictionary.
3. It calculates the sum of cleaned, rejected, and duplicate records and compares the result with `total_records`.
4. If the totals do not match, the function returns `False`.
5. It checks whether the total is zero to avoid division by zero.
6. If the total is greater than zero, the function calculates the expected quality percentage using `(cleaned / total) * 100`.
7. It uses `math.isclose()` with `rel_tol=0` and `abs_tol=0.01` to compare the calculated percentage with the reported percentage.

## 4. Output

The function returns a Boolean value:

- `True` if the report is valid and mathematically consistent.
- `False` if the report is invalid or mathematically inconsistent.

The function does not modify the original input dictionary.

## 5. Testing

I tested the function using eight different scenarios:

1. A valid report.
2. A report with inconsistent record counts.
3. A report with an incorrect quality percentage.
4. An empty dataset.
5. A report with a missing required key.
6. A non-dictionary input.
7. A report containing a negative total.
8. A test to verify that the original dictionary remains unchanged.

The tests produced the expected results. I also corrected the testing conditions so that a function returning `False` for invalid data is recognized as a successful test.

## 6. What I Learned

Today, I learned how to check whether the values in a dictionary are mathematically consistent.

I also learned how to use `math.isclose()` to compare decimal numbers, prevent division-by-zero errors, and write better tests using expected results.

This project helped me improve my understanding of Python functions, dictionaries, conditional statements, debugging, and data validation.
# Day 17 — Data Quality Error Reporter

## Purpose
Today, I built a function called `report_quality_errors()` to detect and report errors in a data quality summary.

## How It Works
The function first checks whether the input is a dictionary. It then checks for missing keys, validates data types and numerical values, and verifies mathematical consistency. Instead of returning a Boolean value, it returns a list of descriptive error messages.

## Inputs and Outputs
- **Input:** A data quality summary dictionary.
- **Output:** A list of detected errors or an empty list if the report is valid.

## Testing
I tested the function using valid reports, missing keys, invalid data types, negative values, Boolean values, NaN, positive infinity, and negative infinity. I also tested how the function handles division by zero and input preservation.

## What I Learned
I learned how to use the Python `math` module to validate numerical values and check mathematical consistency. I also learned how to accumulate descriptive error messages, use Boolean flags, and handle division by zero safely.

This assignment helped me improve my debugging, testing, and data validation skills.
# Day 18 – Structured Diagnostic Report

## Purpose
The purpose of the build_diagnostic_report() 
function is to validate a data quality report, 
identify potential errors, and return a 
structured diagnostic dictionary.

## Input
The function accepts a dictionary containing:
- total_records
- cleaned_count
- rejected_count
- duplicate_count
- quality_percentage

## Output
The function returns a diagnostic dictionary 
containing:
- status
- is_valid
- error_count
- errors

## Testing
I tested the function using different valid 
and invalid reports, including edge cases 
such as NaN and infinity.

I used assertions to automatically verify 
the expected results.

## What I Learned
Today, I learned how to transform raw error 
messages into a structured diagnostic report 
that another software component can easily 
interpret.

I also learned the importance of consistent 
data types, automated testing, object identity,
and data isolation.
# Day 19 — Batch Diagnostic Monitoring

## Purpose

The purpose of the `build_batch_diagnostic_report()` function is to process multiple data quality reports, identify potential errors, and return a structured summary of the batch.

## How It Works

- Checks whether the input is a dictionary.
- Iterates through each report using a for loop.
- Calls `build_diagnostic_report()` to validate each individual report.
- Counts valid reports, invalid reports, and total errors.
- Collects diagnostic information about invalid reports.
- Calculates the overall success rate.
- Returns a structured summary dictionary.

## Testing

I tested eight different scenarios, including:

- Two valid reports.
- Two invalid reports.
- A combination of valid and invalid reports.
- An empty dictionary.
- Multiple errors.
- Success rate calculation and rounding.
- Input preservation.
- Independent output objects.

## What I Learned

Today, I learned how to build a function that automatically monitors multiple data quality reports and identifies which reports are valid or invalid.

I also strengthened my understanding of nested dictionaries, accumulators, function composition, input preservation, and the difference between object equality and object identity.
## Day 20 — Quality Alert System

Today, I built a Python function that evaluates data quality and generates alerts based on the success rate of each batch.

I tested 21 different scenarios to verify that the function handles valid and invalid inputs correctly.

Through this project, I improved my understanding of input validation, boundary testing, nested dictionaries, defensive programming, and debugging.

All tests passed successfully.


## Day 21 — Alert Summary Generator

### What I Built

Today, I built a function called `summarize_quality_alerts()`
that receives a dictionary of data quality alerts, counts
the number of alerts in each severity category, and returns
a structured summary.

The function also tracks the total number of batches and
the number of alerts requiring action.

### Testing

I tested the function using 11 different scenarios to verify
its accuracy, input validation, and reliability.

I also performed integration testing by passing the output
of `generate_quality_alert()` from Day 20 into
`summarize_quality_alerts()` to verify that both functions
work correctly together.

### What I Learned

Throughout this project, I practiced the following skills:

- Accumulator patterns
- Nested dictionary processing
- `return` versus `continue`
- Test isolation
- Integration testing
- Input preservation
- Formatted output and indentation

### Results

All 11 test scenarios passed successfully.
