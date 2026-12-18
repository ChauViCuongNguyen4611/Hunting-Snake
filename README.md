# Hunting Snake

A classic snake game for the Windows console, written in C++ by Team 5.

Guide the snake to eat food, grow longer and clear 5 levels. Each level adds obstacles and makes the snake faster. Background music and sound effects play during the game.

## Features

- 5 levels, each with its own obstacle layout and a higher speed
- A gate that opens when you finish a level; enter it to go to the next level
- Save and load games (up to 5 save files)
- Top 5 high-score table
- Sound effects and background music (`.wav` files played with `winmm`)

## Requirements

- Windows
- Visual Studio 2022 (platform toolset v143) with the **Desktop development with C++** workload

## Build and run

1. Open `TEAM5.sln` in Visual Studio.
2. Choose a configuration (for example `Debug | x64`) and build the solution (`Ctrl+Shift+B`).
3. Run the game (`Ctrl+F5`).

The game loads its `.wav` files and save files from the working directory. When you run it from Visual Studio, that directory is `TEAM5/`. If you run the `.exe` directly, copy the `.wav` files into the same folder as the `.exe`.

## Controls

| Key | Action |
| --- | --- |
| `W` `A` `S` `D` | Move up / left / down / right |
| `P` | Pause |
| `L` | Save the current game |
| `Esc` | Return to the menu |
| `Enter` | Select a menu item or continue |

## Menu

- **New Game**: start a new game at level 1
- **Load Game**: continue a saved game
- **High Score**: view the top 5 scores
- **About Us**: team info
- **Exit**: quit the game

## Project structure

```
TEAM5.sln            Visual Studio solution
TEAM5/
  snake.cpp          Game logic, input, save/load, high scores, main()
  graphic.cpp/.h     Console drawing: menu, board, levels, screens
  Header.h           Game logic declarations
  *.wav              Music and sound effects
  player1.txt        Sample save file
```

At runtime the game also creates:

- `FileGame.txt`: the list of save file names
- `HighScore.txt`: the high-score table
- `<name>.txt`: one file for each saved game
