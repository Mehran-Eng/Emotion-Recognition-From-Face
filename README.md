# 😃 Face Emotion Recognition  

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange?logo=tensorflow)
![Keras](https://img.shields.io/badge/Keras-Deep%20Learning-red?logo=keras)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-green?logo=opencv)
![Flask](https://img.shields.io/badge/Flask-Web%20App-black?logo=flask)
![License](https://img.shields.io/badge/License-MIT-yellow)

---

## 📘 Project Overview
**Face Emotion Recognition** is an AI-based deep learning project designed to detect and classify human emotions from facial expressions in real time.  
Using **Convolutional Neural Networks (CNNs)**, the model predicts emotions such as **Anger, Happiness, Disgust, Sadness, Surprise, Neutral,** and **Fear** from input facial images or live webcam feeds.

---

## 📂 Dataset
**Dataset:** [FER2013 - Facial Expression Recognition Dataset](https://www.kaggle.com/deadskull7/fer2013)

The dataset consists of **35,887 grayscale facial images**, each labeled under **7 emotion categories**:
- 😠 Anger  
- 😄 Happiness  
- 😣 Disgust  
- 😢 Sadness  
- 😲 Surprise  
- 😐 Neutral  
- 😨 Fear  

This dataset provides a strong base for building robust emotion recognition systems.

---

## ⚙️ Technologies & Libraries Used
- **Programming Language:** Python  
- **Frameworks:** TensorFlow, Keras  
- **Computer Vision:** OpenCV  
- **Web Framework:** Flask  
- **Data Handling:** NumPy, Pandas  
- **Visualization:** Matplotlib  

---

## 🚀 How to Run Locally

### Step 1: Clone the Repository  
```bash
git clone https://github.com/yourusername/Face_Emotion_Recognition.git
cd Face_Emotion_Recognition
````

### Step 2: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 3: Run the Application

```bash
python app.py
```

After successful execution, open your browser and navigate to:
👉 **[http://127.0.0.1:5000/](http://127.0.0.1:5000/)**

You can now upload an image or use your webcam for real-time emotion detection!

---

## 🧠 Model Architecture

The model uses a **Convolutional Neural Network (CNN)** architecture for feature extraction and classification.

**Architecture Highlights:**

* Multiple **Conv2D + MaxPooling** layers for feature learning
* **Flattening layer** to convert feature maps into a 1D vector
* **Dense layers** with activation functions for classification
* **Softmax output** for predicting 7 emotion categories

![Model Architecture](https://github.com/venugopalkadamba/Face_Emotion_Recognition/blob/master/model.png)

---

## 😊 Emotions Detected in Image

The model can recognize and label emotions accurately from uploaded or live images.

![Emotion Detection](https://github.com/venugopalkadamba/Face_Emotion_Recognition/blob/master/All_Emotions_Detection.jpg)

---

## 🧾 Results & Performance

* Achieved **high accuracy** on FER2013 validation set
* Real-time emotion detection with webcam input
* Lightweight Flask web app interface

---

## 🧑‍💻 Author

**Mehran Ullah**
AI/ML Engineer | Deep Learning & Computer Vision Enthusiast
📧 [mehranullahcse33@gmail.com](mailto:mehranullahcse33@gmail.com)
🔗 [GitHub](https://github.com/Mehran-Eng) | [LinkedIn](https://linkedin.com/in/mehran-ullah)

---

## 🪪 License

This project is licensed under the **MIT License** – feel free to use and modify for educational purposes.

---

⭐ **If you like this project, give it a star on GitHub!**

```

