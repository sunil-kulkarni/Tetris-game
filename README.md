# Tetris Game

## Overview
A classic Tetris game built with Python using Tkinter for the GUI. Features include score tracking, level progression, and a score card display.

## Features

* Classic Tetris Gameplay: 7 different tetromino shapes (O, L, J, Z, T, S, I)
* Score System: Earn points by clearing lines with multipliers based on level
* Progressive Difficulty: Game speed increases as you level up
* Real-time Timer: Track your gameplay duration
* Score Card: View detailed statistics at any time

Requirements
```bash
pip install -r requirements.txt
```

## How to Play
```bash
python3 tetris.py
```

### Controls

* Left Arrow (←): Move piece left
* Right Arrow (→): Move piece right
* Down Arrow (↓): Move piece down faster
* Up Arrow (↑): Rotate piece

## Objective

Clear horizontal lines by filling them completely with blocks
Survive as long as possible without letting blocks reach the top
Earn higher scores by clearing multiple lines at once

## Scoring System
Lines ClearedBase Points1 line40 points2 lines100 points3 lines300 points4 lines1200 points
Note: Points are multiplied by (current level + 1)
Game Mechanics
Field Dimensions

Width: 10 blocks
Height: 20 blocks

### Level Progression

Advance one level for every 10 lines cleared
Game speed increases by 34% per level (0.66 multiplier)

### Tetromino Shapes
The game includes all 7 classic tetromino pieces:

* O-piece (Square): 2×2 block
* I-piece (Line): 4×1 block
* T-piece: T-shaped
* L-piece: L-shaped
* J-piece: Reverse L-shaped
* S-piece: S-shaped
* Z-piece: Z-shaped

### Game Over

* The game ends when a new piece cannot be placed at the top
* Press the Up Arrow to restart
* Click Score Card button to view final statistics