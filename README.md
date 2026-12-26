# 🧠 Human Brain Tumour Detection using Deep Learning

This project focuses on detecting brain tumours from MRI images using Deep Learning techniques and deploying the model through a web-based application.

## 📌 Project Overview
Human Brain Tumour Detection is a healthcare-focused AI project that uses a Convolutional Neural Network (CNN) to classify MRI images as glioma, meningioma, pituitary tumour or healthy brain. The system provides accurate predictions through an easy-to-use web interface.

🏆 **1st Place**, BE Final Year Project, KVG College of Engineering (2025)

## 🚀 Features
- MRI image upload and prediction
- CNN-based deep learning model
- High accuracy and optimized performance
- Web-based interface for real-time results
- End-to-end AI model deployment

## 🧠 Model Details
- Algorithm: Convolutional Neural Network (CNN)
- Dataset: 12,000+ MRI images
- Accuracy: ~97%
- Techniques used:
  - Data preprocessing
  - Image augmentation
  - Hyperparameter tuning

## 🛠️ Tech Stack
- **Programming Language:** Python
- **Deep Learning:** TensorFlow, Keras
- **Backend:** Flask
- **Frontend:** HTML, CSS, JavaScript
- **Tools:** VS Code, Git, GitHub

## ⚙️ How It Works
1. User uploads an MRI image
2. Image is preprocessed and resized
3. CNN model analyzes the image
4. System predicts the tumour type, or a healthy brain
5. Result is displayed on the web interface

## ▶️ How to Run the Project
```bash
# Clone the repository
git clone https://github.com/Prajwalps2603/Human_Brain_Tumor_Detection.git

# Navigate to project directory
cd Human_Brain_Tumor_Detection/braininfant

# Install dependencies (Python 3.10)
pip install flask flask-mysqldb tensorflow numpy pillow opencv-python matplotlib requests beautifulsoup4 wikipedia

# Create a MySQL database named accounts, then import ../accounts.sql into it

# Run the application
python app.py
```
