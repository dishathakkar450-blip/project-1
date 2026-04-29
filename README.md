# 🧾 Interactive Personal Data Collector

A simple Python program that collects personal information from the user and displays it along with additional details like data types, memory addresses, and an estimated birth year.

---

## 🚀 Features

* Takes user input:

  * Name
  * Age
  * Height (in meters)
  * Favourite number
* Displays:

  * Entered values
  * Data types of each input
  * Memory addresses using `id()`
* Calculates approximate birth year based on current year
* Clean and beginner-friendly output

---

## 🛠️ Requirements

* Python 3.x

---

## ▶️ How to Run

1. Save the file as `project.py`
2. Open terminal / command prompt
3. Navigate to the file location:

   ```bash
   cd path/to/your/file
   ```
4. Run the program:

   ```bash
   python project.py
   ```

---

## 💻 Example Output

```
Welcome to the Interactive Personal Data Collector!

Please enter your name: Disha
Please enter your age: 20
Please enter your height in meters: 1.65
Please enter your favourite number: 7

Thank you! Here is the information we collected:

Name: Disha (Type: <class 'str'>, Memory Address: 140123456789)
Age: 20 (Type: <class 'int'>, Memory Address: 9793696)
Height: 1.65 (Type: <class 'float'>, Memory Address: 140123456000)
Favourite Number: 7 (Type: <class 'int'>, Memory Address: 9793152)

Your birth year is approximately: 2006 (based on your age of 20)

Thank you for using the Personal Data Collector. Goodbye!
```

---

## 📚 Concepts Used

* User Input (`input()`)
* Data Type Conversion (`int()`, `float()`)
* f-strings for formatting
* Built-in functions:

  * `type()`
  * `id()`
* `datetime` module for current year

---

## 🎯 Purpose

This project is ideal for beginners to understand:

* Basic input/output in Python
* Data types and memory references
* Simple calculations using real-world data

---

## 📌 Future Improvements

* Add input validation (handle wrong inputs)
* Store data in a file (CSV/JSON)
* Create a graphical user interface (GUI)

---

## 🙌 Author

Created by **Disha Thakkar**

---

## 📄 License

This project is open-source and free to use.
