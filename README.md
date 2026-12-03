
# My First Gradio Calculator

## Project Description

My First Gradio Calculator is a simple interactive web-based calculator developed using Python and Gradio.

This application allows users to enter two numbers, select a mathematical operation, and calculate the result through a user-friendly web interface.

The calculator supports Addition, Subtraction, Multiplication, and Division. It also includes input validation to handle missing numbers and prevents division by zero.

This project demonstrates how Python functions can be connected to interactive UI components using Gradio Blocks.

## Features

- Enter two numbers using number input fields
- Select a mathematical operation using a dropdown menu
- Perform addition
- Perform subtraction
- Perform multiplication
- Perform division
- Handle missing number inputs
- Prevent division by zero
- Display the calculation result
- Clear input fields and results using the Clear button
- Interactive and user-friendly interface

## Technologies Used

- Python
- Gradio

## Project Structure

    My-First-Gradio-Calculator/
    |
    |-- calculator.py
    |-- requirements.txt
    |-- README.md

## Installation and Setup

### Step 1: Install Python

Download and install Python from:

https://www.python.org/downloads/

### Step 2: Clone the Repository

    git clone https://github.com/your-username/My-First-Gradio-Calculator.git

### Step 3: Navigate to the Project Folder

    cd My-First-Gradio-Calculator

### Step 4: Install Gradio

    pip install gradio

### Step 5: Run the Application

    python calculator.py

### Step 6: Open the Application

After running the program, Gradio generates a local URL.

Open the URL in your web browser to access the calculator.

Example:

    http://127.0.0.1:7860

## How to Use

1. Open the calculator application.
2. Enter the first number.
3. Enter the second number.
4. Select the required operation from the dropdown menu.
5. Click the Calculate button.
6. View the result in the Calculation Result field.
7. Click the Clear button to reset the input fields and result.

## Supported Operations

| Operation | Description |
|---|---|
| Addition | Adds two numbers |
| Subtraction | Subtracts the second number from the first |
| Multiplication | Multiplies two numbers |
| Division | Divides the first number by the second |

## Error Handling

- If either number is missing, the application displays a message asking the user to enter both numbers.
- If the second number is zero during division, the application displays a message preventing division by zero.

## Learning Outcomes

- Understand Python functions and conditional statements
- Learn how to use Gradio Blocks
- Create interactive web-based applications
- Understand Gradio input and output components
- Learn button click event handling
- Connect Python functions with UI components
- Implement basic input validation and error handling

## Future Enhancements

- Add percentage calculation
- Add square and square root operations
- Display calculation history
- Improve UI design with custom themes
- Add scientific calculator functionality

## Author

Sindhuja K

This project is created for educational and learning purposes.
