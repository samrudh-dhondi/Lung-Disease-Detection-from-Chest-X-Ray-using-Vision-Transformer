# 🫁 Lung Disease Detection from Chest X-Ray using Vision Transformer (ViT)

## 📌 Overview
This project implements a deep learning–based medical image classification system to detect **Pneumonia** and **Tuberculosis** from chest X-ray images using a **Vision Transformer (ViT)** model.  
The system captures global image features and demonstrates strong generalization and robustness across disease classes.

The model is trained and evaluated on a dataset of **1200+ chest X-ray images**, achieving **96% classification accuracy**.

---

## 🚀 Key Features
- Detection of **Pneumonia** and **Tuberculosis** from chest X-ray images  
- Vision Transformer (ViT) architecture for global feature representation  
- Image preprocessing and data augmentation for improved generalization  
- Model evaluation using accuracy, precision, recall, and confusion matrices  
- High classification accuracy (**96%**)

---

## 🧠 Model Architecture
- Vision Transformer (ViT)
  - Patch embedding
  - Multi-head self-attention
  - Transformer encoder blocks
  - Classification head

---

## 📊 Dataset
- **Total images:** 1200+  
- **Classes:**
  - Normal
  - Pneumonia
  - Tuberculosis
- **Preprocessing:**
  - Image resizing
  - Normalization
  - Data augmentation (rotation, flipping)

*(Dataset sourced from publicly available chest X-ray datasets.)*

---

## 📈 Results
| Metric | Value |
|------|------|
| Accuracy | **96%** |
| Precision | High |
| Recall | High |

Model robustness was validated using confusion matrices and performance trend analysis.

---

## 🛠️ Tech Stack
- **Language:** Python  
- **Deep Learning:** TensorFlow / Keras  
- **Model:** Vision Transformer (ViT)  
- **Data Processing:** NumPy, OpenCV  
- **Visualization:** Matplotlib  
- **Environment:** Jupyter Notebook  

