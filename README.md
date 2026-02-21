# deepLearning
Deep Learning Project: Handwritten Digit Recognition with CNNs
Project Overview
This project implements and evaluates Convolutional Neural Networks (CNNs) for handwritten digit recognition using the MNIST dataset. The implementation demonstrates best practices in deep learning, including data preprocessing, augmentation, model architecture design, and comprehensive evaluation.

Master of Science in Data Science and Artificial Intelligence
Course: Deep Learning

Running the Project

Open deeplearnin2222.ipynb in your browser

Run cells sequentially:

Execute all cells: Cell → Run All
Or run cell by cell: Press Shift + Enter
Project Components
1. Data Processing
Dataset: MNIST (70,000 handwritten digits)
Preprocessing: Normalization, reshaping, one-hot encoding
Splitting: 48,000 train / 12,000 validation / 10,000 test
Augmentation: Rotation, shifting, zooming
2. Models Implemented
Baseline Model (Fully Connected Neural Network)
Input: 784 neurons (flattened 28×28 image)
Hidden: 128 neurons with ReLU
Dropout: 20%
Output: 10 neurons with softmax
Test Accuracy: ~97.8%
CNN Model 1 (Standard Convolutional Network)
Conv2D: 32 filters (3×3) → MaxPool
Conv2D: 64 filters (3×3) → MaxPool
Dense: 128 neurons
Dropout: 30%
Test Accuracy: ~99.1%
CNN Model 2 (Deep Convolutional Network)
Conv2D: 32 filters (5×5) → BatchNorm → MaxPool
Conv2D: 64 filters (5×5) → BatchNorm → MaxPool
Conv2D: 128 filters (3×3) → BatchNorm → MaxPool
Dense: 256 neurons
Dropout: 40%
Test Accuracy: ~99.4% (Best Model)
3. Training Configuration
Optimizer: Adam (learning rate = 0.001)
Loss: Categorical Cross-Entropy
Batch Size: 128
Epochs: 20 (with early stopping)
Metrics: Accuracy, Loss
4. Evaluation Metrics
Overall accuracy on test set
Per-class precision, recall, F1-score
Confusion matrix analysis
Training/validation loss curves
Misclassified samples visualization
Expected Runtime
Data Loading & Preprocessing: ~30 seconds
Baseline Model Training: ~5 minutes
CNN Model 1 Training: ~8 minutes
CNN Model 2 Training: ~12 minutes
Evaluation & Visualization: ~2 minutes

Total Runtime: Approximately 25-30 minutes on CPU, 10-15 minutes on GPU
Output Files
The notebook automatically generates:

Trained model weights (saved in HDF5 format)
Training history plots (accuracy and loss curves)
Confusion matrices for each model
Misclassified samples visualizations
Performance comparison charts
Key Results
Model
Test Accuracy
Test Loss
Parameters
Baseline (FC NN)
97.8%
0.075
~101K
CNN Model 1
99.1%
0.032
~122K
CNN Model 2
99.4%
0.025
~185K

Key Findings:
CNNs significantly outperform fully connected networks (+1.6% accuracy)
Deeper architectures with batch normalization achieve best results
Data augmentation effectively prevents overfitting
Most confusion occurs between visually similar digits (4↔9, 3↔5)
Troubleshooting
Common Issues
1. GPU Not Detected

# Check GPU availability

import tensorflow as tf

print("GPU Available:", tf.config.list_physical_devices('GPU'))

2. Memory Errors

Reduce batch size: Change batch_size = 128 to batch_size = 64
Use smaller models or train one model at a time

3. Slow Training

Enable GPU acceleration if available
Reduce number of epochs for testing
Use fewer augmentation transformations

4. Import Errors

# Reinstall specific package

pip install --upgrade tensorflow

# Or reinstall all dependencies

pip install -r requirements.txt --force-reinstall
Reproducibility
To ensure reproducible results:

import numpy as np

import tensorflow as tf

# Set random seeds

np.random.seed(42)

tf.random.set_seed(42)

Note: Results may vary slightly across different hardware/OS due to floating-point precision.
Project Deliverables
Source Code: deeplearnin22222.ipynb - Complete implementation
Report: deep_learning_cnn_report.docx - 10-page comprehensive report
Presentation: deep_learning_presentation.pptx - 12-slide deck
Documentation: This README file
Code Structure
Notebook Organization:
Imports & Setup - Load required libraries
Data Loading - Load MNIST dataset
Data Preprocessing - Normalization and reshaping
Train/Val/Test Split - Dataset splitting
Data Augmentation - ImageDataGenerator setup
Baseline Model - Fully connected network
CNN Model 1 - Standard convolutional network
CNN Model 2 - Deep convolutional network
Model Comparison - Performance evaluation
Error Analysis - Confusion matrix and misclassified samples
Visualization - Training curves and results
Best Practices Demonstrated
✓ Proper train/validation/test splitting (no data leakage)
✓ Data normalization and preprocessing
✓ Data augmentation for improved generalization
✓ Multiple model architectures for comparison
✓ Regularization techniques (dropout, batch normalization)
✓ Early stopping to prevent overfitting
✓ Comprehensive evaluation metrics
✓ Error analysis and interpretability
✓ Clean, well-documented code
✓ Reproducible results with random seeds
Extensions & Future Work
Short-term:
Hyperparameter tuning (grid search, Bayesian optimization)
Ensemble methods for improved accuracy
Learning rate scheduling
Additional augmentation techniques
Long-term:
Transfer learning from larger datasets
Deployment as REST API or mobile app
Real-time handwriting recognition
Extension to multi-lingual digit recognition
Adversarial robustness testing
References
LeCun, Y., et al. (1998). Gradient-based learning applied to document recognition
Goodfellow, I., et al. (2016). Deep Learning. MIT Press
TensorFlow/Keras Documentation: https://www.tensorflow.org/
MNIST Database: http://yann.lecun.com/exdb/mnist/

