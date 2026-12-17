# SudokuAI

A Python desktop app that lets you play Sudoku or watch the computer solve it one move at a time. The goal is to place the digits **1 to 9** exactly once in each row, column and 3×3 box.

![SudokuAI desktop app](preview.png)

## Try it on your computer

You need Git, Python and a desktop display. The commands below use Python 3.12 on macOS or Linux.

```bash
git clone https://github.com/kesava-bobbili/SudokuAI.git
cd SudokuAI
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python main.py
```

On Windows, use `py -3.12 -m venv .venv` and `.venv\Scripts\activate.bat` in Command Prompt for the two environment steps.

1. Start with a fresh board and click **SOLVE** to watch the numbers appear.
2. To play by hand, click a blank cell and press **1–9**. Use **Backspace** to clear a mistake.
3. Close the window and run `python main.py` again for a new puzzle.

## How the solver works

Imagine an empty cell where only **2** and **7** fit. The solver tries **2** first. If a later cell has no possible digit, the solver goes back, erases its guess and tries **7**. This is called **backtracking**. You can watch those guesses and corrections on the board.

## Where to look in the code

| File | What it does |
| --- | --- |
| [generator.py](generator.py) | Shuffles a valid Sudoku pattern and removes 45 numbers to make a puzzle. |
| [solver.py](solver.py) | Finds a blank cell, checks the row, column and box, then tries digits recursively. |
| [main.py](main.py) | Draws the board with Pygame, handles the mouse and keyboard, and shows the timer and solving animation. |

The generator starts from a valid solution. It does not check whether that solution is unique.

## Author

Kesava Bobbili
