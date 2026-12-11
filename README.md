<div align="center">

# 🔢 NumPy Analyzer

### A Python-Based Numerical Data Analysis Toolkit

**Perform • Analyze • Calculate • Explore**

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![NumPy](https://img.shields.io/badge/Library-NumPy-013243?logo=numpy)
![Jupyter](https://img.shields.io/badge/Platform-Jupyter-orange?logo=jupyter)

**Developed by Prince Shah**  
**Guided by Girish Gondaliya**

</div>

---

## 📌 About The Project

**NumPy Analyzer** is a Python-based data analysis project developed using the NumPy library and Object-Oriented Programming (OOP).

It provides a menu-driven interface that allows users to create arrays, perform mathematical calculations, analyze statistical data, search values, sort elements, filter data, and combine or split NumPy arrays.

The project is developed in Jupyter Notebook using beginner-friendly Python code.

## 🎯 Project Objective

The main objective of this project is to understand and implement NumPy functionalities along with OOP concepts to perform numerical data operations, mathematical calculations, and statistical analysis.

## ✨ Features

| No. | Feature | Description |
|:---:|---|---|
| 01 | 📊 Array Creation | Create 1D, 2D and 3D arrays |
| 02 | 🔍 Indexing & Slicing | Access specific array elements |
| 03 | ➕ Mathematical Operations | Addition, subtraction, multiplication and division |
| 04 | 🔗 Combining & Splitting | Combine and split NumPy arrays |
| 05 | 🔎 Search | Search for specific values |
| 06 | ↕️ Sorting | Sort array elements in ascending and descending order |
| 07 | 🎯 Filtering | Filter elements using conditions |
| 08 | 📈 Aggregation | Sum, mean, median, standard deviation and variance |
| 09 | 📉 Statistics | Minimum, maximum, percentile and correlation coefficient |

## 🛠️ Technologies Used

- **Python** – Programming language
- **NumPy** – Numerical computing library
- **Jupyter Notebook** – Development environment
- **OOP** – Object-Oriented Programming

## 🧠 OOP Concepts Implemented

- **Class:** `DataAnalytics` contains the project functionality.
- **Object:** An object is created to access class methods.
- **Constructor:** `__init__()` initializes the array.
- **Encapsulation:** Array data is stored using a private attribute.
- **Private Methods:** Internal operations are handled using private methods.
- **Class Method:** `@classmethod` is used for the project name.
- **Static Method:** `@staticmethod` is used to display separator lines.

---

## 💻 Sample Outputs

### 1. Welcome Menu

```text
Welcome to NumPy Analyzer

=============================================

1. Create a NumPy Array
2. Mathematical Operations
3. Combine or Split Arrays
4. Search, Sort or Filter
5. Aggregates and Statistics
6. Exit

Enter your choice: 1
```

### 2. Array Creation

```text
Select Array Type

1. 1D Array
2. 2D Array
3. 3D Array

Enter your choice: 2

Enter rows: 2
Enter columns: 3

Enter elements:
10 20 30 40 50 60

Array Created Successfully!

[[10 20 30]
 [40 50 60]]
```

### 3. Mathematical Operations

```text
Choose Mathematical Operation

1. Addition
2. Subtraction
3. Multiplication
4. Division
5. Dot Product
6. Matrix Multiplication

Enter your choice: 1

Original Array:

[[10 20 30]
 [40 50 60]]

Second Array:

[[5 5 5]
 [5 5 5]]

Addition Result:

[[15 25 35]
 [45 55 65]]
```

### 4. Combining Arrays

```text
1. Combine Arrays
2. Split Array

Enter choice: 1

Combined Array:

[[10 20 30]
 [40 50 60]
 [ 5  5  5]
 [ 5  5  5]]
```

### 5. Search and Sort

```text
1. Search
2. Sort
3. Filter

Enter choice: 2

1. Ascending
2. Descending

Enter choice: 1

Sorted Array:

[10 20 30 40 50 60]
```

### 6. Aggregates and Statistics

```text
1. Sum
2. Mean
3. Median
4. Standard Deviation
5. Variance
6. Minimum
7. Maximum
8. Percentile
9. Correlation Coefficient

Enter choice: 3

Median: 35.0
```

---

## 📂 Project Structure

```text
P8NumPy-Analyzer/
│
├── NumPyAnalyzer.ipynb
│
└── README.md
```

## ⚙️ Installation & Setup

### Step 1: Install Python

Install Python on your computer.

### Step 2: Install NumPy

Open the terminal and execute:

```bash
pip install numpy
```

### Step 3: Open Jupyter Notebook

```bash
jupyter notebook
```

### Step 4: Run the Project

1. Open `NumPy Analyzer.ipynb`.
2. Run all notebook cells in order.
3. Create an object of the `DataAnalytics` class.
4. Execute the `main_menu()` method.

## 📋 Assumptions & Limitations

- The project accepts numerical array elements.
- The number of entered elements must match the specified array dimensions.
- Element-wise mathematical operations require arrays of the same shape.
- Dot product and matrix multiplication require compatible 2D array dimensions.
- Combining arrays is performed along axis 0.
- Sorting is performed on flattened array elements.
- Interactive slicing is available for 1D and 2D arrays.
- Correlation calculation requires arrays of equal size.

## 🎓 Learning Outcomes

Through this project, I learned:

- How to create and manipulate NumPy arrays.
- How to perform mathematical operations using NumPy.
- How to calculate statistical values.
- How to implement OOP concepts in Python.
- How to develop a menu-driven Python application.
- How to use Jupyter Notebook for project development.

## 🚀 Future Improvements

- Add graphical data visualization.
- Support CSV file input.
- Add more statistical operations.
- Improve input validation.

---

## 👨‍💻 Project Credits

| Details | Information |
|---|---|
| Project Name | NumPy Analyzer |
| Developed By | **Prince Shah** |
| Guided By | **Girish Gondaliya** |
| Programming Language | Python |
| Library | NumPy |
| Platform | Jupyter Notebook |

---

<div align="center">

### ⭐ Thank You for Visiting!

**NumPy Analyzer – Making Numerical Analysis Simple.**

Made with ❤️ using Python and NumPy.

**© 2026 Prince Shah**

</div>
