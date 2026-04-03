# PageRank on Large Directed Graphs — Power Iteration with NumPy

[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org/)
[![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)](https://numpy.org/)

**PageRank** on a large directed graph given as an edge list: compute per-node scores with the **power-iteration** update, a fixed **damping factor** (0.85), and both a **uniform** teleport distribution and a **personalized** teleport vector (reproducible via a fixed random seed).

## Languages & tools

| Category | Stack |
|:---|:---|
| **Language** | **Python** 3.7+ |
| **Notebook** | **Jupyter** (`.ipynb` workflow) |
| **Numerics** | **NumPy** — vectorized edge updates (`np.add.at`) for scalable iterations over millions of edges |
| **I/O** | Tab-separated **edge list** (`source`, `target`); text **rankings** (top-10 nodes and scores) |

## Dataset

- **`network.tsv`** — one directed edge per row: `source<TAB>target` (integer node IDs).  
- Run the notebook from the directory that contains this file so paths resolve.

## What’s implemented

| Piece | Role |
|------|------|
| **Out-degrees & max node ID** | Scan edges once; store degrees and edge arrays for fast repeated updates |
| **Power iteration** | \(PR_{t+1}(j) = (1-d)\,P_d(j) + d \sum_{i\to j} PR_t(i)/\mathrm{outdeg}(i)\) with \(d=0.85\) |
| **Simplified PageRank** | Uniform teleport / initial weights over all indices `0 … max_id` |
| **Personalized PageRank** | Random, normalized teleport weights with a fixed seed |
| **Outputs** | Top-10 nodes and scores written for 10 and 25 iterations (simplified and personalized) |

A small **sample** file (e.g. five-iteration simplified run) can be used to sanity-check numerical behavior before generating final outputs.

## Running

1. Open the main notebook in this directory.  
2. Run all cells (or run the export cells, then the cells that call `dump_results`).  
3. Ensure the working directory is the folder that contains `network.tsv`.

## Notes

- Prefer removing extra **debug** `print` / `display` output before automated grading if your environment flags it.  
- Keep **`#export`** blocks and the provided **import** section unchanged if your tooling depends on them.

## Files in this folder

| File | Role |
|------|------|
| Main notebook (`.ipynb`) | PageRank implementation and drivers |
| `network.tsv` | Directed graph edge list |
| `*_pagerank_iter*.txt` | Generated top-10 rankings (when you run the export cells) |
| `*_iter*_sample.txt` | Optional reference output for checks |
