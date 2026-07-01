# Distance-d Independent Set Solver

An Integer Linear Programming (ILP) approach to the Maximum Independent Set problem and its generalization, the Distance-*d* Independent Set problem, built with PuLP and NetworkX.

## Description

This project models and solves two related combinatorial optimization problems on graphs:

1. **Maximum Independent Set** — find the largest possible set of vertices such that no two vertices in the set are connected by an edge.
2. **Distance-*d* Independent Set** — a generalization where the constraint is stronger: any two vertices in the chosen set must be at graph distance greater than `d - 1` from each other (not just non-adjacent, but separated by at least `d` hops).

Both problems are formulated as binary Integer Linear Programs and solved using the CBC solver through the PuLP library. The graph is built from a DIMACS-style edge-list file and visualized with NetworkX before the models are constructed and solved.

## Problem Formulation

**Independent Set (d = 1)**
- Decision variable: `x_i ∈ {0, 1}` for each vertex `i` (1 if selected, 0 otherwise)
- Objective: maximize `Σ x_i`
- Constraint: for every edge `(i, j)`, `x_i + x_j ≤ 1`

**Distance-*d* Independent Set**
- Same decision variables and objective as above
- Constraint: for every pair of vertices `(i, j)` with shortest-path distance ≤ `d - 1`, `x_i + x_j ≤ 1`
- Distances are computed per vertex with `nx.single_source_shortest_path_length`

## Project Structure

```
.
├── distance_d_independent_set.ipynb   # Main notebook: data loading, modeling, solving
├── 1dc.512                            # Input graph (DIMACS edge-list format)
└── README.md
```

## Requirements

- Python 3
- [PuLP](https://coin-or.github.io/pulp/)
- [NetworkX](https://networkx.org/)
- pandas
- numpy

Install dependencies:

```bash
pip install pulp networkx pandas numpy
```

## Usage

1. Place your graph input file (edge-list format, e.g. `1dc.512`) in the project directory.
2. Open `distance_d_independent_set.ipynb` in Jupyter or Google Colab.
3. Run the notebook cells in order:
   - Load the graph and inspect its structure.
   - Solve the standard Maximum Independent Set ILP.
   - Set the desired distance parameter `d` and solve the Distance-*d* Independent Set ILP.
4. Results (selected vertices and objective value) are printed at the end of each solving section, and the ILP models are exported as `.lp` files.

## Input Format

The input file is a plain-text edge list. The first line is treated as a header and skipped; each subsequent line contains an edge as a pair of vertex indices:

```
<header line>
s1 t1
s2 t2
...
```

## Output

For each problem (Independent Set and Distance-*d* Independent Set), the notebook reports:
- Solver status (optimal, infeasible, etc.)
- The set of selected vertices
- The size of the independent set (objective value)
- An exported `.lp` file describing the ILP model

## License

Feel free to add a license of your choice (e.g. MIT) here.
