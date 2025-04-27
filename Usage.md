# How to Use

This section explains how to run the simulation with command-line arguments.

## Command-Line Arguments

To run the program, use the following command structure:

```bash
python src/main.py [options]
```

### Available Arguments:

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

- Run in terminal (TUI) mode with a 50x50 grid, 100 steps, and a "glider" pattern:
  ```bash
  python game_of_life.py --terminal --width 50 --height 50 --steps 100 --pattern glider
  ```

- Run in graphical mode with specific speed:
  ```bash
  python game_of_life.py --graphical --speed 0.1
  ```

### Notes

- **Default Behavior**: If no arguments are provided, the program will run in terminal mode with default grid size and settings.
- **Pattern Selection**: The `-p` argument lets you choose from predefined patterns. The list of patterns can be listed by using the `-p` argument with no pattern specified. If not specified, a random pattern will be applied.
