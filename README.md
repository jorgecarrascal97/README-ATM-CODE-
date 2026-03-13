# README-ATM-CODE-

# ATM Program - TechBank Riwi Digital

## Project Description
This project is a basic ATM program created in Python.  
The program simulates the functions of an ATM machine.  
Users can enter a password, check their balance, withdraw money, or exit the program.

The goal of this project is to practice basic Python concepts like variables, conditions, loops, and user input.

## How the Program Works

1. The program shows a welcome message.
2. The user must enter a password.
3. The system allows three attempts to enter the correct password.
4. If the password is correct, the program shows the main menu.

## Main Menu Options

The user can choose one of the following options:

### 1. Check Balance
The program shows the current account balance.

### 2. Withdraw Money
The user enters the amount of money to withdraw.  
The system checks if the balance is enough.  
- If the balance is not enough, the program shows an error message.  
- If the balance is enough, the money is withdrawn and the new balance is shown.

### 3. Exit
The program ends and shows a goodbye message.

## Variables Used

- **tries**: counts the number of password attempts.
- **maxtries**: maximum number of attempts allowed.
- **password**: the correct password to access the ATM.
- **mount**: the current account balance.

## Programming Concepts Used

This program uses basic Python concepts:

- Variables
- Input and Output
- Conditional statements (`if`, `elif`, `else`)
- Loops (`while`)
- Basic arithmetic operations

## Technologies Used

- Python   
