# Handwritten Digit Recognizer

This project uses a Convolutional Neural Network (CNN) to recognize handwritten digits from the MNIST dataset.

## Project Overview

The notebook trains a deep learning model that:
- loads the MNIST dataset,
- preprocesses the images,
- builds and trains a CNN,
- evaluates its accuracy, and
- visualizes sample predictions.

## Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- Matplotlib

## Requirements

Make sure you have Python installed, then install the required packages:

```bash
pip install tensorflow matplotlib numpy
```

## How to Run

1. Open the notebook file [handwrittendigitrecognizer.ipynb](handwrittendigitrecognizer.ipynb).
2. Run the cells in order.
3. The model will train on the MNIST dataset and display evaluation results.

## Model Summary

The notebook uses a CNN with:
- convolutional layers,
- max-pooling layers,
- a flattening layer,
- dense layers,
- and a softmax output layer for 10 digit classes (0–9).

## Expected Output

After training, the notebook prints:
- the training and test shapes,
- the model summary,
- test loss,
- test accuracy, and
- sample predictions with labels.

## Notes

The model is trained for 10 epochs with a validation split and uses normalized grayscale images of size 28x28.
