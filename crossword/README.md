# Crossword Generator (Constraint Satisfaction)

Generates valid crossword puzzle assignments using domain enforcement, arc consistency (AC-3), and backtracking search.

## What It Does
- Enforces unary node consistency (`enforce_node_consistency`) and binary arc consistency (`revise`, `ac3`)
- Orders variables and values with minimum remaining values and least-constraining-value heuristics (`order_domain_values`, `select_unassigned_variable`)
- Solves complete assignments recursively with backtracking (`backtrack`)

## How to Run
```bash
python generate.py data/structure1.txt data/words1.txt output.png
