# Pathfinding on USA Road Graphs: BFS vs UCS vs A*

## Overview

This project implements and compares three Artificial Intelligence search algorithms on real-world USA road networks using Python and Google Colab.

The algorithms implemented are:

- **BFS (Breadth-First Search)**
- **UCS (Uniform Cost Search)**
- **A* Search (using ALT Landmark Heuristic)**

The project uses road network datasets from the DIMACS USA road graphs, converted for the PACE 2016 challenge.

The main objective is to analyze and compare the performance of these algorithms based on execution time, search effort, and shortest-path accuracy.

## Project Contents

| File | Description |
|---|---|
| `road_graph_search.ipynb` | Main Jupyter Notebook containing the implementation and experiments. |
| `README.md` | Project documentation. |

The notebook also generates the following CSV files after execution:

- `per_query_results.csv`
- `summary_results.csv`
- `graph_statistics.csv`

## Dataset

The project uses road network datasets from the following repository:

[PACE 2016 Road Graphs](https://github.com/ben-strasser/road-graphs-pace16)

The datasets are provided in compressed `.gr.xz` format.

### Dataset Characteristics

- Nodes represent locations in the road network.
- Edges represent connections between locations.
- Graphs are undirected.
- All edges have a cost of 1 (unweighted).
- Geographical coordinates are not available.

### Graphs Used

The default configuration includes four road networks:

- NY
- BAY
- COL
- FLA

### Downloading the Dataset

1. Visit the [PACE 2016 Road Graphs repository](https://github.com/ben-strasser/road-graphs-pace16).
2. Download the required graph files (e.g., `NY.gr.xz`, `BAY.gr.xz`, `COL.gr.xz`, and `FLA.gr.xz`).
3. Keep the files compressed. The notebook can read `.gr.xz` files directly.
4. Upload the downloaded files when prompted by Google Colab.

## Technologies Used

- Python
- Google Colab
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- SciPy

## Search Algorithms

### 1. Breadth-First Search (BFS)

BFS explores the graph level by level using a FIFO queue. Since all edges have equal costs, BFS can find optimal shortest paths in these road networks.

### 2. Uniform Cost Search (UCS)

UCS expands the node with the lowest accumulated path cost using a priority queue (min-heap). It guarantees an optimal solution when edge costs are non-negative.

### 3. A* Search

A* combines the actual path cost and a heuristic estimate to guide the search toward the goal.

Since the road datasets do not contain geographical coordinates, this project uses the ALT (A*, Landmarks, and Triangle inequality) heuristic.

The heuristic is calculated using landmark distances:

`h(n) = max_L |d(L, goal) - d(L, n)|`

This heuristic is admissible and consistent, helping A* find optimal paths while reducing unnecessary node expansions.

## Project Workflow

The notebook follows these main steps:

1. Download and load the road graph datasets.
2. Parse and process the graph data.
3. Remove duplicate edges and self-loops.
4. Analyze graph statistics and connectivity.
5. Select landmarks and calculate landmark distances.
6. Generate random source and destination queries.
7. Calculate reference shortest-path distances using SciPy.
8. Execute BFS, UCS, and A* algorithms.
9. Validate the generated paths.
10. Compare algorithm performance using tables and visualizations.
11. Export experimental results as CSV files.

## Experimental Configuration

The notebook uses the following default settings:

| Parameter | Default Value |
|---|---|
| `DATASETS` | NY, BAY, COL, FLA |
| `DATA_SOURCE` | upload |
| `N_QUERIES` | 25 |
| `N_LANDMARKS` | 8 |
| `SEED` | 42 |

These settings can be modified in the Configuration section of the notebook.

## Performance Evaluation

The algorithms are evaluated using the following metrics:

- **Accuracy (%)**: Percentage of queries that produce valid and optimal paths.
- **Execution Time**: Time required to execute each search algorithm.
- **Nodes Expanded**: Number of nodes fully processed during the search.
- **Nodes Generated**: Number of nodes discovered during the search.
- **Peak Frontier**: Maximum number of nodes stored in the queue or priority queue.

The notebook also compares preprocessing time and A* heuristic calculation time.

## Visualizations

The project includes visual representations of:

- Road graph degree distributions.
- Algorithm execution time comparisons.
- Nodes expanded by each algorithm.
- Runtime distributions.
- Query-wise execution time comparisons.
- Example shortest paths.

## How to Run the Project

1. Open [Google Colab](https://colab.research.google.com/).
2. Select **File → Upload notebook**.
3. Upload `road_graph_search.ipynb`.
4. Check the Configuration section.
5. Run the notebook cells sequentially or select **Runtime → Run all**.
6. When prompted, upload the required `.gr.xz` dataset files.
7. Wait for the experiments to complete.
8. View the generated tables, graphs, and experimental results.
9. Download the CSV files generated by the notebook.

No additional installation is normally required when using Google Colab because the required libraries are already available.

## Observations and Limitations

- BFS and UCS both produce optimal paths because all edges have equal costs.
- UCS may take longer than BFS due to priority queue operations.
- A* uses landmark-based heuristics to reduce unnecessary node expansions.
- The datasets do not contain geographical coordinates.
- Execution time may vary depending on the available hardware and Google Colab resources.
- Larger road networks may require more memory and processing time.

## References

- [PACE 2016 Road Graphs – Ben Strasser](https://github.com/ben-strasser/road-graphs-pace16)
- DIMACS 9th Implementation Challenge – USA Road Networks
- SciPy Documentation: [Sparse Graph Algorithms](https://docs.scipy.org/doc/scipy/reference/sparse.csgraph.html)

---

**Artificial Intelligence Course Project**
