# Snake Portals: Search Algorithms

First computer assignment of the Artificial Intelligence course at the University of Tehran (Spring 2026).

The snake has to eat all the apples on a map with walls, portals and wrap-around edges.
The goal is to find a sequence of moves that does it, using different search algorithms.

## What is implemented

- State definition and the `next_state` function (portals, walls, wrap-around, growing and self-collision)
- BFS, DFS and IDS
- A* and weighted A* with four heuristics: `heuristic_manhattan_closest`, `heuristic_apple_count`, `heuristic_combined` and `heuristic_balanced`

The answers to the assignment questions are written in the notebook, next to the related section.

## Results

Results of all the algorithms on `map09` (the UI of the game is in Persian):

![Results on map09](images/results_map09.png)

## How to run

```bash
pip install -r requirements.txt
jupyter notebook snake_portals.ipynb
```

Run the cells in order. The last cell starts a local WebSocket server and opens `index.html` in the browser,
where you can choose a map, an algorithm and a heuristic and watch the snake follow the solution.

## Files

- `snake_portals.ipynb`: my implementation and the answers to the questions
- `game.py`: game engine (provided by the course)
- `index.html`: game UI (provided by the course)
- `maps/`: test maps

## License

MIT, see `LICENSE`. It covers my code only, not the course files `game.py`, `index.html` and `maps/`.
