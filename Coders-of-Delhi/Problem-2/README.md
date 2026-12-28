# Problem 2: Cleaning and Structuring the Data

## Introduction
In this problem, the task was to clean and organize a social network dataset containing user information and pages.

The original dataset contained missing names, duplicate friend IDs, inactive users, and duplicate page IDs.

## Objectives
1. Remove users with missing or empty names.
2. Remove duplicate friend IDs from users' friend lists.
3. Remove inactive users who have no friends and no liked pages.
4. Remove duplicate pages based on page IDs.
5. Save the cleaned data into a new JSON file.

## Files
- `solution.ipynb` – Python implementation of the data-cleaning process.
- `sample_data2.json` – Original dataset.
- `cleaned_sample_data2.json` – Cleaned dataset.

## Implementation
The solution uses Python's built-in `json` module to load and save JSON data.

A custom `clean_data()` function performs the cleaning operations using Python dictionaries, lists, loops, and conditional statements.

## Results

| Metric | Original Data | Cleaned Data |
|---|---:|---:|
| Users | 200 | 178 |
| Pages | 33 | 30 |

- 22 users were removed.
- 3 duplicate page records were removed.
- Duplicate friend IDs were removed while preserving their original order.

## How to Run

1. Open the notebook using Jupyter Notebook or JupyterLab.
2. Make sure `sample_data2.json` is in the same folder as the notebook.
3. Run all code cells.
4. The cleaned dataset will be saved as `cleaned_sample_data2.json`.

## Technologies Used
- Python
- JSON
- Jupyter Notebook
- Python Standard Library