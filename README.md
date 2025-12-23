# 🧠 Handwritten Digit Classification using ANN (MNIST)
This project demonstrates the implementation of an **Artificial Neural Network (ANN)** to classify handwritten digits using the **MNIST dataset**.
The model is built using **TensorFlow & Keras** and trained to recognize digits from 0 to 9 with high accuracy.

## 📌 Project Overview
Handwritten digit recognition is a classic problem in **Machine Learning and Deep Learning**.
In this project, an ANN is trained on grayscale images of handwritten digits, where each image is of size 28×28 pixels.
The goal is to correctly classify each digit using a fully connected neural network.

## 📂 Dataset Information
Dataset: MNIST Handwritten Digits<br>
Training Samples: 60,000<br>
Test Samples: 10,000<br>
Image Size: 28 × 28 pixels (grayscale)<br>
Classes: Digits from 0 to 9<br>
The dataset is loaded directly using <code>keras.datasets.mnist.</code>

## ⚙️ Technologies Used
Python<br>
TensorFlow<br>
Keras<br>
Matplotlib<br>
Scikit-learn<br>

## 📈 Results & Performance
Training Accuracy - ~99% <br>
Validation Accuracy - ~97–98% <br>
Test Accuracy - 97.61%<br>

## 📉 Loss & Accuracy Analysis
<ul>Training loss decreases close to zero</ul>
<ul>Validation loss shows slight fluctuations</ul>
<ul>Validation accuracy remains stable</ul>
<ul>This indicates that the model has learned meaningful patterns while maintaining good generalization.</ul>

## 🌱 Key Learnings
<ul>Understanding ANN architecture and working</ul>
<ul>Difference between accuracy and loss</ul>
<ul>Identifying overfitting using validation curves</ul>
<ul>Importance of data normalization</ul>
<ul>Model evaluation on unseen data</ul>
