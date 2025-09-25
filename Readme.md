# CNNs and Autoencoders on MNIST Variants

This project explores the implementation and evaluation of Convolutional Neural Networks (CNNs) and Autoencoders using PyTorch on the MNIST dataset and several of its variations. The experiments are tracked and tuned using Weights & Biases (`wandb`).

## Table of Contents
1.  [Overview](#overview)
2.  [Models Implemented](#models-implemented)
3.  [Datasets](#datasets)
4.  [Key Experiments](#key-experiments)
5.  [Requirements](#requirements)
6.  [Usage](#usage)

---

### Overview

The notebook covers a range of computer vision tasks to analyze the strengths and weaknesses of different neural network architectures:
-   **Baseline Classification:** A standard CNN is built and trained on the original MNIST dataset.
-   **Hyperparameter Tuning:** Weights & Biases sweeps are used to find optimal model parameters.
-   **Denoising:** An Autoencoder is trained to remove noise from images, and the CNN's performance on original vs. denoised images is compared.
-   **Complex Classification Tasks:** The models are adapted and tested on multi-digit and spatially permuted versions of MNIST.

### Models Implemented
-   **`BaselineCNN`**: A standard Convolutional Neural Network for single-digit image classification.
-   **`Autoencoder`**: A simple feed-forward autoencoder designed to denoise MNIST images.
-   **`MLP` / `MultiCNN`**: Models adapted for multi-digit classification on the Multi-MNIST dataset.
-   **`MLPPermuted` / `MultiCNNPermuted`**: Models tested on the Permuted MNIST dataset to evaluate the importance of spatial features.

### Datasets
-   **MNIST**: The standard dataset of handwritten digits.
-   **Noisy MNIST**: Both an externally loaded noisy dataset (`mnist-with-awgn.mat`) and an artificially generated one.
-   **Multi-MNIST**: A dataset containing images with two digits.
-   **Permuted MNIST**: A version of MNIST where the pixels of each image are randomly shuffled.

### Key Experiments
1.  **Data Analysis**: Visualization of class distribution and sample images.
2.  **Feature Map Visualization**: Inspecting the intermediate feature maps of the CNN to understand what the model learns.
3.  **Performance on Noisy Data**: Evaluating the CNN's robustness to noise and the effectiveness of using an Autoencoder as a preprocessing step.
4.  **Multi-Digit Recognition**: Modifying the network to output predictions for two digits simultaneously.
5.  **Impact of Spatial Structure**: Comparing the performance of MLP vs. CNN on permuted data, where the spatial correlation between pixels is destroyed.

### Requirements
-   Python 3.x
-   PyTorch
-   Torchvision
-   NumPy
-   Pandas
-   Matplotlib
-   Scikit-learn
-   Weights & Biases (`wandb`)
-   Pillow
-   SciPy

You can install the dependencies using pip:
```bash
pip install torch torchvision numpy pandas matplotlib scikit-learn wandb Pillow scipy
