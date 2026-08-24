# Handwritten Character Recognition using CNN

## Project Overview

This project focuses on recognizing handwritten digits using a Convolutional Neural Network (CNN). The model is trained and evaluated on the MNIST handwritten digit dataset.

The complete workflow includes data preprocessing, dataset analysis, CNN model development, model training, performance evaluation, and model saving.

## Objective

The objective of this project is to develop a deep learning model capable of accurately classifying handwritten digits into 10 different classes (0–9).

## Dataset

The MNIST dataset was used for this project.

- Training samples: 60,000
- Testing samples: 10,000
- Image size: 28 × 28 pixels
- Number of classes: 10
- Classes: 0–9

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Scikit-learn
- Seaborn

## Model

A Convolutional Neural Network (CNN) was developed with:

- Convolutional layers
- Batch Normalization
- Max Pooling
- Dropout
- Dense layers
- Softmax output layer

## Data Preprocessing

The images were:

1. Normalized from pixel values of 0–255 to 0–1.
2. Reshaped to include the channel dimension required for CNN input.
3. Split into training and validation sets.

## Model Training

The CNN model was trained using:

- Optimizer: Adam
- Loss Function: Sparse Categorical Crossentropy
- Batch Size: 128
- Maximum Epochs: 15
- Early Stopping
- Reduce Learning Rate on Plateau

## Model Evaluation

The model achieved the following results on the unseen test dataset:

| Metric | Result |
|---|---:|
| Test Accuracy | **99.31%** |
| Test Loss | **0.0312** |

Additional evaluation was performed using:

- Classification Report
- Confusion Matrix
- Sample Predictions

## Results

The CNN demonstrated excellent performance in recognizing handwritten digits from the MNIST dataset, achieving **99.31% test accuracy**.

## Project Structure

```text
Handwritten-Character-Recognition/
│
├── CodeAlpha_HandwrittenCharacterRecognition.ipynb
└── README.md

