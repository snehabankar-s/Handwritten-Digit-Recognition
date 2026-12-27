# Handwritten Digit Recognition using Neural Networks

## Project Overview

This project focuses on recognizing handwritten digits (0–9) using Artificial Neural Networks (ANN) and Convolutional Neural Networks (CNN).

The MNIST dataset is used to train and evaluate both models.

## Dataset

- Dataset: MNIST
- Training Images: 60,000
- Testing Images: 10,000
- Image Size: 28 × 28 pixels
- Classes: 10 (Digits 0–9)

## Technologies Used

- Python
- TensorFlow and Keras
- NumPy
- Matplotlib
- Google Colab

## Models Implemented

### 1. Artificial Neural Network (ANN)

Architecture:
- Flatten Layer
- Dense Layer (128 neurons, ReLU)
- Dense Layer (10 neurons, Softmax)

Training: 5 Epochs

**Test Accuracy: 97.59%**

### 2. Convolutional Neural Network (CNN)

Architecture:
- Conv2D (32 filters)
- MaxPooling2D
- Conv2D (64 filters)
- MaxPooling2D
- Flatten
- Dense (128 neurons, ReLU)
- Dense (10 neurons, Softmax)

Training: 5 Epochs

**Test Accuracy: 99.05%**

## Model Comparison

| Model | Test Accuracy |
|---|---:|
| ANN | 97.59% |
| CNN | 99.05% |

**CNN performs better than ANN by 1.46 percentage points.**

## Performance Visualizations

### ANN Training Accuracy
![ANN Accuracy](ann_accuracy.png)

### ANN Training Loss
![ANN Loss](ann_loss.png)

### CNN Training Accuracy
![CNN Accuracy](cnn_accuracy.png)

### CNN Training Loss
![CNN Loss](cnn_loss.png)

## Incorrect Predictions

The CNN model was used to identify five incorrectly classified images from the test dataset.

Actual and predicted labels were displayed for analysis in the notebook.

## Conclusion

Both ANN and CNN models were successfully implemented for handwritten digit recognition using the MNIST dataset.

The ANN achieved 97.59% test accuracy, while the CNN achieved 99.05% test accuracy.

The CNN outperformed the ANN by 1.46 percentage points, demonstrating better performance for handwritten digit classification.

## Author

Sneha Sanjay Bankar

Virtualworks Internship Project
