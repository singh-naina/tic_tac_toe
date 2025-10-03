# Tic-Tac-Toe Game

A simple console-based Tic-Tac-Toe game implementation in C++.

## Description

This is a two-player Tic-Tac-Toe game that runs in the terminal. Players take turns marking spaces on a 3x3 grid, with Player 1 using 'x' and Player 2 using '0'. The first player to get three marks in a row (horizontally, vertically, or diagonally) wins the game.

## Features

- Two-player gameplay
- Custom player names
- Visual game board display
- Input validation
- Win detection for rows, columns, and diagonals
- Draw/tie detection
- Turn-based system

## How to Play

### Compilation

```bash
g++ tic_tac_toe.cpp -o tic_tac_toe
```

### Running the Game

```bash
./tic_tac_toe
```

### Game Flow

1. Enter the name for Player 1 (plays as 'x')
2. Enter the name for Player 2 (plays as '0')
3. Players take turns entering numbers 1-9 to place their mark
4. Numbers correspond to board positions:

```
1 | 2 | 3
---------
4 | 5 | 6
---------
7 | 8 | 9
```

### Winning

- Get three of your marks in a row (horizontal, vertical, or diagonal)
- If all spaces are filled with no winner, the game ends in a draw

## Game Rules

- Player 1 ('x') always goes first
- Players must choose an empty space (1-9)
- Invalid inputs or occupied spaces will prompt for re-entry
- The game ends when a player wins or all spaces are filled

## Code Structure

- `functionOne()` - Displays the game board
- `functionTwo()` - Handles player input and token placement
- `functionThree()` - Checks for win conditions or draw
- `main()` - Manages game initialization and main game loop

## Requirements

- C++ compiler (g++, clang++, etc.)
- Standard C++ library

## Example Gameplay

```
Enter the name of the first player:
Alice
Enter the name of the second player:
Bob
Alice is player1 so he/she will play first
Bob is player2 so he/she will play second

    |     |
  1 |  2  |  3
____|_____|____
    |     |
  4 |  5  |  6
____|_____|____
    |     |
  7 |  8  |  9
    |     |

Alice Please Enter: 5
...
```

## License

Free to use and modify.

## Contributing

Feel free to fork this project and submit pull requests for any improvements.
