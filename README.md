# Number Guessing Game

A simple **Python Number Guessing Game** built to practice fundamental Python programming concepts.

The game generates a random number within a user-defined range. The player keeps guessing until they find the correct number, while the game provides hints and tracks the number of attempts.

## Features

* User-defined number range
* Random number generation
* Input validation
* Hints for guesses that are too high or too low
* Attempt counter
* Final score displayed
* Simple terminal-based interface

## How It Works

1. Enter the maximum number for the range.
2. The program generates a random number between `0` and the chosen number.
3. Enter your guess.
4. The game tells you whether your guess is above or below the random number.
5. Continue guessing until you find the correct number.
6. The total number of guesses is displayed.

## Technologies & Concepts Used

* **Python 3**
* `random` module
* `input()`
* Variables
* `if` / `else` statements
* `while` loop
* `.isdigit()` method
* Type conversion using `int()`
* Basic input validation

## How to Run

### 1. Clone the repository

```bash
git clone https://github.com/shweshd/Number-Guessing-Game
```

### 2. Open the project folder

```bash
cd Number-Guessing-Game
```

### 3. Run the game

```bash
python main.py
```

On some systems, you may need:

```bash
python3 main.py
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

## Project Structure

```text
Number-Guessing-Game/
│
├── main.py
└── README.md
```

### `main.py`

Contains the complete Python Number Guessing Game.

### `README.md`

Contains the project documentation and instructions.

## What I Learned

This project helped me practice:

* Taking user input with `input()`
* Validating user input
* Using `if` / `else` statements
* Using `while` loops
* Generating random numbers
* Comparing numbers
* Updating variables with `+=`
* Type conversion using `int()`
* Building a simple command-line application


## Author

**Shwesh Dubey**

This project was created as part of my journey learning **Python and software development**.
