# 📊 Data Analyzer and Transformer Program

A menu-driven Python application designed to input, analyze, filter, and organize numerical datasets using different Python programming techniques.

The program allows users to perform operations on a 1D array, including data summary, factorial calculation using recursion, threshold filtering, sorting, and dataset statistics.

---

## 🎥 Project Demo

▶️ **[CLICK HERE TO WATCH THE PROJECT DEMONSTRATION](https://drive.google.com/drive/folders/1vEHs0TN6DYuasH3HYRsdiZe0qI4Vmewb?usp=sharing)**

*Watch the complete working demonstration of this Python project.*

---

## ✨ Features

### 1. Input Data
- Accepts multiple numerical values separated by spaces.
- Converts the entered values into integers.
- Stores the values in a Python list representing a 1D array.
- Displays the stored dataset.

### 2. Display Data Summary
Displays a summary of the stored dataset:
- Total number of elements.
- Minimum value.
- Maximum value.
- Sum of all values.
- Average value.

### 3. Calculate Factorial
- Accepts a number from the user.
- Calculates factorial using a recursive function.
- Uses a base condition to stop recursion.
- Displays the calculated factorial.

### 4. Filter Data by Threshold
- Accepts a threshold value.
- Filters all elements less than or equal to the given threshold.
- Uses Python's `filter()` function.
- Uses a `lambda` expression to apply the filtering condition.

### 5. Sort Data
Provides two sorting options:

- **Ascending Order:** Sorts values from smallest to largest.
- **Descending Order:** Sorts values from largest to smallest.

Uses Python's built-in `sorted()` function.

### 6. Display Dataset Statistics
Calculates and displays:
- Total number of elements.
- Minimum value.
- Maximum value.
- Sum of all values.
- Average of all values.

### 7. Exit Program
- Terminates the application.
- Uses the `break` statement to exit the menu loop.

---

## 💻 Sample Output

### Input Data

```text
Please enter your Choice:- 1

Enter data for 1D array(separated by spaces): 10 20 30 40 50

[10, 20, 30, 40, 50]
Data has been stored successfully!
```

### Data Summary

```text
Data Summary:
- Total elements: 5
- Minimum value: 10
- Maximum value: 50
- Sum of all value: 150
- Average value: 30
```

### Factorial Calculation

```text
Enter a number to calculate its factorial: 5

Factorial of 5 is: 120
```

### Filter Data by Threshold

```text
Enter a Threshold value to filter out data above this value:
Enter the threshold: 30

Filtered data: [10, 20, 30]
```

### Sorting Data

```text
Choose sorting option:
1. Ascending
2. Descending

Enter your choice: 2

Sorted Data in Descending Order: [50, 40, 30, 20, 10]
```

### Dataset Statistics

```text
Total elements: 5
Minimum value: 10
Maximum value: 50
Sum: 150
Average: 30.0
```

---

## 🛠️ Technologies Used

- **Programming Language:** Python
- **Data Structure:** 1D Array (Python List)
- **Interface:** Command-Line Interface (CLI)
- **Code Editor:** Visual Studio Code

---

## 🧠 Python Concepts Implemented

| Concept | Purpose |
|---|---|
| Variables | Store dataset and calculated results |
| Lists | Store numerical data |
| `input()` | Accept user input |
| `int()` | Convert input into integers |
| `map()` | Convert multiple values into integers |
| `split()` | Separate space-separated values |
| `while` loop | Repeat the main menu |
| `for` / recursion | Process data and calculate factorial |
| Conditional statements | Handle menu selections |
| User-defined functions | Implement factorial calculation |
| Recursion | Calculate factorial |
| `lambda` | Define an anonymous function |
| `filter()` | Filter values using a condition |
| `sorted()` | Sort numerical values |
| `min()` | Find minimum value |
| `max()` | Find maximum value |
| `sum()` | Calculate the total |
| `len()` | Count dataset elements |
| `break` | Exit the application |

---

## 🚀 How to Run the Project

### Step 1: Install Python

Download Python from:

https://www.python.org/downloads/

### Step 2: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_LINK
```

### Step 3: Open the Project Folder

```bash
cd Data-Analyzer-and-Transformer
```

### Step 4: Run the Application

```bash
python main.py
```

### Step 5: Select an Option

Choose any option from the main menu and follow the instructions displayed in the terminal.

---

## 📂 Project Structure

```text

├── PR.4 Functional-Treat.py
└── README.md
```

---

## 🎯 Learning Objectives

This project helped me understand and practice:

- Working with 1D arrays and Python lists.
- Performing mathematical calculations.
- Implementing recursion through factorial calculation.
- Using lambda expressions and the filter function.
- Filtering numerical data based on conditions.
- Sorting datasets in ascending and descending order.
- Calculating basic statistical values.
- Building interactive menu-driven applications.
- Improving logical thinking and problem-solving skills.

---

## 🔮 Future Improvements

- Add input validation and error handling.
- Add support for 2D arrays and matrices.
- Include median and mode calculations.
- Add more filtering conditions.
- Save datasets using file handling.
- Generate graphical data visualizations.

---

## 👨‍💻 Author

**Neel Patoliya**

Aspiring Software Developer | Python Learner

---

⭐ If you find this project useful, consider giving this repository a star!

**Thank you for visiting my project!**
