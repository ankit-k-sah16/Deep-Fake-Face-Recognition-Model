# Deepfake Face Recognition using MTCNN & TensorFlow
## 🚀 Overview

This project focuses on detecting deepfake faces in images and videos using deep learning techniques. With the increasing spread of manipulated media, the goal of this project is to identify forged facial content by analyzing extracted facial features.

The system leverages MTCNN (Multi-task Cascaded Convolutional Networks) for accurate face detection and extraction, followed by a TensorFlow-based model for classification.

## 🎯 Key Features

  Face detection using MTCNN
  
  Supports both image and video-based inputs
  
  Deep learning model for binary classification (Real vs Fake)
  
  Automated pipeline: face extraction → preprocessing → prediction
  
  Model evaluation using accuracy and loss metrics
  
## 🛠️ Tech Stack

Language: Python

Framework: TensorFlow / Keras

Face Detection: MTCNN

Computer Vision: OpenCV

Libraries: NumPy, Pandas, Matplotlib

## 🧠 Methodology

1. Face Extraction

    Used MTCNN to detect and crop faces from images and video frames

    Ensures the model focuses only on relevant facial regions

2. Data Preprocessing

    Resizing images to uniform dimensions

    Normalization for better model performance

    Conversion of video into frames for processing

3. Model Training

    Built a deep learning classification model using TensorFlow

    Input: Extracted face images

    Output: Binary classification (Real / Fake)

## 📂 Dataset

Dataset Used: DeepfakeTIMIT

Contains both real and deepfake videos

Preprocessing included:
      
    Frame extraction from videos
   
    Face detection using MTCNN
   
    mage normalization

      
## 📊 Results

Metric	                     Value

Training Accuracy  :          50.52%

Validation Accuracy	   :     50.00%

Training Loss	        :       0.6978

Validation Loss        :      0.6933

## 💡 Note:

The model performance indicates that detecting deepfakes is a highly challenging problem, especially with limited data and a basic architecture. This project primarily focuses on building the end-to-end pipeline for deepfake detection.

## 📸 Output

Displays prediction: Real / Fake

Works on both images and extracted video frames


## 💡 What I Learned

Practical implementation of face detection using MTCNN

Building an end-to-end deep learning pipeline

Handling video-to-frame processing

Challenges involved in deepfake detection tasks

Importance of data quality and model architecture


## 🚧 Future Improvements

Improve accuracy using transfer learning (ResNet, EfficientNet)

Increase dataset size for better generalization

Implement real-time detection system

Deploy using Streamlit or Flask

Apply data augmentation techniques


## 📌 Applications

  Fake media detection

  Social media content verification

  Cybersecurity and digital forensics

------------

## 🧑‍💻 Author

Ankit Kumar Sah

Data Science & AI Enthusiast
