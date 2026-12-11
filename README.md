# python-hangman-game
# Hangman Game – Python

## Project Description
Hangman is a simple text-based word guessing game developed using Python. In this game, the computer randomly selects a word from a predefined list of five words, and the player has to guess the word one letter at a time.

The player is allowed a maximum of **6 incorrect guesses**. The game ends when the player guesses the complete word correctly or uses all six incorrect attempts.

## Objectives
- To develop a simple word guessing game using Python.
- To understand the use of loops and conditional statements.
- To practice working with strings and lists.
- To use the random module for selecting words.

## Technologies Used
- **Programming Language:** Python
- **Module:** Random
- **Platform:** Python IDLE / VS Code / PyCharm / Terminal

## Features
- Random selection of words from a list of five predefined words.
- Allows the player to guess one letter at a time.
- Maximum of 6 incorrect guesses.
- Displays correctly guessed letters.
- Prevents repeated guesses.
- Displays a winning or losing message.

## Python Concepts Used
1. Random Module
2. While Loop
3. If-Else Statements
4. Strings
5. Lists
6. For Loop
7. User Input and Output

## How to Run the Program

**Step 1:** Install Python on your computer.

**Step 2:** Save the Python program in a file named `hangman.py`.

**Step 3:** Open Terminal or Command Prompt.

**Step 4:** Navigate to the folder containing the Python file.

**Step 5:** Run the following command:

```bash
python hangman.py
```

## How to Play
1. Run the Python program.
2. The computer randomly selects a hidden word.
3. Enter one alphabet at a time.
4. If the letter is correct, it will appear in the word.
5. If the letter is incorrect, one attempt will be deducted.
6. Guess the complete word within 6 incorrect attempts to win.

## Project Structure

```text
Hangman-Game/
│
├── hangman.py
│
└── README.md
```

## Sample Output

```text
================================
       WELCOME TO HANGMAN
================================
Guess the hidden word one letter at a time.
You have 6 incorrect attempts.

Word: _ _ _ _ _ _

Incorrect guesses: 0 / 6

Enter a letter: p
Correct guess!

Word: p _ _ _ _ _

Incorrect guesses: 0 / 6
```

## Expected Result
The program successfully runs a text-based Hangman game. The player can guess a randomly selected word, and the program displays whether the player wins or loses based on the number of incorrect guesses.

## Conclusion
This project helped in understanding basic Python programming concepts such as loops, conditional statements, strings, lists, and random selection. It provides a simple and interactive way to practice Python programming.

---
**Project Name:** Hangman Game  
**Language:** Python  
**Task:** Task 1 – Python Programming Task List
