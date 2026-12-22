# Traffic Sign Classifier (CNN)

Classifies road traffic sign images across 43 categories using a Convolutional Neural Network built with Python, TensorFlow/Keras, and OpenCV.

## What It Does
- Loads and resizes images from the GTSRB dataset into fixed RGB arrays (`load_data`)
- Trains and evaluates a CNN model (`get_model`) with dropout and dense layers
- Optionally saves a trained model to disk for reuse

## Dataset & Setup
1. Install dependencies: `pip install -r requirements.txt`
2. Download the GTSRB dataset from the CS50 AI Traffic specification and place the `gtsrb/` folder inside `traffic/` (do not commit the dataset)
3. Run: `python traffic.py gtsrb` (or `python traffic.py gtsrb model.keras`)

## Attribution
Built on the project structure and dataset specification from Harvard's CS50 Introduction to Artificial Intelligence with Python (`traffic`).
