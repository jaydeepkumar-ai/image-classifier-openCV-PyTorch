# CIFAR-10 3-Class Image Classification using OpenCV and PyTorch

## Project Overview

This project implements a custom image classification system using a Convolutional Neural Network (CNN) built in PyTorch. The CIFAR-10 dataset was filtered to classify three object categories: airplane, automobile, and ship.

The project demonstrates a complete computer vision workflow, including dataset filtering, OpenCV-based preprocessing, image augmentation, CNN model development, training, evaluation, and prediction visualization.

## Dataset

The project uses the CIFAR-10 dataset from `torchvision.datasets.CIFAR10`.

Selected classes:

- Airplane
- Automobile
- Ship

The filtered dataset contains:

- 15,000 training images
- 3,000 test images

## Methods

The pipeline includes:

- CIFAR-10 dataset loading using TorchVision
- Class filtering for airplane, automobile, and ship
- Image resizing to 64×64 using OpenCV
- RGB/BGR image conversion
- Image scaling to `[0,1]`
- Training-time augmentation using horizontal flipping and brightness/contrast adjustment
- Mean/std normalization before model input
- CNN model training using PyTorch
- Overall and per-class test accuracy evaluation
- OpenCV-based annotated prediction images

## CNN Architecture

The CNN was built from scratch in PyTorch and includes:

- 2 convolutional layers
- ReLU activations
- Max Pooling
- Final fully connected linear output layer with 3 class scores

The model contains 29,667 trainable parameters.

## Results

The model was trained for 8 epochs.

Final model performance:

- Final training loss: 0.3108
- Final training accuracy: 0.8860
- Overall test accuracy: 0.8707
- Airplane accuracy: 0.8510
- Automobile accuracy: 0.9080
- Ship accuracy: 0.8530

## Project Files

```text
cifar10_image_classifier/
├── cifar10_cnn_project.ipynb
├── README.md
├── requirements.txt
├── .gitignore
└── outputs/