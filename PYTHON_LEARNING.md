# Python Learning Journey

A summary of topics covered, concepts learned, and programs built during this Python learning path.

---

## 1. Basics

- Python syntax, comments, and print statements
- Defining and calling functions
- Variables and string assignment
- Module imports (`from module import name`)

**Data Types covered:**

- Numbers (int, float, complex)
- Strings
- Lists, Tuples, Dictionaries, Sets
- File objects
- Boolean, None
- Advanced: Decorators, Generators, Iterators, MetaProgramming

---

## 2. Conditionals

Practiced `if / elif / else` logic through 9 real-world problems:

| #   | Problem                                                   |
| --- | --------------------------------------------------------- |
| 1   | Age group categorization (Child, Teenager, Adult, Senior) |
| 2   | Movie ticket pricing with weekday discount                |
| 3   | Grade calculator (A–F)                                    |
| 4   | Fruit ripeness checker by color                           |
| 5   | Weather-based activity suggestion                         |
| 6   | Transportation mode by distance                           |
| 7   | Coffee order customization                                |
| 8   | Password strength checker                                 |
| 9   | Leap year checker                                         |

---

## 3. Loops

Practiced `for` and `while` loops through 10 problems:

| #   | Problem                                          |
| --- | ------------------------------------------------ |
| 1   | Count positive numbers in a list                 |
| 2   | Sum of even numbers up to n                      |
| 3   | Multiplication table (skip 5th iteration)        |
| 4   | Reverse a string using a loop                    |
| 5   | Find first non-repeated character in a string    |
| 6   | Factorial using while loop                       |
| 7   | Input validation loop (1–10)                     |
| 8   | Prime number checker                             |
| 9   | List uniqueness checker with duplicate detection |
| 10  | Exponential backoff with `time.sleep()`          |

---

## 4. Iteration Tools

- Explored Python's built-in iteration utilities
- Worked with `time` module

---

## 5. Functions

Covered all major function concepts through 10 problems:

| #   | Concept                                                |
| --- | ------------------------------------------------------ |
| 1   | Basic function syntax — square of a number             |
| 2   | Multiple parameters — sum of two numbers               |
| 3   | Polymorphism — multiply numbers or strings             |
| 4   | Multiple return values — circle area and circumference |
| 5   | Default parameter values — greet with fallback name    |
| 6   | Lambda functions — cube of a number                    |
| 7   | `*args` — variable argument sum                        |
| 8   | `**kwargs` — keyword argument printer                  |
| 9   | Generator with `yield` — even numbers up to limit      |
| 10  | Recursion — factorial calculation                      |

---

## 6. Scopes

- Global vs local variable scope
- `global` keyword usage
- Closures — inner functions capturing outer variables
- Higher-order functions returning inner functions

```python
def chaicoder(num):
    def actual(x):
        return x ** num
    return actual
```

---

## 7. Object-Oriented Programming (OOP)

Built a comprehensive `Car` / `ElectricCar` class covering:

| Concept              | Implementation                         |
| -------------------- | -------------------------------------- |
| Class & Object       | `Car` class with `brand`, `model`      |
| `__init__` & `self`  | Constructor with instance attributes   |
| Instance methods     | `full_name()`, `fuel_type()`           |
| Encapsulation        | Private `__brand` with getter method   |
| Inheritance          | `ElectricCar` extends `Car`            |
| Polymorphism         | `fuel_type()` overridden in subclass   |
| Class variables      | `total_car` counter                    |
| Static methods       | `general_description()`                |
| Property decorator   | Read-only `model` attribute            |
| `isinstance()`       | Type checking across class hierarchy   |
| Multiple inheritance | `ElectricCarTwo(Battery, Engine, Car)` |

---

## 8. Decorators

Built 3 decorator programs:

| #   | Decorator       | Purpose                                                         |
| --- | --------------- | --------------------------------------------------------------- |
| 1   | `@timer`        | Measures function execution time using `time.time()`            |
| 2   | Debug decorator | Logs function name and argument values on each call             |
| 3   | `@cache`        | Memoization — caches results by arguments to avoid re-execution |

---

## 9. Error Handling & File I/O

- `try / except / finally` blocks
- `with` statement for safe file handling
- Reading and writing JSON with the `json` module

**Project built: YouTube Manager (File-based)**

- CLI app to list, add, update, and delete video records
- Data persisted to `youtube.txt` as JSON
- Used `match / case` (Python 3.10+) for menu navigation

---

## 10. Database — SQLite3

**Project built: YouTube Manager (SQLite)**

- Used `sqlite3` standard library
- Created a `videos` table with `id`, `name`, `time`
- Implemented full CRUD: `INSERT`, `SELECT`, `UPDATE`, `DELETE`
- Used parameterized queries (`?`) to prevent SQL injection

---

## 11. Handling APIs

- Used `requests` library to call a REST API
- Parsed JSON responses
- Extracted nested fields from API data
- Handled errors with `try / except`

**Project built: Random User Fetcher**

- Fetches a random user from `freeapi.app`
- Prints username and country

---

## 12. MongoDB with Python

- Used `pymongo` to connect to MongoDB Atlas
- Worked with collections and documents (BSON/ObjectId)
- Implemented CRUD operations: `insert_one`, `find`, `update_one`, `delete_one`

**Project built: YouTube Manager (MongoDB)**

- Same CLI app, now backed by a cloud MongoDB database

---

## 13. Virtual Environments

- Created isolated Python environments with `venv`
- Managed dependencies with `pip`
- Exported and restored packages via `requirements.txt`

```bash
python -m venv env_name
.\env_name\Scripts\activate       # Windows
source env_name/bin/activate      # Mac/Linux
pip freeze > requirements.txt
pip install -r requirements.txt
```

---

## 14. Jupyter Notebooks

- Used Jupyter for interactive Python exploration
- Worked with Conda for environment management

---

## Key Projects Built

| Project             | Storage       | Key Concepts                   |
| ------------------- | ------------- | ------------------------------ |
| YouTube Manager v1  | JSON file     | File I/O, error handling, JSON |
| YouTube Manager v2  | SQLite3 DB    | SQL, parameterized queries     |
| YouTube Manager v3  | MongoDB Atlas | NoSQL, pymongo, ObjectId       |
| Random User Fetcher | REST API      | HTTP requests, JSON parsing    |
