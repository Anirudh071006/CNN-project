# 🐱🐶 Cats vs Dogs Image Classification using CNN

This project is a Convolutional Neural Network (CNN) built using TensorFlow and Keras to classify images of cats and dogs.

---

## 📌 Project Overview

The model is trained on the "cats_vs_dogs" dataset from TensorFlow Datasets.  
It uses multiple convolutional layers followed by dense layers for binary image classification.

---

## 🧠 Model Architecture

- Conv2D (32 filters) + ReLU
- MaxPooling
- Conv2D (64 filters) + ReLU
- MaxPooling
- Conv2D (128 filters) + ReLU
- MaxPooling
- Flatten Layer
- Dense (512 units) + ReLU
- Dropout (0.5)
- Output Layer (1 unit, Sigmoid activation)

---

## ⚙️ Technologies Used

- Python
- TensorFlow
- Keras
- TensorFlow Datasets

---

## 📂 Dataset

Dataset used:
- `cats_vs_dogs` from TensorFlow Datasets

Images are resized to 150x150 and normalized before training.

---

## 🚀 How to Run the Project

1. Install dependencies:

```
pip install tensorflow tensorflow-datasets
```

2. Run the Python file:

```
python filename.py
```

---

## 📊 Training Details

- Optimizer: Adam
- Loss Function: Binary Crossentropy
- Metrics: Accuracy
- Epochs: 10
- Batch Size: 32

---

## 🎯 Output

The model predicts:
- 0 → Cat
- 1 → Dog

---

## 📌 Future Improvements

- Add Data Augmentation
- Add EarlyStopping
- Use Transfer Learning (MobileNet / VGG16)
- Save model using model.save()

---

## 👨‍💻 Author

Anirudh Verma  
Deep Learning Project 🚀
