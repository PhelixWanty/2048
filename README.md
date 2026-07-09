# 2048 Game (Pygame)

A Python implementation of the classic **2048 puzzle game** built using the **Pygame** library. The game features tile movement, merging mechanics, animations, win/loss detection, and a graphical user interface.

## Gameplay

The goal of 2048 is to combine numbered tiles until you create a tile with the value **2048**.

* Use the arrow keys to move tiles:

  * Left Arrow
  * Right Arrow
  * Up Arrow
  * Down Arrow
* Tiles with the same value merge together when they collide.
* After every successful move, a new tile appears.
* The game ends when:

  * You create a **2048 tile** → You win!
  * The board is full and no more merges are possible → You lose!

## Features

* Classic 4x4 2048 board layout
* Smooth tile movement animations
* Random tile generation
* Tile color progression based on value
* Collision detection and merging system
* Win and loss conditions
* Adjustable FPS-based movement system
* Simple graphical interface using Pygame

## Requirements

Before running the game, make sure you have Python installed.

Required library:

* `pygame`

Install Pygame using pip:

```bash
pip install pygame
```

## How to Run

1. Clone or download this repository.

2. Navigate to the project directory:

```bash
cd path/to/project
```

3. Run the game:

```bash
python main.py
```

The game window will open and you can begin playing.

## Project Structure

```text
2048-Pygame/
│
├── main.py        # Main game source code
└── README.md      # Project documentation
```

## Code Overview

### Tile Class

The `Tile` class represents each numbered tile on the board.

It handles:

* Tile value
* Position tracking
* Color selection
* Drawing tiles
* Movement updates

### Board System

The game uses a 4x4 grid:

```python
ROWS = 4
COLS = 4
```

Each tile is stored in a dictionary using its row and column position as a key.

Example:

```python
tiles["12"]
```

represents the tile located at:

* Row: 1
* Column: 2

### Movement System

The `move_tiles()` function controls:

* Tile movement direction
* Collision detection
* Merging tiles
* Updating board positions
* Adding new tiles after moves

Supported directions:

```text
left
right
up
down
```

### Win/Loss Detection

The game checks the following conditions.

Winning condition:

```python
tile.value == 2048
```

Losing condition:

* The board contains 16 tiles
* No adjacent tiles can merge

## Customization

You can modify the game settings in the constants section.

### Change Window Size

```python
WIDTH, HEIGHT = 800, 880
```

### Change Movement Speed

```python
MOVE_VEL = 20
```

### Change Frame Rate

```python
FPS = 60
```

### Change Board Size

```python
ROWS = 4
COLS = 4
```

## Possible Improvements

Future additions could include:

* Score tracking
* Restart button
* Sound effects
* Start menu
* High score saving
* Better animations
* Mobile controls
* Different board sizes

## License

This project is open-source and available for educational and personal use.

## Credits

Inspired by the original **2048 game** created by Gabriele Cirulli.

Built with:

* Python
* Pygame
