# CNN-Based Manufacturing Defect Classification

## Project Overview
This project builds a Convolutional Neural Network (CNN) to classify manufacturing product images into four categories:
- normal
- scratch
- dent
- stain

The goal is to automate product quality inspection using image classification.

---

## Dataset Information
Dataset: Synthetic Manufacturing Defect Image Dataset

- Total images: 480
- Classes: 4
- Images per class: 120 each
- Image size: 96 × 96 pixels
- Format: RGB

The dataset is balanced, so no special imbalance handling was required.

Dataset source: *(Add dataset Google Drive link here)*

---

## Preprocessing
The following preprocessing steps were applied:
- Resized images to 96 × 96
- Normalized pixel values (0–1)
- Split dataset into training, validation, and test sets
- Applied data augmentation:
  - rotation
  - zoom
  - horizontal flip
  - width/height shift

---

## CNN Model
A custom CNN model was built using TensorFlow/Keras.

Architecture:
- Conv2D + ReLU + MaxPooling
- Conv2D + ReLU + MaxPooling
- Conv2D + ReLU + MaxPooling
- Flatten
- Dense
- Dropout
- Output layer (Softmax, 4 classes)

---

## CNN Concepts
**Convolution:** Detects important image features like edges and patterns.

**Pooling:** Reduces image size while keeping important information.

**ReLU:** Helps the model learn complex patterns and improves training speed.

**Why CNN?** CNNs are better for images because they automatically detect visual features efficiently.

---

## Training and Evaluation
Training setup:
- Optimizer: Adam
- Loss: Categorical Crossentropy
- Metric: Accuracy
- Early Stopping used

Evaluation included:
- Training/Validation accuracy and loss
- Test performance
- Confusion matrix
- Sample predictions

Final Test Accuracy: **XX%** *(Update after training)*

---

## Project Structure
```text
part-2-cnn-computer-vision/
│
├── README.md
├── notebook.ipynb
├── requirements.txt
├── results/
│   ├── accuracy_loss_curves.png
│   └── confusion_matrix.png
└── sample_predictions/
    └── prediction_outputs.png
```

---

## How to Run
1. Open the notebook in Google Colab
2. Upload the dataset ZIP file
3. Run all cells in order
4. Train the model
5. Check the generated results

---

## Observation
The CNN model can successfully classify normal and defective product images for manufacturing quality inspection.

---


# Task 6. CNN Concept Explanation
## What is convolution?

Convolution is the process where the CNN scans an image using a small filter to detect important features such as edges, shapes, scratches, dents, or patterns.

It helps the model focus on useful parts of the image instead of treating every pixel independently.

---
## Why is pooling used?

Pooling is used to reduce the size of the image feature maps while keeping the most important information.

This makes the model:

faster to train
use less memory
less likely to overfit

For example, max pooling keeps the strongest feature values and removes less important details.

---

## Why is ReLU commonly used in CNNs?

ReLU (Rectified Linear Unit) is an activation function that keeps positive values and changes negative values to zero.

It helps the model learn complex patterns in images and also makes training faster compared to some older activation functions.

---

## Why are CNNs better than regular feed-forward networks for image data?

CNNs are better for image data because they are designed specifically to detect visual patterns like edges, textures, and shapes.

Regular feed-forward networks treat every pixel as separate input, which creates too many parameters and makes learning inefficient.

CNNs use shared filters and feature extraction, making them faster, more accurate, and better at image recognition tasks.

---

# Task 7. Business Use Case Mapping

This computer vision solution can be used in the manufacturing industry for automated quality inspection.

Factories can use cameras to capture product images during production, and the CNN model can automatically detect whether the product is normal or has defects such as scratches, dents, or stains.

This helps businesses:

reduce manual inspection work
detect defects faster
improve product quality
reduce human error
save time and cost

Such a system can make manufacturing quality control more accurate and efficient.