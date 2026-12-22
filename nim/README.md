# Nim AI (Q-Learning)

Trains a reinforcement learning agent to play Nim through self-play using Q-learning (`train`), then lets a human play against the trained AI (`play`).

## What It Does
- Represents game states and tracks Q-values in a dictionary (`q`)
- Updates Q-values using temporal-difference learning (`update_q_value`)
- Balances exploration and exploitation during training (`choose_action`)

## How to Run
```bash
python play.py
