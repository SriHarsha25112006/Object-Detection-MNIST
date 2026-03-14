# Object Detection (MNIST Bounding Boxes)

This project demonstrates the implementation of a deep learning model for simultaneous classification and localization of handwritten digits from the MNIST dataset.

## Project Overview

- **Multi-task Learning**: The model predicts both the digit class (0-9) and the bounding box coordinates (xmin, ymin, xmax, ymax).
- **Architecture**: Utilizes a convolutional base with two separate heads for classification and regression.
- **Visualization**: Includes utility functions to draw bounding boxes and visualize model predictions.

## Dataset

The project uses the **MNIST** dataset of handwritten digits, augmented with synthetic bounding box coordinates for localization tasks.

- **Kaggle Link**: [MNIST Digit Recognizer](https://www.kaggle.com/c/digit-recognizer) (Base dataset)
- **Framework**: Developed using TensorFlow and TensorFlow Datasets (TFDS).

## How to Run

1. Ensure TensorFlow is installed: `pip install tensorflow tensorflow-datasets matplotlib numpy pillow`.
2. Open `Object_Detector.ipynb` and run the cells to train and visualize the object detector.
