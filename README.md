# Neural-Network-for-Linear-Regression-y-3x1-4x2-
Neural Network for Linear Regression ($y = 3x_1 + 4x_2$)This repository contains a simple, 
single-layer Neural Network (Perceptron) built from scratch (or using framework-based implementations like PyTorch/TensorFlow) to solve a linear regression problem.
The goal of the network is to learn the underlying linear function:
$$y = 3x_1 + 4x_2
$$Given inputs $x_1$ and $x_2$, 
the model trains to find the optimal weights ($w_1 = 3, w_2 = 4$) and a bias ($b = 0$) that minimize the prediction error.
🚀 Features
-->Custom Dataset Generation: Synthetically generates data points based on the target equation with optional Gaussian noise.

-->Single-Layer Perceptron: Uses a minimal neural network architecture perfectly suited for linear regression.

-->Loss Visualization: Tracks and plots the Mean Squared Error (MSE) loss reduction over epochs.

-->Weight Inspection: Prints the learned weights at the end of training to verify they converge toward 3 and 4.
🛠️ Installation & Setup
1. Clone the repository:
git clone https://github.com/YOUR_USERNAME/Neural-Network-for-Linear-Regression-y-3x1-4x2-.git
cd Neural-Network-for-Linear-Regression-y-3x1-4x2-
2.Install dependencies:
Make sure you have Python installed, then install the required libraries:
pip install numpy matplotlib
💻 Usage
Run the main script to generate data, train the neural network, and evaluate the results:
python main.py
Example Output
During training, you should see the loss steadily decrease, followed by the final trained parameters:
Epoch 100/500 - Loss: 0.1423
Epoch 200/500 - Loss: 0.0084
Epoch 300/500 - Loss: 0.0001
...
Training Complete!
Learned Weight 1 (w1): 2.998
Learned Weight 2 (w2): 4.001
Learned Bias (b): 0.0003
📊 How it Works
The neural network uses a simple linear activation function. For each forward pass,
 it calculates:
$$\hat{y} = w_1x_1 + w_2x_2 + b$$
