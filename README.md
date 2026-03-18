# 🧠 TensorFlow & Keras — A Practical Introduction

![Python](https://img.shields.io/badge/Python-3.x-blue?style=flat&logo=python)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange?style=flat&logo=tensorflow)
![Keras](https://img.shields.io/badge/Keras-High--Level%20API-red?style=flat&logo=keras)
![Platform](https://img.shields.io/badge/Platform-Google%20Colab-yellow?style=flat&logo=googlecolab)
![License](https://img.shields.io/badge/License-MIT-green?style=flat)

A comprehensive beginner-to-intermediate notebook covering the core concepts of **TensorFlow** and **Keras** — from tensor fundamentals to building and training a neural network on a real dataset.

---

## 📌 Overview

This notebook serves as a hands-on guide to understanding and working with TensorFlow and Keras. It walks through the foundational building blocks of TensorFlow and then applies them using Keras to train a classification model on the classic **Iris dataset**.

---

## 📂 Contents

### 1. 🔷 Introduction to TensorFlow
- What is TensorFlow? (data flow graphs, numerical computation)
- Key features: multi-dimensional array support, fast debugging
- Real-world applications: face detection, language translation

### 2. 📐 Tensors
- What is a tensor? (n-dimensional vectors/matrices)
- Tensor **ranks** explained with visual diagrams

### 3. ⚙️ Core TensorFlow Operations
| Operation | Description |
|-----------|-------------|
| `tf.constant()` | Create immutable tensors |
| `tf.Variable()` | Create mutable in-memory tensors |
| `tf.zeros()` / `tf.ones()` | Initialize zero/one tensors |
| `tf.reshape()` | Reshape tensors |
| `tf.cast()` | Type conversion between dtypes |
| `tf.transpose()` | Transpose a matrix |
| `tf.matmul()` | Matrix multiplication |
| `tf.concat()` | Concatenate tensors along an axis |
| `tf.random.uniform()` | Generate random tensors |

### 4. 🔷 Introduction to Keras
- Keras as the official high-level API of TensorFlow 2.x
- Overview of model-building APIs: `Sequential`, `Functional`

### 5. 🌸 Neural Network on the Iris Dataset
A complete machine learning pipeline built with Keras:
- **Dataset**: Iris flower classification (`Iris.csv`)
- **Preprocessing**: Label encoding, train-test split (80/20)
- **Model Architecture**:
  ```
  Input → Dense(8, ReLU) → Dense(6, ReLU) → Dense(4, ReLU) → Dense(2, Sigmoid) → Output
  ```
- **Compilation**: Adam optimizer, Mean Squared Error loss
- **Training**: 50 epochs, batch size of 32
- **Prediction**: `model.predict()` on test data

---

## 🛠️ Technologies Used

- **Python 3.x**
- **TensorFlow 2.x**
- **Keras** (via `tensorflow.keras`)
- **Scikit-learn** — `MinMaxScaler`, `LabelEncoder`, `train_test_split`, `mean_squared_error`
- **Pandas** — data loading and manipulation
- **NumPy** — numerical operations
- **Matplotlib / Seaborn** — data visualization

---

## 🚀 Getting Started

### Run on Google Colab (Recommended)
Click the badge below to open directly in Colab:

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/)

> Upload the notebook and the `Iris.csv` dataset to your Colab environment before running.

### Run Locally

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/your-repo-name.git
   cd your-repo-name
   ```

2. **Install dependencies**
   ```bash
   pip install tensorflow keras scikit-learn pandas numpy matplotlib seaborn scipy
   ```

3. **Launch Jupyter Notebook**
   ```bash
   jupyter notebook Tensorflow___keras.ipynb
   ```

---

## 📊 Dataset

- **Name**: Iris Dataset
- **File**: `Iris.csv`
- **Features**: SepalLengthCm, SepalWidthCm, PetalLengthCm, PetalWidthCm
- **Target**: Species (encoded as integers via `LabelEncoder`)
- **Source**: [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/iris)

---

## 📈 Results

The model is trained for **50 epochs** with the Adam optimizer. Predictions are generated on the held-out test set using `model.predict()`.

---

## 🙌 Acknowledgements

- [TensorFlow Documentation](https://www.tensorflow.org/api_docs)
- [Keras Documentation](https://keras.io/)
- [Scikit-learn Documentation](https://scikit-learn.org/)
- Iris dataset from the UCI Machine Learning Repository

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

> ⭐ If you found this helpful, consider giving the repo a star!
