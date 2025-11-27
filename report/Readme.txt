Advanced Topics In Deep Learning - Final Assignment

Amos Zohar (ID: 311402812)
Gal Havshush (ID: 207389909)
Ortal Nisim (ID: 211870910)
Sagi Gotteiner (ID: 212196331)

Link to notebooks:

Training notebook - https://colab.research.google.com/drive/103UP9D2ooZozwd3sdvauKNeWhik7YQUH?usp=sharing

Test notebook - https://colab.research.google.com/drive/1VRvfrBPq1YDtNhoI4fm9bWsTqF_lioTK?usp=sharing


Introduction

This notebook is designed for the final assignment in the Advanced Topics in Deep Learning course. It focuses on the task of image colorization, a process where grayscale images are converted into color images using deep learning techniques. The notebook is divided into two main approaches: Autoencoder-Based Image Colorization, Generative Adversarial Network (GAN)-Based Image Colorization.



1. Dataset Creation

1.1 Download the Dataset
This section downloads the dataset required for training and testing the models.

1.2 Import Libraries
All necessary libraries are imported here, including TensorFlow, Keras, NumPy, and OpenCV.

1.3 Image Preprocessing and Data Generator Functions
Functions for preprocessing images, converting them into grayscale, and preparing the dataset for model training.

1.4 Creating the Data Generator for Training
Defines the data pipeline for feeding images into the deep learning models.

1.5 Training and Visualization Functions
Helper functions to train models and visualize the performance on test images.

1.6 Experiments

1.6.1 Experiment 1
Autoencoder Architecture 1 - Basic Autoencoder
Training the model
Testing on a single image from the test set

1.6.2 Experiment 2
Autoencoder Architecture 2 - Deeper Autoencoder
Training the model
Testing on a single image from the test set

1.6.3 Experiment 3
Autoencoder Architecture 3 - U-Net Style Autoencoder
Training the model
Testing on a single image from the test set

1.6.4 Experiment 4
Autoencoder Architecture 4 - Deeper U-Net Autoencoder
Training the model
Testing on a single image from the test set

1.6.5 Save the Best Model
Saves the best-performing autoencoder model for later use.



2. Image Colorization Using a Generative Adversarial Network

2.1 Imports and Hyperparameters
Loads required libraries and defines hyperparameters for GAN training.

2.2 Download the Dataset
Downloads the dataset necessary for training GAN models.

2.3 Load Data Function for Grayscale and RGB Image Pairs
Prepares paired grayscale and color images for training.

2.4 Custom Pix2Pix Model for Image-to-Image Translation
Defines the Pix2Pix-based GAN model for colorization.

2.5 Data Loading and Dataset Preparation
Processes images and prepares them for model training.

2.6 Visualization and Testing Functions
Defines functions to visualize generated results and evaluate model performance.

2.7 Experiments

2.7.1 Experiment 1
GAN Architecture 1
Training the GAN model
Testing on a single test image

2.7.2 Experiment 2
GAN Architecture 2
Training the GAN model
Testing on a single test image

2.7.3 Experiment 3
GAN Architecture 3
Training the GAN model
Testing on a single test image

2.7.4 Experiment 4
GAN Architecture 4
Training the GAN model
Testing on a single test image

2.7.5 Testing and Comparing Different Experiments
Analyzes and compares results from different GAN architectures.

2.7.6 Save the Best Model
Saves the best-performing GAN model for later use.