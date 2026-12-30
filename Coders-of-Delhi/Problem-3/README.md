# Problem 3: People You May Know

## Introduction
In this problem, I built a simple **People You May Know** recommendation system using Python.

The program suggests potential friends based on mutual connections. Users with more mutual friends receive higher priority.

## Objectives
1. Find the direct friends of a selected user.
2. Identify friends of friends who are not already connected.
3. Count mutual friends.
4. Rank recommendations based on mutual connections.

## Dataset
- `massive_data.json` – Cleaned social network dataset containing user IDs, names, friends, and liked pages.
- `solution.ipynb` – Python implementation of the recommendation algorithm.

The program uses user IDs and friend lists to generate recommendations.

## How It Works
1. Load the JSON dataset.
2. Create a dictionary containing each user's ID and friends.
3. Find the selected user's direct friends.
4. Explore the friends of those friends.
5. Exclude the selected user and existing friends.
6. Count mutual friends and sort recommendations.

## Understanding Important Python Concepts

### 1. `set()`
A set stores unique values and automatically removes duplicates.

```python
friends = [2, 3, 2, 4]
print(set(friends))
```
Output:
```text
{2, 3, 4}
```

### 2. Dictionary `.get()`
The `get()` method retrieves a value from a dictionary. If the key doesn't exist, it returns a default value.

```python
suggestions = {}
suggestions[4] = suggestions.get(4, 0) + 1
```
Here, `0` is the default value. Each time User 4 is found through another friend, the count increases.

### 3. Tuples and Indexing
Consider:

```python
item = (4, 3)
```

- `item[0]` = User ID (4)
- `item[1]` = Mutual friend count (3)

Python indexing starts from zero.

### 4. Lambda and Sorting
A lambda is a small function without a name.

Our sorting logic:

```python
key=lambda item: (-item[1], item[0])
```

It means:
- `-item[1]`: Sort by mutual friends, highest first.
- `item[0]`: If counts are equal, sort by user ID, lowest first.

The `sorted()` function uses this rule to rank recommendations.

## Actual Output

For User ID 7:

```text
People You May Know for user 7:
User ID: 4 | Mutual Friends: 3
User ID: 1 | Mutual Friends: 2
User ID: 10 | Mutual Friends: 2
User ID: 14 | Mutual Friends: 2
User ID: 15 | Mutual Friends: 2
User ID: 5 | Mutual Friends: 1
User ID: 6 | Mutual Friends: 1
User ID: 11 | Mutual Friends: 1
User ID: 12 | Mutual Friends: 1
User ID: 19 | Mutual Friends: 1
```

## How to Run
1. Open `solution.ipynb` using Jupyter Notebook or JupyterLab.
2. Keep `massive_data.json` in the same folder.
3. Run all code cells.
4. Change `user_id` to get recommendations for another user.

## Technologies Used
- Python
- JSON
- Jupyter Notebook
- Python Standard Library