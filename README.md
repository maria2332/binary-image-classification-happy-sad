<h1 align="center">😊😢 Binary Image Classification (Happy vs Sad)</h1>

<p align="center">
  Academic project developed in <strong>Python</strong> focused on
  <strong>computer vision</strong> and <strong>deep learning</strong>,
  using convolutional neural networks (CNNs) for binary image classification.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white&style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Deep%20Learning-CNN-blue?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Framework-TensorFlow%20%7C%20Keras-orange?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Task-Image%20Classification-success?style=for-the-badge"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Metrics-Accuracy%20%7C%20F1--Score-purple?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Classes-Happy%20%7C%20Sad-yellow?style=for-the-badge"/>
</p>

<p align="center">
  <a href="https://deepwiki.com/maria2332/binary-image-classification-happy-sad" target="_blank">
    <img src="https://img.shields.io/badge/DeepWiki-Documentation-purple?style=for-the-badge"/>
  </a>
</p>

---

## 📚 Project Documentation (External)

An automatically generated documentation view of this repository is available via DeepWiki:

👉 https://deepwiki.com/maria2332/binary-image-classification-happy-sad

---

## 📌 Project Overview

This project addresses a **binary image classification problem**, distinguishing
between images labeled as **Happy** and **Sad** using a **Convolutional Neural Network (CNN)**.

The full workflow includes:
- image preprocessing and normalization,
- model design and training,
- performance evaluation using multiple metrics,
- and visual analysis of results.

---

## 🧠 Model & Methodology

- **Architecture:** Convolutional Neural Network (CNN)
- **Framework:** TensorFlow / Keras
- **Loss function:** Binary Cross-Entropy
- **Optimizer:** Adam
- **Evaluation metrics:**
  - Accuracy
  - Precision
  - Recall
  - F1-score
  - Confusion Matrix

Training and validation curves are analyzed to assess convergence
and detect overfitting.

---

## 📊 Results

The trained model achieves strong and balanced performance on the test set:

- **Accuracy:** ≈ 0.91
- **Macro F1-score:** ≈ 0.91

Both classes (*Happy* and *Sad*) are classified with similar precision and recall,
indicating a robust and well-generalized model.

A confusion matrix and detailed classification report are included
for transparent evaluation.

---

## 🔮 Future Work

- Extend to **multi-class emotion classification**
- Apply **transfer learning** (VGG, ResNet, MobileNet)
- Data augmentation and regularization improvements
- Hyperparameter optimization

---