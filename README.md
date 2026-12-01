# Crossword Solver

A crossword puzzle solver that combines constraint satisfaction search with neural semantic search to automatically fill puzzles from clues alone.

Average accuracy: 59.7% · Built with Python, TensorFlow, and HuggingFace Transformers

---

## Overview

This project solves American-style crosswords: given a puzzle grid and its clues, it produces a filled solution — returning partial solutions even when some entries can't be solved.

The solver uses combines multiple approaches:

- **Semantic clue retrieval** — Clues are embedded with `all-mpnet-base-v2` (a sentence-transformer model) and matched against a pre-built FAISS index of ~700k NYT clue/answer pairs (1993–2020) using nearest-neighbour search.
- **Constraint satisfaction** — Unfilled entries are treated as variables in a constraint matrix that tracks every crossing. A backtracking search assigns candidate answers while enforcing letter-level consistency across intersecting words.
- **Greedy pre-fill + random post-fill** — High-confidence answers are placed first; a fallback pass fills remaining entries from a curated word list while taking letter constraints into account.

---

## Key Features

- **Full puzzle solver** — handles arbitrary grid sizes and across/down entry structures
- **Semantic answer retrieval** — FAISS-accelerated nearest-neighbour search over a large clue/answer corpus
- **Backtracking CSP solver** — finds consistent assignments across intersecting entries, returns partial solutions when needed
- **Interactive GUI** — draw the grid, enter clues, view the solved board (tkinter)
- **Evaluation** — measures retrieval accuracy against held-out NYT data
- **Evaluation dataset** — tested against 200 real NYT `.puz` files

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Python 3.10+ |
| Deep learning | TensorFlow, HuggingFace Transformers (`all-mpnet-base-v2`) |
| Vector search | FAISS (`faiss-cpu`), HuggingFace `datasets` |
| Algorithms | Constraint satisfaction, backtracking search, nearest-neighbour retrieval |
| GUI | tkinter |

---

## Installation

```bash
git clone <repo-url>
cd crossword-solver-final-main
pip install -r requirements.txt
```

## Data

The solver requires a clue/answer dataset built from NYT crosswords (1993–2020), stored in the project root:

```
total_concatenated/            # HuggingFace dataset of clue/answer pairs
total_concatenated.faiss       # FAISS index of clue embeddings
nytcrosswords.csv              # raw clue/answer CSV (for evaluation)
crosswordwords.txt             # fallback word list (included)
```

## Usage

```bash
python showcrossword.py
```

1. Enter grid **rows** and **columns**, click **Create**
2. Click squares to mark black (blocked) / white (fillable) cells
3. Click **Next** and enter your **Across** / **Down** clues
4. Click **Finish** — solving takes up to 1 minute

## Evaluation

Measure clue answer retrieval accuracy against the NYT dataset:

```bash
python evaluatedataset.py
```

---

## Project Structure

| File | Purpose |
|---|---|
| `showcrossword.py` | GUI entry point — grid drawing, clue flow, solution display |
| `crosswordclues.py` | Clue-entry dialog window |
| `constraintsolver.py` | Core solver — embedding retrieval, constraint matrix, backtracking, post-fill |
| `evaluatedataset.py` | Retrieval accuracy evaluation |
| `crosswordwords.txt` | Fallback word list for post-processing |
| `puzfiles/` | ~200 NYT `.puz` files used for testing |

---

## Results

- 59.7% average accuracy on the evaluation set
- Designed to return partial solutions — entries with insufficient constraint evidence are still filled via fallback heuristics rather than left blank

---
