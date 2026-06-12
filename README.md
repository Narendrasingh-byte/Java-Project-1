# DecodeLabs Internship - Project 1: Number Game

## Description
This repository contains the implementation of Project 1: The Number Game, developed for the DecodeLabs Industrial Training program (Batch 2026). This project focuses on the fundamentals of Control Flow, User Interaction, and Defensive Engineering in Java[cite: 2].

The program runs a live loop where it generates a random number between 1 and 100, takes user guesses, and provides real-time feedback until the correct number is guessed[cite: 2].

## Features Implemented
* Stochastic Generation: Uses `java.util.Random` with a shift adjustment (`random.nextInt(100) + 1`) to pick a number from 1 to 100[cite: 2].
* Feedback Loop: Provides instant "Too High" or "Too Low" hints based on user input[cite: 2].
* Defensive Engineering: Implements a `try-catch` block handling `InputMismatchException` to prevent the program from crashing if a user enters non-integer values (like characters or strings)[cite: 2].
* Memory Buffer Clean-up: Uses `sc.nextLine()` to clear invalid inputs and prevent infinite loops[cite: 2].

## File Structure
* Main Application File: `DecodeLabs_Java_P1.java`

## How to Run the Application

1. Open your terminal or command prompt in the directory where the file is saved.
2. Compile the source file using the Java compiler:
```bash
   javac DecodeLabs_Java_P1.java