# 2048

A desktop recreation of the classic [2048](https://github.com/gabrielecirulli/2048) sliding-tile puzzle, built with Python and Pygame. Combine matching tiles on a 4 × 4 board to reach the 2048 tile.

## Features

- Color-coded numbered tiles and a graphical game board.
- Keyboard-controlled movement in all four directions.
- Tile sliding and merging, with randomly generated 2 and 4 tiles.
- Lightweight implementation using Python and Pygame.

## Getting started

**Requirements:** Python 3, Git, and Pygame.

Clone the repository, install the dependency, and start the game:

```bash
git clone https://github.com/MajorUnfazed/2048.git
cd 2048
python -m pip install pygame
python 2048/main.py
```

If your system uses `python3` instead of `python`, substitute it in the commands above.

## How to play

| Key | Action |
| --- | --- |
| ↑ | Slide tiles up |
| ↓ | Slide tiles down |
| ← | Slide tiles left |
| → | Slide tiles right |

The board starts with two random tiles. Matching tiles merge into a tile of twice their value when moved together. Aim to create a tile with the value **2048**. Close the game window to exit.

## Project structure

```text
2048/
├── README.md
└── 2048/
    ├── main.py     # Game logic, rendering, and event loop
    └── stable.txt  # Alternate version of the game source
```

## Current limitations

This is a minimal implementation. Scoring, restart controls, and explicit win/game-over screens are not implemented. A new tile may appear even when a move does not change the board, and tile colors are defined only up to 2048.

## Acknowledgements

Inspired by the original 2048 game by Gabriele Cirulli.
