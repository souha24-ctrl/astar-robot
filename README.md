# astar-robot
# A* Robot Pathfinding

Google Colab notebook that finds the shortest path for a robot on a grid using the A* algorithm.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/souha24-ctrl/astar-robot/blob/main/exMIR.ipynb)

## Features

- f(n) = g(n) + h(n), with h(n) = Euclidean distance to the goal
- 8-directional moves: cost 1 (horizontal/vertical), √2 (diagonal)
- Dynamic grid size, obstacles, start and goal
- Two modes, set with `MODE`:
  - `aleatoire`: everything is random at each run, and a path is guaranteed
  - `manuel`: the user enters the grid, obstacles, start and goal (format `row,column`, starting at 0)

## Run

1. Click the **Open in Colab** badge above.
2. Set `MODE` in the first cell.
3. Run all cells (Runtime → Run all).

No installation is needed: numpy and matplotlib are already available in Colab.

## Notes

- The Euclidean heuristic never overestimates the real cost, so the path is optimal.
- Diagonal moves cannot cut the corner of an obstacle.
