# Minesweeper AI (Knowledge Representation & Inference)

Plays Minesweeper using logical sentences, knowledge-base inference, and safe-move selection.

## What It Does
- Tracks revealed cells, known mines, and inferred sentences (`Sentence` and `MinesweeperAI`)
- Marks confirmed safe cells and mines when sentence counts reach `0` or match cell counts (`mark_safe`, `mark_mine`)
- Derives new subset sentences and chooses safe or fallback moves (`add_knowledge`, `make_safe_move`, `make_random_move`)

## How to Run
```bash
python runner.py
