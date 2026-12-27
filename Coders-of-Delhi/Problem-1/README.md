# Problem 1: Loading and Exploring CodeBook User Data

## Introduction

In this task, I worked with a JSON dataset containing information about users of CodeBook, a fictional social media platform for developers.

The dataset contains user details, their friendships, and the pages they have liked.

The main objective was to load this data using Python, understand how it is structured, and display the information in a readable format.

I completed this task using Python's built-in `json` module without using external libraries such as Pandas or NumPy.

## Problem Statement

The task was divided into two main parts:

1. **Load the data:** Read the JSON dataset from an external file using Python.
2. **Explore the data:** Display user information, their friends, liked pages, and the available pages.

Each user has a unique ID, name, a list of friends, and a list of liked pages. The pages section contains page IDs and their corresponding names.

## Project Files

| File | Description |
|---|---|
| `sample_data.json` | Contains the original CodeBook user and page data. |
| `solution.ipynb` | Jupyter Notebook containing the problem statement, Python implementation, and output. |
| `README.md` | Documentation explaining the problem and solution. |

## Approach and Implementation

I divided the solution into two functions to keep the code organized and easy to understand.

### 1. Loading the JSON Data

First, I imported Python's built-in `json` module.

I created a function called `load_data()` that takes a filename as input, opens the file in read mode, and uses `json.load()` to read its contents.

The loaded JSON data is converted into Python objects, making it easier to access and work with the information.

### 2. Displaying Users and Their Connections

Next, I created a function called `display_users()`.

Using a `for` loop, I went through the list of users and accessed their information using dictionary keys.

For each user, I displayed:
- User ID
- User name
- Friends list
- Liked pages list

### 3. Displaying Available Pages

After displaying the users, I used another `for` loop to iterate through the pages section.

This allowed me to display each page's ID and name.

## Python Concepts Used

- **JSON Module:** To read and load structured JSON data.
- **File Handling:** To open and read an external JSON file.
- **Functions:** To divide the program into reusable parts.
- **Lists:** To work with collections of users, friends, and pages.
- **Dictionaries:** To access information using keys.
- **For Loops:** To iterate through users and pages.
- **F-Strings:** To display information in a readable format.

## How to Run the Project

**Requirements:**
- Python 3.x
- Jupyter Notebook or Jupyter Lab

No third-party libraries are required.

**Steps:**

1. Download or clone this repository.
2. Open the `Problem-1` folder.
3. Make sure `codebook_data.json` and `solution.ipynb` are in the same folder.
4. Open `solution.ipynb` in Jupyter Notebook, Jupyter Lab, or VS Code.
5. Run the notebook cells in order.

## Result

The program successfully loads the CodeBook JSON dataset and displays the information in a structured format.

It prints the details of each user along with their friends and liked pages, followed by the available pages and their names.

Through this task, I learned how to work with external JSON files and access structured data using Python's built-in features.

## Conclusion

This was my first task in the Coders of Delhi internship assignment.

It helped me understand how structured data is stored in JSON format and how Python can be used to load, access, and explore that data without relying on external libraries.

This also provided a foundation for the next task, where I will work on cleaning and organizing the dataset.