# DeiT Skin Cancer Classification

## Overview
This notebook demonstrates how to fine-tune the Facebook DeiT (Distilled Vision Transformer) model on the HAM10000 skin cancer image dataset. It includes steps for data preparation, training, evaluation, visualization of metrics, and conversion of the trained model to TensorFlow Lite format for deployment.

## Features
- Download and organize HAM10000 skin cancer dataset
- Preprocess images using DeiT feature extractor
- Fine-tune DeiT model for multi-class skin cancer classification
- Evaluate model using classification report and confusion matrix visualization
- Plot training accuracy and loss curves
- Convert and save the trained model to TensorFlow Lite format

## Tech Stack
- Python
- Jupyter Notebook / Google Colab
- TensorFlow
- Hugging Face Transformers (DeiT model and feature extractor)
- Scikit-learn
- Pandas, NumPy, Matplotlib
- PIL (Python Imaging Library)
- kagglehub (for dataset handling)

## How to Use
1. Clone the repository or open the notebook in Google Colab.
2. Run the notebook cells sequentially to download the dataset, prepare data, and fine-tune the model.
3. Evaluate the model and visualize performance metrics.
4. Convert and export the model to TensorFlow Lite format for deployment.

## Status
This notebook is organized and ready for presentation on GitHub.