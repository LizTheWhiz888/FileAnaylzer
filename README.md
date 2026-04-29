# Simple File Analyzer Tool

## Project Overview
This project was developed as part of **Lab 6 for CSC-161**. The goal is to create a Java application that reads a user-specified text file and performs basic text analysis. The program is designed to handle various runtime errors gracefully using Java's Exception Handling framework.

## Features
* **File Statistics:** Calculates total lines, total words, and total characters (including spaces).
* **Custom Exception Handling:** Implements a custom `EmptyFilenameException` to handle cases where no input is provided.
* **Robust Error Management:** Uses `try-catch-finally` blocks to manage `FileNotFoundException` and `IOException`.
* **Data Export:** Automatically generates an `analysis_output.txt` file containing the results of the analysis.

## Technologies Used
* **Language:** Java
* **I/O Operations:** `Scanner`, `BufferedReader`, `FileReader`, and `PrintWriter`.

## How to Run
1. Clone the repository.
2. Compile the classes: `javac *.java`
3. Run the analyzer: `java FileAnalyzer`
4. Enter the name of the text file you wish to analyze when prompted.
