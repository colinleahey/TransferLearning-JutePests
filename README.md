# Jute Pest Image Classification

**Author:** Colin Leahey  

## Overview
This repository contains a deep learning pipeline designed to classify 17 different species of pests that affect Jute crops. Leveraging the Kaggle Jute Pest Images dataset, this project evaluates multiple convolutional neural network (CNN) architectures to determine the optimal model for agricultural pest detection.

## Technical Stack
* **Framework:** TensorFlow / Keras
* **Models Evaluated:** ResNet50, ResNet101, EfficientNetB0, VGG16, DenseNet201
* **Training Hardware:** Multi-GPU environment utilizing `tf.distribute.MirroredStrategy`
* **Techniques:** Data augmentation (random crop, zoom, rotation, flip, contrast, translation), transfer learning (ImageNet weights), early stopping, and L2 regularization.

## Dataset
The data is sourced from the [Kaggle Jute Pest Images Dataset](https://www.kaggle.com/datasets/...). It contains 17 classes, including Beet Armyworm, Cutworm, Jute Aphid, and Yellow Mite. 
* *Note: The dataset is not included in this repository. To run the notebook, download the dataset from Kaggle and place it in the `data/` directory.*
