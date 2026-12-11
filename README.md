# Pac-Man search algorithms

Search algorithms that guide Pac-Man through a maze to the goal, built on the UC Berkeley CS188 Pac-Man framework. This
was the final project of an Artificial Intelligence university course (January 2024). The search functions are in
`code/search.py`; the rest of `code/` is the course's starter code. The report is in Persian.

## Algorithms
| Name in the code | Algorithm | Frontier |
|---|---|---|
| `dfs` | Depth-first search | Stack |
| `bfs` | Breadth-first search | Queue |
| `ucs` | Uniform-cost search | Priority queue ordered by path cost |
| `gs` | Greedy search | Priority queue ordered by the heuristic |
| `astar` | A* search | Priority queue ordered by path cost + heuristic |

All five are graph searches: each state is expanded at most once. The heuristic is the Manhattan distance to the goal.

## Run
Needs Python 3 with tkinter.
```
cd code
python pacman.py -l mediumMaze -p SearchAgent -a fn=bfs
```
For `fn`, use `dfs`, `bfs`, `ucs`, `gs,heuristic=manhattanHeuristic` or `astar,heuristic=manhattanHeuristic`. The other
mazes are `tinyMaze` and `bigMaze` (add `-z .5` to make the window smaller).

## Results
Path cost / nodes expanded on each maze:

| Algorithm | tinyMaze | mediumMaze | bigMaze |
|---|---|---|---|
| DFS | 10 / 15 | 130 / 146 | 210 / 390 |
| BFS | 8 / 15 | 68 / 269 | 210 / 620 |
| UCS | 8 / 15 | 68 / 269 | 210 / 620 |
| Greedy | 8 / 8 | 74 / 78 | 210 / 466 |
| A* | 8 / 14 | 68 / 221 | 210 / 549 |

Every step costs 1, so BFS, UCS and A* find the shortest path. DFS and greedy search may not.

## Screenshots
From the report, on mediumMaze. The red squares are the states the search expanded, and the yellow line is the path
Pac-Man took.

BFS:

![BFS on mediumMaze](images/bfs.png)

DFS:

![DFS on mediumMaze](images/dfs.png)

Uniform-cost search:

![UCS on mediumMaze](images/ucs.png)

Greedy search:

![Greedy search on mediumMaze](images/greedy.png)

A*:

![A* on mediumMaze](images/astar.png)

## Report
`report/Final Project Report - Negar Pahlevanzadeh.pdf` (in Persian, 21 pages) explains `search.py` and goes through each
algorithm with screenshots.

## Limits
- Only the search algorithms were part of this project. The corners, food and closest-dot problems in
  `code/searchAgents.py` are still the starter code, so their commands stop with "Method not implemented".
- A* and greedy search use `manhattanHeuristic` by default, which reads `problem.goalState`. This works on the mazes
  above but not on problems without one goal position. For this reason the course autograder (`code/autograder.py`)
  passes questions 1 and 2 (DFS and BFS) and fails question 3 (A*).
- The autograder imports `imp` and `cgi`, which newer Python versions removed, so it needs Python 3.11 or older.

## Credits
The Pac-Man framework, the mazes and the autograder are from the UC Berkeley CS188 Pac-Man AI projects,
http://ai.berkeley.edu. They were created by John DeNero and Dan Klein, and the student-side autograding was added by
Brad Miller, Nick Hay and Pieter Abbeel. Their license notice is kept at the top of each file.
