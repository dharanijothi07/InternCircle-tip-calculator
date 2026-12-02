# Tip Calculator – Flutter App Development

## Project Overview

The Tip Calculator is a beginner-level mobile application developed using Flutter and Dart. It helps users calculate restaurant bills, add tips, and split the total amount equally among multiple people.

The application provides an interactive interface where results update automatically whenever the user changes the bill amount, tip percentage, or number of people.

## Project Objectives

- Build an interactive tip calculator using Flutter.
- Understand StatefulWidget and setState.
- Learn to read and validate user input.
- Implement a tip percentage slider.
- Calculate and display bill amounts accurately.

## Features

1. **Bill Amount Input** – Enter the restaurant bill amount using a text field.
2. **Tip Percentage Slider** – Select a tip percentage between 0% and 30%.
3. **People Counter** – Increase or decrease the number of people using plus and minus buttons.
4. **Live Calculation** – Automatically update results whenever the input changes.
5. **Tip Amount** – Display the calculated tip amount.
6. **Total Bill** – Display the bill amount including the tip.
7. **Per-Person Amount** – Calculate how much each person needs to pay.
8. **Input Validation** – Handle empty and invalid inputs safely.

## UI Design

The application uses a premium **Black and Gold Theme**.

- Matte black background
- Dark charcoal cards
- Gold-colored buttons and slider
- Elegant gold typography
- Highlighted bill summary section

## Technologies Used

- Flutter
- Dart
- Material Design

## Calculation Logic

**Tip Amount**

Tip = Bill Amount × Tip Percentage / 100

**Total Bill**

Total = Bill Amount + Tip Amount

**Amount Per Person**

Per Person = Total Bill / Number of People

## Sample Test Case

| Input | Value |
|---|---:|
| Bill Amount | 1000 |
| Tip Percentage | 10% |
| Number of People | 4 |
| Tip Amount | 100.00 |
| Total Bill | 1100.00 |
| Amount Per Person | 275.00 |

## Testing

The following test cases are checked:

- Entering a bill amount updates the results.
- Changing the tip percentage updates calculations.
- Increasing and decreasing the people count works correctly.
- The people count never goes below 1.
- Empty or invalid input does not crash the application.
- Results are displayed with two decimal places.

## Learning Outcomes

- Understanding StatefulWidget and setState.
- Reading text input safely using double.tryParse.
- Working with Flutter Slider and IconButton widgets.
- Performing calculations using Dart.
- Formatting numerical values using toStringAsFixed(2).

## Project Information

**Project Name:** Tip Calculator

**Project Number:** Project 02

**Domain:** App Development

**Difficulty Level:** Beginner

**Estimated Duration:** About 4 Hours

**Platform:** Flutter / DartPad

**Project Guide:** InternCircle

## Developer

Dharani J

---

This project was developed as part of the InternCircle App Development learning program.
