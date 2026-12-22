# Shopping Purchase Predictor (ML)

Predicts whether online shoppers will complete a purchase using a k-nearest neighbors classifier (`scikit-learn`) and custom sensitivity/specificity evaluation.

## What It Does
- Parses and normalizes session features, administrative durations, and revenue/visitor indicators (`load_data`)
- Trains a `KNeighborsClassifier` model (`train_model`)
- Computes true positive rate (sensitivity) and true negative rate (specificity) (`evaluate`)

## How to Run
```bash
python shopping.py shopping.csv
