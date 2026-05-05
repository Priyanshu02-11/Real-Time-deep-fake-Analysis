# 🎭 Real-Time Deepfake Detection System

## 📌 Overview
The **Real-Time Deepfake Detection System** is a hybrid AI-based solution designed to detect manipulated media (deepfakes) in real-time. The system combines **Convolutional Neural Networks (CNNs)** and **Vision Transformers (ViTs)** to analyze both local and global inconsistencies in images and videos.
<img width="1815" height="883" alt="Screenshot 2026-05-05 113105" src="https://github.com/user-attachments/assets/751eb8bf-bb9c-4092-afe5-9eca8b93d788" />
<img width="1775" height="869" alt="Screenshot 2026-05-05 113122" src="https://github.com/user-attachments/assets/a216d1ba-640d-48f1-9e4f-ad64f77ad0ae" />

With the rapid growth of AI-generated content, this project aims to combat:
- Identity fraud  
- Misinformation  
- Digital manipulation  
- Fake media threats  

---

## 🚀 Features
- 🔍 Real-time deepfake detection
- 🧠 Hybrid AI model (CNN + Vision Transformer)
- 🎥 Video & image analysis
- 📊 Confidence score output
- ⚡ Low latency processing
- 🌐 Scalable architecture

---

## 🏗️ System Architecture
Input (Video/Image/Webcam)
↓
Frame Extraction
↓
Face Detection (MTCNN / Haar Cascade)
↓
Preprocessing
↓
Hybrid Model (CNN + ViT)
↓
Classification (Real / Fake)
↓
Output (Result + Confidence Score)


---

## 🧠 Technologies Used

### 🔹 Backend
- Python
- Flask / FastAPI

### 🔹 AI & Machine Learning
- PyTorch / TensorFlow
- CNN (ResNet / EfficientNet)
- Vision Transformer (ViT)
- Hugging Face Transformers

### 🔹 Computer Vision
- OpenCV
- PIL (Pillow)

### 🔹 Audio Processing
- Librosa
- SpeechBrain

### 🔹 Database
- MongoDB

### 🔹 Frontend
- HTML, CSS, JavaScript
- (Optional: React.js)

---

## 📂 Dataset Used
- FaceForensics++
- DeepFake Detection Challenge (DFDC)
- Celeb-DF
- Custom webcam data

---

## ⚙️ Installation

```bash
# Clone the repository
git clone https://github.com/your-username/deepfake-detection.git

# Navigate to project folder
cd deepfake-detection

# Install dependencies
pip install -r requirements.txt

# Run the application
python app.py
