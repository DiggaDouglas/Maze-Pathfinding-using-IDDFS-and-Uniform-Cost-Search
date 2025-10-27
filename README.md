# Maze Pathfinding using IDDFS and Uniform Cost Search



## Overview

This project demonstrates two classic pathfinding algorithms—Iterative Deepening Depth-First Search (IDDFS) and Uniform Cost Search (UCS)—applied to maze solving. The algorithms are implemented in a Jupyter Notebook (`iddfs,ucs.ipynb`) for interactive exploration and visualization.

- **IDDFS**: Combines the space efficiency of Depth-First Search with the optimality of Breadth-First Search by progressively deepening the search limit.
- **UCS**: Finds the least-cost path in a weighted graph (maze) using a priority queue, guaranteeing optimality if all costs are non-negative.

## Features
- Visualizes maze structure and solution paths.
- Compares performance and results of IDDFS and UCS.
- Easy to modify for custom mazes or different start/end points.

## How to Run Locally

1. **Install Python**
   - Download and install Python 3.7 or newer from [python.org](https://www.python.org/downloads/).

2. **Install Jupyter Notebook**
   - Open PowerShell and run:
     ```powershell
     pip install notebook
     ```

3. **Install Required Packages**
   - If your notebook uses additional packages (e.g., `numpy`, `matplotlib`), install them:
     ```powershell
     pip install numpy matplotlib
     ```

4. **Open the Notebook**
   - Navigate to the project folder in PowerShell:
     ```powershell
     cd "c:\Users\emman\OneDrive\Desktop\AI,Labs and projects\Maze Pathfinding using IDDFS and Uniform Cost Search"
     jupyter notebook
     ```
   - In the browser, open `iddfs,ucs.ipynb`.

5. **Run the Notebook**
   - Execute cells in order to see maze generation, algorithm execution, and visualizations.

## Customization
- Modify maze parameters or algorithm settings directly in the notebook cells.
- Add new mazes or change start/end points for experimentation.
 


## License
This project is licensed under the MIT License.

## Author
Emmanuel Douglas

## Acknowledgements
- Python community
- Open-source libraries: NumPy, Matplotlib

---
Feel free to reach out for questions or improvements!
