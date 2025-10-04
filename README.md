# 🎮 Tic-Tac-Toe Game

A simple console-based Tic-Tac-Toe game written in C++ for two players. ❌⭕

## 📖 Description

This is a classic Tic-Tac-Toe game where two players take turns marking spaces on a 3x3 grid. Player 1 uses 'X' and Player 2 uses '0'. The first player to get three of their marks in a row (horizontally, vertically, or diagonally) wins the game.

## ✨ Features

- 👥 Two-player gameplay
- 📝 Custom player names
- 🖼️ Visual game board display
- ✅ Input validation
- 🏆 Win detection for rows, columns, and diagonals
- 🤝 Tie game detection

## 🎯 How to Play

1. Run the program
2. Enter the name of the first player (Player 1)
3. Enter the name of the second player (Player 2)
4. Players take turns entering numbers 1-9 to place their mark:
   ```
   1 | 2 | 3
   ---------
   4 | 5 | 6
   ---------
   7 | 8 | 9
   ```
5. The game continues until:
   - A player gets three marks in a row (winner declared)
   - All spaces are filled with no winner (tie game)

## 🛠️ Compilation and Execution

### Compile
```bash
g++ tictactoe.cpp -o tictactoe
```

### Run
```bash
./tictactoe
```

## 📋 Game Rules

- Player 1 (X) always goes first
- Players must enter a number between 1-9
- Players cannot choose an already occupied space
- The game checks for a winner after each move
- Win conditions: three marks in a row horizontally, vertically, or diagonally

## 💻 Requirements

- C++ compiler (g++, clang++, or similar)
- Standard C++ library

## 🎲 Example Gameplay

```
Enter the name of the first player : 
Alice
Enter the name of the second player : 
Bob
Alice is player1 so he/she will play first 
Bob is player2 so he/she will play second 

   |   |   
 1 | 2 | 3
___|___|___
   |   |   
 4 | 5 | 6
___|___|___
   |   |   
 7 | 8 | 9
   |   |   

Alice Please Enter: 5
```

## ⚠️ Known Issues

There is a minor bug in the diagonal win detection logic that may need to be fixed for proper game functionality.

## 📄 License

Free to use and modify.
