# Hanoi Tower Solver

A Python implementation of the Tower of Hanoi puzzle.

![Game Interface](./docs/game.png)

Play the game yourself or let one of the two solvers move the disks from rod **A** to rod **C**.

## Requirements

The project was created for **Python 3.11.4**.

## Setup and run

### Using the Makefile

Set up the virtual environment and install dependencies:

```bash
make setup
```

Start the program:

```bash
make run
```

### Using a terminal

Create and activate a virtual environment, install the dependencies, and start the program:

```bash
python3 -m venv venv
. venv/bin/activate
pip install -r requirements.txt
python main.py
```

## Running the program

Enter the number of disks (at least 3), then choose an execution mode:

1. **User game** — move disks yourself. Enter moves as `A-C` to move the top disk from rod A to rod C. A larger disk cannot be placed on a smaller disk.
2. **Algorithm solution** — have the general solver find a solution.
3. **Optimized algorithm solution** — have the recursive solver find a solution.

The program displays the solution and the time taken for either solver. The manual game reports the number of moves when solved.

![Execution mode selection](./docs/exec-type.png)

### Play manually

The board shows the disks on rods A, B, and C and prompts for a move in `origin-destination` format.

![Initial board and move prompt](./docs/user-move-input.png)

This example finishes the three-disk game in seven moves.

![Manual game completion](./docs/game-solved-by-user.png)

### Solver approaches

Both solvers start with all disks on rod A and move them to rod C.
The general algorithm searches legal board states breadth-first, skipping moves that immediately undo the previous move.
This finds a shortest solution, but may explore many alternatives and use substantial time and memory as the disk count grows.

The optimized algorithm uses the classic recursive Hanoi strategy:
move the smaller disks to the spare rod, move the largest disk to the destination, then move the smaller disks onto it.
It constructs the solution directly instead of searching alternatives, producing the minimum `2^n - 1` moves for `n` disks.

Solver states are printed as strings.
Each character represents one disk, from smallest to largest: `1` means rod A, `2` means rod B, and `3` means rod C.
Arrows show the progression from one board state to the next. For three disks, both solvers produce the same seven-move solution:

![General algorithm solution](./docs/game-solved-by-alg.png)

![Optimized algorithm solution](./docs/game-solved-by-opt-alg.png)
