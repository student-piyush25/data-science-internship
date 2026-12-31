# Problem 4: Pages You Might Like

## Introduction

In this problem, the goal is to recommend pages that a user might be interested in based on their existing page preferences.

The basic idea is that if two users like some of the same pages, they may have similar interests. We can use this information to recommend other pages that one user likes but the other user has not liked yet.

This is a simple example of a recommendation technique called **Collaborative Filtering**.

## Problem Objective

- Find users who have common interests with the selected user.
- Identify additional pages liked by those users.
- Avoid recommending pages the selected user already likes.
- Rank recommendations based on the number of shared interests.

## Files in This Folder

- `solution.ipynb` – Contains the Python implementation and output.
- `massive_data.json` – Contains the social network dataset, including users, their liked pages, and page information.

## How the Solution Works

The program follows these steps:

1. **Load the dataset:** Read the JSON file using Python's built-in `json` module.
2. **Create a user-page dictionary:** Store each user's ID and their liked pages using sets.
3. **Select a user:** Choose the user for whom we want recommendations.
4. **Find common interests:** Compare the selected user's liked pages with other users' liked pages.
5. **Generate recommendations:** Find pages liked by similar users but not already liked by the selected user.
6. **Calculate recommendation scores:** Add points based on the number of common pages between users.
7. **Sort recommendations:** Display pages with higher scores first. If scores are equal, sort by page ID.

## Understanding Important Python Concepts

### 1. Sets

A set stores unique values and is useful when comparing collections of items.

Example:

```python
user1_pages = {101, 102, 103}
user2_pages = {102, 103, 104}

common_pages = user1_pages.intersection(user2_pages)

print(common_pages)
```

Output:

```text
{102, 103}
```

**Why did we use it?**

We used sets to store liked pages and find common interests between users.

### 2. `len()`

The `len()` function returns the number of items in a collection.

Example:

```python
shared_pages = {101, 102}

print(len(shared_pages))
```

Output:

```text
2
```

**Why did we use it?**

We used `len(shared_pages)` to calculate how many pages two users have in common. This number is added to the recommendation score.

### 3. Dictionary `get()` Method

The `get()` method retrieves a dictionary value. If the key does not exist, it returns the default value provided.

Example:

```python
scores = {}

scores[102] = scores.get(102, 0) + 1

print(scores)
```

Output:

```text
{102: 1}
```

**Why did we use it?**

It helps increase a page's recommendation score whenever another similar user likes that page.

### 4. `sorted()` and `lambda`

The `sorted()` function sorts items, while `lambda` helps define the sorting rule.

Example:

```python
pages = [(102, 2), (101, 3), (103, 1)]

result = sorted(pages, key=lambda item: (-item[1], item[0]))

print(result)
```

Output:

```text
[(101, 3), (102, 2), (103, 1)]
```

**Why did we use it?**

In our solution:
- `-item[1]` sorts pages by recommendation score in descending order.
- `item[0]` sorts page IDs in ascending order when scores are equal.

## Sample Output

For User ID 7:

```text
Pages You Might Like for User 7: [102, 103, 115]
```

The program recommends three pages based on the shared interests found in the dataset.

User 7 already likes pages 101 and 107, so those pages are not included in the recommendations.

## Technologies Used

- Python
- JSON
- Python Standard Library
- Jupyter Notebook

## How to Run

1. Keep `solution.ipynb` and `massive_data.json` in the appropriate working directory.
2. Open `solution.ipynb` in Jupyter Notebook or VS Code.
3. Run the notebook cells.
4. Check the recommended page IDs in the output.

**Note:** If the JSON file is stored in another folder, update the file path in the `load_data()` function.

## What I Learned

Through this problem, I practised:

- Working with JSON data.
- Using dictionaries and sets.
- Finding common elements between users.
- Calculating recommendation scores.
- Sorting data using `sorted()` and `lambda`.
- Building a basic recommendation system using Python.