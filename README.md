# FashionVision-CNN-Classifier
Deep Learning-based fashion image classification using CNN and TensorFlow on the Fashion-MNIST dataset.
# FashionVision: Deep Learning-Based Fashion Image Classification using CNN

## Project Overview

FashionVision is a deep learning-based image classification project that uses Convolutional Neural Networks (CNNs) to automatically classify clothing images into 10 predefined fashion categories using the Fashion-MNIST dataset.

The project explores image preprocessing, CNN architecture development, model training, performance evaluation, and prediction analysis using TensorFlow and Keras.

## Problem Statement

Classifying clothing images is a computer vision problem that requires identifying visual patterns and distinguishing between different fashion categories.

The objective of this project is to develop and evaluate a CNN model capable of recognizing clothing items from grayscale images and assigning them to their corresponding categories.

## Objectives

- Explore and understand the Fashion-MNIST dataset.
- Perform image normalization and preprocessing.
- Develop CNN architectures using TensorFlow and Keras.
- Train and validate deep learning models.
- Compare different CNN architectures.
- Evaluate classification performance using multiple metrics.
- Analyze misclassified images and model predictions.

## Dataset

**Dataset:** Fashion-MNIST

The dataset consists of 70,000 grayscale images across 10 fashion categories.

| Dataset | Number of Images |
|---|---:|
| Training | 48,000 |
| Validation | 12,000 |
| Testing | 10,000 |
| Total | 70,000 |

Each image has dimensions of 28 × 28 pixels.

**Fashion categories:**
1. T-shirt / Top
2. Trouser
3. Pullover
4. Dress
5. Coat
6. Sandal
7. Shirt
8. Sneaker
9. Bag
10. Ankle Boot

Dataset source: [Fashion-MNIST – GitHub](https://github.com/zalandoresearch/fashion-mnist)

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Google Colab

## Methodology

### 1. Data Exploration
- Loaded the Fashion-MNIST dataset.
- Inspected image dimensions, pixel values and class distribution.
- Visualized sample images across the 10 categories.

### 2. Data Preprocessing
- Converted image pixel values to float32.
- Normalized pixel values from 0–255 to 0–1.
- Reshaped grayscale images to include a single channel.
- Split the original training dataset into training and validation sets.

### 3. CNN Model Development

Implemented and compared two CNN architectures.

**Model 1:**
- Two convolutional layers with 32 and 64 filters.
- Max pooling layers.
- Flatten layer.
- Dense layer with 128 neurons.
- Dropout regularization (0.3).
- Softmax output layer with 10 classes.

**Model 2:**
- Three convolutional layers with 32, 64 and 128 filters.
- Max pooling layers.
- Flatten layer.
- Dense layer with 128 neurons.
- Dropout regularization (0.4).
- Softmax output layer with 10 classes.

Both architectures were trained using the Adam optimizer and sparse categorical cross-entropy loss.

### 4. Model Training and Comparison
- Trained both architectures for 10 epochs.
- Monitored training and validation accuracy.
- Compared validation performance to select the final architecture.
- Used model checkpointing to save the best validation checkpoint.

### 5. Model Evaluation
Evaluated the selected model using:
- Accuracy
- Precision
- Recall
- F1-score
- Confusion matrix
- Misclassification analysis

### 6. Prediction
Implemented an individual-image prediction function to identify clothing categories and display prediction confidence.

## Model Performance

Final checkpointed model results will be recorded here after final verification.

| Metric | Final Result |
|---|---|
| Selected architecture | Model 2-3 Convolutional Blocks |
| Best validation accuracy | 91.68% |
| Test accuracy | 91.26@ |
| Test loss | 0.2535 |
| Macro F1-score | To be added |

## Project Results and Visualizations

The repository includes:

- Training and validation accuracy curves.
- Training and validation loss curves.
- Confusion matrix.
- Classification report.
- Model comparison results.
- Final evaluation metrics.

## Project Structure

```text
FashionVision/
│
├── notebooks/
│   └── FashionVision_CNN_Classifier.ipynb
│
├── models/
│   └── fashionvision_best.keras
│
├── results/
│   ├── accuracy_plot.png
│   ├── loss_plot.png
│   ├── confusion_matrix.png
│   ├── classification_report.txt
│   ├── model_comparison.csv
│   └── final_metrics.json
│
├── README.md
├── requirements.txt
└── .gitignore
```

## How to Run the Project

1. Clone or download this repository.
2. Open the notebook using Google Colab or Jupyter Notebook.
3. Install the required dependencies.
4. Execute the notebook cells sequentially.
5. Load the Fashion-MNIST dataset.
6. Perform preprocessing and model training.
7. Evaluate the trained model and generate predictions.

## Future Improvements

- Experiment with data augmentation techniques.

Explore transfer learning using suitable pretrained architectures.

Develop an interactive image classification interface.

Evaluate performance on additional fashion image datasets.

Key Learnings

Understanding convolutional neural networks and their architecture.

Image preprocessing and normalization.

Training and validating deep learning models.

Comparing CNN architectures.

Evaluating multiclass classification performance.

Analyzing model predictions and classification errors.

Author

Abdul Rahamtunnisa

AI/ML Enthusiast | Deep Learning | Machine Learning | Python

