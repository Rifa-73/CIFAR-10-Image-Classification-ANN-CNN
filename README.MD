# 🖼️ CIFAR-10 Image Classification using Artificial Neural Network (ANN) and Convolutional Neural Network (CNN)

![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange?logo=tensorflow)
![Keras](https://img.shields.io/badge/Keras-Deep%20Learning-red?logo=keras)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 📖 Project Overview

This project implements image classification on the **CIFAR-10** dataset using two Deep Learning approaches:

- Artificial Neural Network (ANN)
- Convolutional Neural Network (CNN)

The objective is to compare the performance of a traditional ANN with a CNN specifically designed for image classification.

The CNN achieved significantly better performance by learning spatial features directly from images.

---

## 🎯 Objectives

- Understand the CIFAR-10 dataset
- Perform image preprocessing
- Build an ANN model
- Build a CNN model
- Compare ANN and CNN performance
- Evaluate using Confusion Matrix and Classification Report
- Predict custom images

---

## 📂 Dataset

Dataset: **CIFAR-10**

- 60,000 RGB Images
- 10 Classes
- Image Size: 32 × 32

Classes:

- ✈ Airplane
- 🚗 Automobile
- 🐦 Bird
- 🐱 Cat
- 🦌 Deer
- 🐶 Dog
- 🐸 Frog
- 🐴 Horse
- 🚢 Ship
- 🚚 Truck

---

## 🛠 Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- OpenCV
- Scikit-Learn
- Google Colab
- Kaggle API

---

## 📁 Project Structure

```text
CIFAR-10-Image-Classification-ANN-CNN
│
├── images
├── models
├── README.md
├── requirements.txt
├── LICENSE
├── .gitignore
└── CIFAR_10_Image_Classification_using_ANN_and_CNN.ipynb
```

---

## 📊 Results

| Model | Test Accuracy |
|--------|--------------:|
| ANN | 43.21% |
| CNN | **86.07%** |

The CNN outperformed the ANN by learning image features through convolutional layers.

---

## 📷 Output

### CNN Accuracy Curve

<img src="images/Training_accuracy_curve.png" width="700">

---

### CNN Loss Curve

<img src="images/Training_loss_curve.png" width="700">

---

### Confusion Matrix

<img src="images/CNN_confusion_matrix.png" width="700">

---

### ANN vs CNN Accuracy

<img src="images/Accuracy_comparison.png" width="700">

---

### ANN vs CNN Loss

<img src="images/Loss_comparison.png" width="700">

---

## 💾 Saved Model

The trained CNN model is stored in

```text
models/cnn_cifar10_model.keras
```

---

## 🚀 Future Improvements

- Data Augmentation
- Hyperparameter Tuning
- Transfer Learning
- DenseNet
- Vision Transformers (ViT)

---

## 👨‍💻 Author

**Rifa**

B.Tech Student | Deep Learning Enthusiast
