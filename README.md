# Number Guessing Game

A simple beginner-friendly Python game where the computer generates a random number, and the player tries to guess it.

## How It Works

1. Enter the maximum number for the guessing range.
2. The program generates a random number between `0` and the chosen maximum.
3. Enter your guesses.
4. The game gives hints if your guess is too high or too low.
5. The game ends when you guess the correct number.
6. Your total number of guesses is displayed.

## Concepts Used

* Python
* `random` module
* Variables
* `input()`
* `if-elif-else`
* `while` loop
* Type conversion
* `.isdigit()`
* Basic error handling
* User input validation

## How to Run

Make sure Python is installed, then run:

```bash
python main.py
```

## Example

```text
Type a number: 50
Make a guess: 25
You were below the number, Think bigger!
Make a guess: 40
You were above the number, Go down bro!
Make a guess: 35
Hurrryyyy!!! You got the number!
You WON in 3 guesses
```

## Purpose

This project was created as a beginner Python project to practice **loops, conditionals, user input, validation, and the `random` module**.
