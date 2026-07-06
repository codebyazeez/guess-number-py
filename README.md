# Guess the Number Game (Python)

A simple console-based Guess the Number game written in Python.

## Description

The program generates a random number, and the player tries to guess it. After each guess, the program provides hints indicating whether the guess is too high or too low until the correct number is found.

## Features

- Random number generation
- User input handling
- Hint system (higher/lower)
- Tracks the number of attempts

## Requirements

- Python 3.x

## How to Run

```bash
python main.py
```

Or, depending on your system:

```bash
python3 main.py
```

## Example

```text
Guess the number (1-100): 50
Too low!

Guess the number (1-100): 75
Too high!

Guess the number (1-100): 63
Congratulations! You guessed the number in 3 attempts.
```

## Project Structure

```text
Guess-the-Number/
│── main.py
│── README.md
```

## Concepts Used

- Variables
- Loops (`while`)
- Conditional statements (`if`, `elif`, `else`)
- Functions (if implemented)
- Random number generation using the `random` module
- User input with `input()`
