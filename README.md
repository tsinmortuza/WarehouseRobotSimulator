# Warehouse Robot Simulator

A robot collects items in a 10×10 warehouse, avoiding obstacles.

**Live demo:** https://tsinmortuza.github.io/WarehouseRobotSimulator/

## Data structures and algorithms
| Used | For |
|---|---|
| AVL tree | Inventory, looked up by item ID |
| Vector | Pending tasks |
| BFS | Shortest route around obstacles |
| Greedy | Pick the task with the shortest route next |
| Stack | Backtracking |
| Linked list | Movement history |
| Stack-based traversal (DFS) | Exploring reachable cells |

## Run the C++ version
    g++ -std=c++17 *.cpp -o sim
    ./sim

Insert items (option 1), add tasks by item ID (3), then process them (4). Coordinates are row, column, from 0 to 9.

The live demo is a JavaScript version of the same routing logic, in `docs/index.html`.

## Limitations
Greedy selection does not guarantee the shortest total trip. Data is not saved between runs.
