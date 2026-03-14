# Object Detection (MNIST Bounding Boxes)

This project demonstrates the implementation of a deep learning model for simultaneous classification and localization of handwritten digits from the MNIST dataset.

## Project Overview

- **Multi-task Learning**: The model predicts both the digit class (0-9) and the bounding box coordinates (xmin, ymin, xmax, ymax).
- **Architecture**: Utilizes a convolutional base with two separate heads for classification and regression.
- **Visualization**: Includes utility functions to draw bounding boxes and visualize model predictions.

## Dataset

The project uses the **MNIST** dataset of handwritten digits, which is directly loaded using `tensorflow_datasets`.

- **Source**: [MNIST Digit Recognizer](https://www.kaggle.com/c/digit-recognizer) (Reference)
- **Framework**: Developed using TensorFlow and TensorFlow Datasets (TFDS).

## Installation & Setup

1. **Create a Virtual Environment**:
   ```bash
   python -m venv venv
   source venv/Scripts/activate  # On Windows: venv\Scripts\activate
   ```

2. **Install Requirements**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the Project**:
   - Open `Object_Detector.ipynb`.
   - The MNIST dataset will be automatically downloaded via `tensorflow_datasets` when you run the notebook.
