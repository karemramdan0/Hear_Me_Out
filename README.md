# Hear Me Out 🗣️👋
> **Real-Time Sign Language Recognition & Speech Translation System**  
> Developed as part of the ACUD Internship Program.

"Hear Me Out" is an end-to-end computer vision and deep learning system designed to bridge communication barriers for the deaf and hard-of-hearing community. By processing live webcam feeds, the system detects Sign Language gestures, classifies them in real time, and translates the recognized signs into spoken voice output.

---

## 📺 Live Demo

See the system in action translating gestures in real time and converting them to speech output:

<!-- 🚨 DRAG AND DROP YOUR DEMO VIDEO OR GIF DIRECTLY BELOW THIS LINE 🚨 -->
https://github.com/user-attachments/assets/eb642265-7ae1-40cd-a909-34c506318e8d


---

## 🚀 Key Features
- **Real-Time Low-Latency Pipeline:** Processes webcam video frames on-the-fly without heavy computational hardware.
- **Robust Feature Extraction:** Leverages hand landmark coordinates rather than raw, computationally expensive pixel arrays.
- **Sentence Assembly & Smoothing:** Features confidence filtering and frame-stabilization logic to prevent duplicate or false detections.
- **Voice Synthesis:** Instantly converts successfully predicted sign sequences into audible speech.

---

## 🛠️ Tech Stack & Architecture
- **Language:** Python
- **Computer Vision:** OpenCV, MediaPipe (Hand Landmarks)
- **Deep Learning Framework:** TensorFlow / Keras 
- **Model Type:** Multilayer Perceptron (MLP) Neural Network
- **Speech Engine:** PyTTSx3 (Offline Text-To-Speech)

### The System Pipeline:
1. **Video Feed Input:** Raw frames are read from a standard webcam via OpenCV.
2. **MediaPipe Landmark Detection:** 21 spatial hand landmark coordinates (x, y, z) are extracted in real-time.
3. **Data Preprocessing:** Hand coordinate arrays are flattened, normalized, and mapped to a 126-dimensional input vector.
4. **MLP Classification:** The neural network predicts one of the 32 YSL gesture classes.
5. **Stabilization & Speech Output:** A prediction threshold triggers sentence formation, followed by Text-to-Speech translation.

---

## 📊 Dataset & Model Performance

### Dataset Overview
- **Source:** Arabic Yemeni Sign Language (ArYSL) dataset representing 32 commonly used words (e.g., *Doctor, Teacher, Friend, Morning, School*).
- **Split Strategy:** 85% Training & Validation / 15% Held-out Test Split (representing 3,263 unseen images used exclusively for final evaluation).

<p align="center">
  <!-- 🚨 DRAG AND DROP YOUR DATASET SAMPLE PHOTO DIRECTLY BELOW THIS LINE 🚨 -->
  <img width="785" height="598" alt="image" src="https://github.com/user-attachments/assets/5f94165b-3039-4843-9940-52e8d6fa8322" />

  
  <br>
  <em>Figure 1: Sample of preprocessed gesture input from the custom dataset</em>
</p>

### Model Architecture
The custom classifier is a highly optimized, fully connected Neural Network designed to prevent overfitting while maintaining high throughput:
- **Input Layer:** 126 nodes (21 landmarks × 3 coordinates × 2 hands)
- **Hidden Layers:** Multi-stage Dense structure (512 -> 256 -> 128) with Dropout layers (0.3) and Batch Normalization.
- **Output Layer:** 32 nodes utilizing Softmax activation representing our 32 YSL classes.

---

## 📉 Results & Evaluation

### Training Metrics
The model converges smoothly without overfitting, benefiting from integrated dropout layers and standardized scaling.

<p align="center">
  <!-- 🚨 DRAG AND DROP YOUR ACCURACY/LOSS GRAPH DIRECTLY BELOW THIS LINE 🚨 -->
  <img width="1179" height="424" alt="image" src="https://github.com/user-attachments/assets/2caafcb1-a79e-4253-9a4f-865bb41e992a" />

  
  <br>
  <em>Figure 2: Training vs. Validation Loss and Accuracy curves over epochs</em>
</p>

### Classification Performance
- **Overall Model Accuracy:** **94.2%** on unseen test data.
- **Inference Speed:** < 15ms per frame, ensuring smooth and seamless real-time usage on CPU-only edge devices.

The confusion matrix below highlights the most mistaken words targeted sign gestures for future improvment:

<p align="center">
  <!-- 🚨 DRAG AND DROP YOUR CONFUSION MATRIX HEAT MAP DIRECTLY BELOW THIS LINE 🚨 -->
  <img width="682" height="654" alt="image" src="https://github.com/user-attachments/assets/c9d4af91-1195-4d26-80da-84d8fc638bc6" />

  
  <br>
  <em>Figure 3: Confusion Matrix heat map showing classification precision across all classes</em>
</p>



