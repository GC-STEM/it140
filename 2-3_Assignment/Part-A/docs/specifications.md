# Technical Specifications

* **Course:** IT 140 - *Introduction to Scripting*
* **Activity:** 2-3: Module Two Assignment, Part A
* **Program:** `name_age`

## Table of Contents <!-- omit from toc -->

1. [Overview](#overview)
2. [Requirements](#requirements)
3. [Architecture](#architecture)
4. [Design](#design)
5. [Implementation](#implementation)
6. [Verification](#verification)
7. [References](#references)

## Overview

The Name and Age program asks the user for their name and age, calculates their approximate birth year, and displays a personalized message.

For simplicity, the program calculates the birth year by subtracting the user's age from the current calendar year. The program does not determine whether the user has celebrated their birthday this year.

This program introduces basic programming concepts and the Input-Processing-Output (IPO) model using a simple, sequential solution.

## Requirements

### Functional Requirements

The program must:

<!-- markdownlint-disable MD038 -->
1. Prompt the user to enter their name using `What is your name? `.
2. Prompt the user to enter their age using `How old are you? `.
3. Treat the user's age as an integer (whole number).
4. Calculate the approximate birth year by subtracting the user's age from the current calendar year.
5. Display a personalized message using the following format:

   `Hello {name}! You were born in {year}.`

The program should obtain the current calendar year from the computer rather than use a fixed year or ask the user to enter it.

### Nonfunctional Requirements

The program must:

1. Follow the Python programming style guidelines introduced in zyBooks.
2. Use meaningful variable names, appropriate whitespace, and helpful comments.
3. Use simple, readable Python statements without unnecessary code.
4. Run without errors when provided valid input.
5. Produce the expected results for the acceptance test cases.

### Constraints

1. Use Python as the programming language.
2. Name the source-code file `name_age.py`.
3. Use the console for user input and program output.
4. Use programming concepts introduced through IT-140 Module Two.
5. Preserve the provided program structure.

Input validation, custom error handling, and age-range restrictions are not required.

## Architecture

The solution consists of a single Python source-code file, `name_age.py`, with two major components.

| **Component** | **Responsibility** |
| --- | --- |
| **Program setup** | Obtain the current calendar year and provide the basic program structure. |
| **Main program** | Receive user input, process the data, and display the result. |

The starter file provides the program setup, including the import statement, `CURRENT_YEAR` constant, `main()` function, and main guard.

You will complete the program logic within the provided `main()` function. You are not expected to develop the advanced program structure at this point in the course.

The program does not require additional functions, classes, files, or external services.

## Design

### Input, Processing, and Output

The program follows the Input-Processing-Output (IPO) model.

| **Stage** | **Description** |
| --- | --- |
| **Input** | Obtain the current calendar year and the user's name and age. |
| **Processing** | Calculate the user's approximate birth year. |
| **Output** | Display a personalized message containing the user's name and calculated birth year. |

### Data Design

The program uses four primary data values.

| **Identifier** | **Data Type** | **Purpose** | **Source** |
| --- | --- | --- | --- |
| `CURRENT_YEAR` | Integer (`int`) | Current calendar year | System date |
| `user_name` | String (`str`) | User's name | User input |
| `user_age` | Integer (`int`) | User's age | User input |
| `birth_year` | Integer (`int`) | Approximate birth year | Calculation |

Remember that console input is initially received as a string. The user's age must be represented as an integer before it can be used in an arithmetic calculation.

### Control Flow

The program uses sequential control flow, meaning its operations occur once in a logical order.

No decisions (conditional statements) or repetition (loops) are needed.

Review the following provided design documents before constructing the program:

#### Flowchart

![Name-Age Flowchart](./flowchart.drawio.png)

* [Flowchart](./flowchart.drawio) — A visual representation of the program logic.
* [Pseudocode](./pseudocode.txt) — A plain-language description of the program logic.

Both documents describe the same solution.

### Interface Design

The user interacts with the program through the console.

The following examples illustrate the expected interaction, assuming the current calendar year is 2027.

#### Example 1

```text
What is your name? Pat
How old are you? 31

Hello Pat! You were born in 1996.
```

#### Example 2

```text
What is your name? Casey
How old are you? 23

Hello Casey! You were born in 2004.
```

The actual birth year displayed will depend on the current calendar year when the program runs.

## Implementation

Complete the provided Python starter file (`../src/name_age.py`) using the requirements, flowchart, and pseudocode to guide your work.

Use the following programming concepts:

* Console input and output
* Variables and assignments
* Data types and type conversions
* Arithmetic expressions
* String formatting

Preserve the provided import statement, constant, function definition, and main guard. Complete the program logic and documentation as directed by the `TODO` comments in the starter file.

When writing code inside `main()`, maintain the provided four-space indentation.

### Documentation

Complete the module docstring at the beginning of the Python source file.

The docstring describes the program's purpose, inputs, processing, outputs, and a typical usage example.

* Write the documentation entirely in your own words.
* Develop an original usage example using your own input values.
* Do not copy text or example values from the provided documents.
* Do not use AI tools to generate the docstring.
* Cite additional sources you use in the References section of your Python source file using APA style.

### Incremental Development

Develop and test your program one small section at a time. Correct problems before moving to the next section.

Keep your solution simple. Do not introduce programming concepts or additional functionality that are unnecessary for meeting the requirements.

## Verification

Verification determines whether the completed program meets its requirements.

Run your program using different input values and compare its actual results with the expected results.

### Acceptance Test Cases

An acceptance test case describes the inputs and expected results used to determine whether a solution meets its requirements.

The following test cases assume the current calendar year is **2027**.

| **Test** | **Name** | **Age** | **Expected Result** |
| --- | --- | ---: | --- |
| 1. Typical adult age | Jordan | 25 | `Hello Jordan! You were born in 2002.` |
| 2. Different adult age | Casey | 42 | `Hello Casey! You were born in 1985.` |
| 3. Zero age | Morgan | 0 | `Hello Morgan! You were born in 2027.` |
| 4. Negative age | James | -206 | `Hello James! You were born in 2233.` |
| 5. Age greater than 100 | Conner | 509 | `Hello Conner! You were born in 1518.` |

Tests 3 through 5 are **edge cases**. Edge cases use unusual or extreme input values to check how a program behaves.

For this introductory program, apply the same calculation to all integer ages. Do not add input validation or age-range restrictions.

The expected birth years will change as the current calendar year changes.

### Automated Testing

The acceptance tests in the `tests/` folder provide an optional way to verify your program automatically.

You are not expected to understand or modify the provided test code.

If a test fails, review the corresponding requirement, correct your program, and run the test again. Do not modify the test to make your program pass.

### Instant Feedback

After constructing, debugging, and testing your program, you are encouraged to use the **2-3 Instant Feedback Tool** in D2L Brightspace for additional feedback.

Automated tests and instant feedback help you identify problems but do not replace the assignment rubric or submit your deliverable for grading.

## References

### Course Resources

* IT 140 Module Two Assignment Guidelines and Rubric (D2L Brightspace)
* zyBooks:
  * 1.3 Basic input and output
  * 1.5 Style guidelines
  * 1.13 Variables and assignments
  * 1.14 Identifiers
  * 1.16 Arithmetic expressions
  * 1.17 Python expressions
  * 2.6 Type conversions
  * 2.7 String formatting

### Supplemental Resources

* [Software Development Life Cycle (SDLC)](https://github.com/GC-STEM/soe/wiki/SDLC-Overview)
* [PEP 8 - Style Guide for Python Code](https://peps.python.org/pep-0008/)
* [PEP 257 - Docstring Conventions](https://peps.python.org/pep-0257/)
