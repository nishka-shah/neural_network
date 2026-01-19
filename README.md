# Digit Recognizer: Neural Network from Scratch (NumPy+Pandas)

A raw Python implementation of a 2-layer neural network to classify handwritten digits (0-9) using the MNIST dataset. This project builds the network entirely from scratch using **NumPy** and linear algebra, without relying on deep learning frameworks like TensorFlow or PyTorch.

## Overview
This project demonstrates the fundamental mathematics behind neural networks. It implements forward propagation, backpropagation, and gradient descent manually to achieve ~85% accuracy on the MNIST dataset.

## Architecture
The network consists of three layers:
* **Input Layer ($A^{[0]}$):** 784 neurons (corresponding to flattened $28 \times 28$ pixel images).
* **Hidden Layer 1 ($A^{[1]}$):** 10 neurons with **ReLU** activation.
* **Output Layer ($A^{[2]}$):** 10 neurons with **Softmax** activation (representing probabilities for digits 0-9).

**Key Concepts Implemented:**
* ReLU & Softmax Activation Functions
* One-Hot Encoding of labels
* Forward & Backward Propagation (Chain Rule)
* Gradient Descent Optimization
* Batch Training

**Rough Notes and Math:**
![IMG_0111](https://github.com/user-attachments/assets/be70f329-17a6-4476-9b1a-f470408e84f2)
