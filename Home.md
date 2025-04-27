# Table of Contents

* [config](#config)
  * [Config](#config.Config)
    * [\_\_init\_\_](#config.Config.__init__)
    * [dictionarize](#config.Config.dictionarize)
* [game](#game)
  * [Game](#game.Game)
    * [\_\_init\_\_](#game.Game.__init__)
    * [apply\_pattern](#game.Game.apply_pattern)
    * [random\_position](#game.Game.random_position)
    * [get\_neighbors](#game.Game.get_neighbors)
    * [apply\_rules](#game.Game.apply_rules)
    * [print\_tui](#game.Game.print_tui)
    * [step\_tui](#game.Game.step_tui)
    * [run\_tui](#game.Game.run_tui)
    * [setup\_gui](#game.Game.setup_gui)
    * [draw\_gui](#game.Game.draw_gui)
    * [step\_gui](#game.Game.step_gui)
    * [run\_gui](#game.Game.run_gui)
    * [main](#game.Game.main)
* [cli](#cli)
  * [Command Line Arguments](#cli.arguments)

<a id="config"></a>

# config

<a id="config.Config"></a>

## Config Objects

```python
class Config()
```

<a id="config.Config.__init__"></a>

#### \_\_init\_\_

```python
def __init__(test_args=None)
```

Initializes the Config class with optional command-line arguments.

**Arguments**:

  test_args (list, optional):
  A list of arguments to be parsed by the library pytest. Default is None.

<a id="config.Config.dictionarize"></a>

#### dictionarize

```python
def dictionarize()
```

Converts configuration parameters into a dictionary.

**Returns**:

- `dict` - Dictionary of config attributes and values.

<a id="game"></a>

# game

<a id="game.Game"></a>

## Game Objects

```python
class Game()
```

<a id="game.Game.__init__"></a>

#### \_\_init\_\_

```python
def __init__(**config)
```

Initializes the Game class with configuration parameters and sets up the game grid.

**Arguments**:

  **config:
  Keyword arguments unpacked from a configuration dictionary.

<a id="game.Game.apply_pattern"></a>

#### apply\_pattern

```python
def apply_pattern()
```

Applies the selected pattern to the grid, accounting for rotation.

<a id="game.Game.random_position"></a>

#### random\_position

```python
def random_position()
```

Fills section of the grid with randomly placed live cells.

<a id="game.Game.get_neighbors"></a>

#### get\_neighbors

```python
def get_neighbors()
```

Computes and stores count of live neighbors for every cell in the grid.

<a id="game.Game.apply_rules"></a>

#### apply\_rules

```python
def apply_rules()
```

Applies simulation rules to all cells and updates the grid accordingly.

<a id="game.Game.print_tui"></a>

#### print\_tui

```python
def print_tui()
```

Prints the current grid state in the terminal.

<a id="game.Game.step_tui"></a>

#### step\_tui

```python
def step_tui()
```

Performs one step of simulation in the terminal.

<a id="game.Game.run_tui"></a>

#### run\_tui

```python
def run_tui()
```

Runs the simulation in the terminal.

<a id="game.Game.setup_gui"></a>

#### setup\_gui

```python
def setup_gui()
```

Sets up the graphical user interface using PyGame.

<a id="game.Game.draw_gui"></a>

#### draw\_gui

```python
def draw_gui()
```

Draws the current state of the grid to the graphical window.

<a id="game.Game.step_gui"></a>

#### step\_gui

```python
def step_gui()
```

Performs one step of simulation in the graphical window.

<a id="game.Game.run_gui"></a>

#### run\_gui

```python
def run_gui()
```

Runs the simulation in the graphical window.

<a id="game.Game.main"></a>

#### main

```python
def main()
```

Main entry point for the simulation.
Switches between text and graphical version of the simulation.

<a id="cli"></a>

# Command Line Arguments

This section describes the available command-line arguments for running the **Conway's Game of Life** simulation. The arguments control various aspects of the simulation, including switching between terminal-based and graphical user interface modes, configuring grid size, speed, and more.

<a id="cli.arguments"></a>

## Arguments

The following command-line arguments can be passed when running the program:

```bash
python game_of_life.py [options]
```

| Argument           | Description |
|--------------------|-------------|
| `-t`, `--terminal`, `--tui` | Runs the simulation in the terminal-based user interface (TUI) mode. |
| `-g`, `--graphical`, `--gui` | Runs the simulation in the graphical user interface (GUI) mode. |
| `-x`, `--width` | Specifies the width of the grid (integer). |
| `-y`, `--height` | Specifies the height of the grid (integer). |
| `-s`, `--speed` | Sets the simulation speed (float, representing the time delay between steps). |
| `-n`, `--steps` | Specifies the number of steps the simulation should run (integer). |
| `-r`, `--rotate` | Rotates the pattern by the specified degree (integer). |
| `-p`, `--pattern` | Specifies the pattern to use for the initial grid configuration. Available patterns are listed in the program. |

### Example Usage

```bash
# Run in terminal (TUI) with a 50x50 grid, 100 steps, and a pattern
python game_of_life.py --terminal --width 50 --height 50 --steps 100 --pattern glider

# Run in graphical mode with a specific speed
python game_of_life.py --graphical --speed 0.1
```

### How Arguments Are Processed

The program uses the Python `argparse` library to handle command-line arguments. Here’s a breakdown of the argument parsing:

```python
import argparse

parser = argparse.ArgumentParser(description="Conway's Game of Life")
parser.add_argument("-t", "--terminal", "--tui", action="store_true")
parser.add_argument("-g", "--graphical", "--gui", action="store_true")
parser.add_argument("-x", "--width", type=int, help="Width of the grid")
parser.add_argument("-y", "--height", type=int, help="Height of the grid")
parser.add_argument("-s", "--speed", type=float, help="Speed of the simulation")
parser.add_argument("-n", "--steps", type=int, help="Number of steps to run")
parser.add_argument("-r", "--rotate", type=int, help="Rotation angle of the pattern")
parser.add_argument("-p", "--pattern", choices=patterns.keys(), nargs="?", help="Pattern to use")
parsed_args = parser.parse_args(args)
```

1. **Terminal Mode**: If the `-t` or `--terminal` argument is provided, the program will run in the terminal-based user interface.
2. **Graphical Mode**: If the `-g` or `--graphical` argument is provided, the program will run in the graphical user interface (GUI) mode.
3. **Grid Dimensions**: The `-x` and `-y` arguments allow users to specify the width and height of the grid.
4. **Simulation Speed**: The `-s` argument controls how fast the simulation runs (lower values result in faster simulations).
5. **Steps**: The `-n` argument defines how many steps the simulation should take.
6. **Pattern**: The `-p` argument allows users to choose from a predefined list of patterns (e.g., "glider", "blinkers", etc.).

### Notes

- **Default Behavior**: If no arguments are specified, the program will default to running in graphical mode with the default grid size and settings.
- **Pattern Selection**: The `-p` argument can be used to load specific predefined patterns from the `patterns` dictionary. If no pattern is provided, a random pattern will be used.
