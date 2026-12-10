
# 📘 Assignment: Hangman Game

## 🎯 Objective

Build a classic word-guessing game using Python strings, loops, conditionals, random selection, and user input.

## 📝 Tasks

### 🛠️ Set Up the Word and Game State

#### Description
Create the Hangman game setup, including a predefined word list and tracking variables for the selected word, attempts, and guessed letters.

#### Requirements
Completed program should:

- Randomly select a word from a predefined list.
- Track the number of incorrect guesses remaining.
- Track letters that the player has already guessed.
- Display the word using underscores for unguessed letters.

### 🛠️ Implement the Guessing and Game End

#### Description
Add the player interaction and game logic needed to reveal correct letters and finish the game.

#### Requirements
Completed program should:

- Accept one letter guess at a time from the player.
- Update the displayed progress in `_ _ _` format when a letter is guessed.
- Reduce the remaining guesses for incorrect letters.
- End when the word is guessed or no attempts remain.
- Display a clear win message or lose message.
