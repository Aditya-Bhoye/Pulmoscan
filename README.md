# 🫁 PulmoScan – Lung Cancer Detection using CNN

PulmoScan is a deep learning-based system that detects lung cancer from **CT scan images** using a **Convolutional Neural Network (CNN)**.

The model analyzes lung CT scans and predicts whether the patient condition is:

* **Normal**
* **Benign Tumor**
* **Malignant Tumor**

The goal of this project is to support **early lung cancer detection** by providing an automated analysis of CT scan images.

---

## 🚀 Features

* Lung cancer detection using **CT scan images**
* Deep Learning **CNN architecture**
* Multi-class classification
* Automatic feature extraction from medical images
* High accuracy medical image classification

---

## 🧠 Model Architecture

PulmoScan uses a **Convolutional Neural Network (CNN)** consisting of:

1. Convolution Layers – extract image features
2. ReLU Activation – introduce non-linearity
3. Max Pooling – reduce dimensionality
4. Fully Connected Layers – learn classification patterns
5. Softmax Layer – final prediction output

The model learns patterns from **lung CT scan images** and classifies them into three categories.

---

## 📊 Dataset

The dataset consists of **lung CT scan images** categorized into:

* **Normal** – Healthy lung tissue
* **Benign** – Non-cancerous tumor
* **Malignant** – Cancerous tumor

All images are preprocessed before training:

* Image resizing
* Normalization
* Data augmentation (optional)

---

## ⚙️ Technologies Used

* Python 🐍
* TensorFlow / Keras
* OpenCV
* NumPy
* Matplotlib

---

## 🖥️ How It Works

1️⃣ Input CT Scan Image
2️⃣ Image preprocessing
3️⃣ Feature extraction using CNN
4️⃣ Classification by trained model
5️⃣ Output prediction (Normal / Benign / Malignant)

---

## ▶️ How to Run the Project

Clone the repository:

git clone https://github.com/Aditya-Bhoye/Pulmoscan.git

Navigate to project folder:

cd Pulmoscan

Install dependencies:

pip install -r requirements.txt

Run the model:

python main.py

---

## 📈 Output

The model analyzes CT scan images and predicts:

* Normal Lung
* Benign Tumor
* Malignant Tumor

---
