# 👕 Fashion-MNIST: Deep Learning Computer Vision

## 🎯 Business Objective
Automating product categorization in e-commerce is essential for scaling marketplaces. This project uses Deep Learning (Neural Networks) to classify 70,000 retail images into 10 distinct categories (T-shirts, Trousers, Sneakers, etc.).

## 🧠 Engineering Insights
* **Architecture:** Sequential Dense Neural Network with ReLU activation and Dropout layers for regularization.
* **Normalization:** Pixel matrices (0-255) scaled to (0-1) for mathematical stability during gradient descent.
* **Visual Verification:** Automated reshaper to convert 784-pixel arrays back into 28x28 image grids for human audit.

## 🤖 Model Performance
* **Framework:** TensorFlow & Keras
* **Output:** Softmax probability distribution across 10 retail categories.

## 🛠️ Tech Stack
* **Python** (NumPy, Pandas)
* **Deep Learning:** TensorFlow, Keras
* **Visualization:** Matplotlib
