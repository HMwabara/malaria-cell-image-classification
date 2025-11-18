# 🦠 Malaria Cell Image Classification using MobileNetV2

A deep-learning project for detecting **Parasitized** vs **Uninfected** malaria cell images using **Transfer Learning (MobileNetV2)**. Built as part of the *AI Engineering Beginner Series*.

---

## 📌 Project Overview

This project applies computer vision techniques to classify microscopic blood smear images as either:

* **Parasitized** (infected with malaria parasites) or
* **Uninfected** (normal red blood cells)

Using the **Malaria Cell Images Dataset** from Kaggle, the model leverages **MobileNetV2**, a lightweight and powerful pretrained CNN, to achieve high accuracy with minimal training resources.

This project demonstrates:

* Data preprocessing & augmentation
* Transfer learning
* Model training & validation
* Performance evaluation
* Real-world medical imaging application

---

## 📂 Dataset

**Source:** Kaggle — *Malaria Cell Images Dataset*

The dataset contains:

* **13,780 Parasitized images**
* **13,778 Uninfected images**
* All images sized approx. 120x120 pixels

---

## 🧠 Model Architecture

The project uses **MobileNetV2** with pretrained weights from ImageNet.

### 🔧 Key Components:

* MobileNetV2 (base model, frozen layers)
* GlobalAveragePooling2D layer
* Dense output layer with sigmoid activation
* BinaryCrossentropy loss
* Adam optimizer

---

## 🚀 How to Run (Google Colab)

1. Open the provided `.ipynb` or copy the notebook script into **Google Colab**
2. Install Kaggle & set up API token
3. Download the dataset using Kaggle CLI
4. Preprocess and load data
5. Train MobileNetV2
6. Evaluate accuracy, loss, and generate predictions
7. Upload your own images for testing

---

## 📊 Results

Typical results you can achieve:

* **Accuracy:** 94–98%
* **Loss:** Very low with training
* **Confusion Matrix:** Shows strong performance in both classes

Graphs included:

* Training vs validation accuracy
* Training vs validation loss

---

## 🧪 Testing the Model

You can upload your own blood smear images in Colab:

```
from google.colab import files
uploaded = files.upload()
```

The notebook will:

* Load the image
* Preprocess it
* Run prediction
* Show if the sample is **Parasitized** or **Uninfected**

---

## 📁 Project Structure

```
├── malaria_classifier_mobilenetv2.ipynb
├── datasets/
│   └── cell_images/
│       ├── Parasitized/
│       └── Uninfected/
├── README.md
└── sample_predictions/
