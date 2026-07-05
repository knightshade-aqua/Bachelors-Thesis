# 🌊 Underwater Marine Life & Plastic Waste Detection using Deep Learning

> A Raspberry Pi-based computer vision system that detects underwater marine life and plastic waste in real time while logging GPS coordinates for environmental monitoring.

![Python](https://img.shields.io/badge/Python-3.7-blue)
![TensorFlow](https://img.shields.io/badge/TensorFlow-Lite-orange)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-green)
![Raspberry%20Pi](https://img.shields.io/badge/Hardware-Raspberry%20Pi-red)

---

## 📖 Project Overview

Plastic pollution has become one of the most pressing environmental challenges affecting marine ecosystems. Locating and monitoring underwater waste is a difficult and time-consuming task, particularly in large aquatic environments.

This project presents a **low-cost embedded vision system** capable of detecting plastic waste and marine life using a **Raspberry Pi**, **TensorFlow Lite**, and **computer vision**. The system performs real-time object detection while simultaneously recording GPS coordinates, allowing detected waste to be geographically referenced.

Developed as part of my Bachelor's Thesis, this project combines **embedded systems**, **deep learning**, and **image processing** into a complete end-to-end solution.

---

## ✨ Key Features

- 🐟 Detects marine life (Mackerel)
- ♻️ Detects underwater plastic waste:
  - Plastic Bottles
  - Plastic Bags
  - Bottle Caps
- 📍 Logs GPS coordinates using a Neo-6M GPS module
- 📷 Runs on Raspberry Pi with a Pi Camera
- 🧠 TensorFlow Lite inference for embedded deployment
- 📦 Custom dataset creation and annotation pipeline
- ⚡ Lightweight SSD MobileNet V2 model optimized for edge devices

---

## 🛠 Technologies Used

### Hardware

- Raspberry Pi 3B+
- Raspberry Pi Camera V1
- Neo-6M GPS Module
- 32GB SD Card

### Software

- Python
- TensorFlow
- TensorFlow Lite
- OpenCV
- Keras
- LabelImg
- Google Colab
- Raspberry Pi OS

---

## 🧠 Machine Learning Pipeline

```text
Collect Images
      │
      ▼
Resize Images (300×300)
      │
      ▼
Data Augmentation
      │
      ▼
Image Annotation (LabelImg)
      │
      ▼
Generate TFRecords
      │
      ▼
Train SSD MobileNet V2
      │
      ▼
Export TensorFlow Lite Model
      │
      ▼
Deploy to Raspberry Pi
```

---

## 🔍 Detection Pipeline

```text
Pi Camera
     │
Capture Image
     │
Resize Image
     │
TensorFlow Lite
     │
Object Detection
     │
Bounding Boxes
     │
Save Detection
```

At the same time, the GPS module continuously records:

- Latitude
- Longitude
- UTC Time
- Date

allowing every detection to be linked with its location.

---

## 📂 Dataset

A custom dataset was created specifically for this project.

### Classes

- Plastic Bottle
- Plastic Bag
- Bottle Cap
- Mackerel

Dataset preparation included:

- Image collection
- Image resizing
- Data augmentation
- Manual annotation using LabelImg
- XML to CSV conversion
- TFRecord generation

---

## 📊 Results

The trained model achieved the following performance:

| Class | Accuracy |
|--------|---------:|
| Plastic Bottle | **86.3%** |
| Plastic Bag | **72.2%** |
| Bottle Cap | **48.3%** |
| Mackerel | **87.8%** |

Bottle caps proved to be the most challenging class due to their small size and frequent clustering, while bottles, bags, and fish achieved strong detection performance.

---

## 💡 Challenges

During this project, I addressed several engineering challenges, including:

- Building a custom object detection dataset from scratch
- Training an embedded-friendly deep learning model
- Optimizing inference for Raspberry Pi hardware
- Synchronizing image acquisition with GPS logging
- Deploying TensorFlow Lite for real-time inference on an edge device

---

## 🚀 Future Improvements

Potential improvements include:

- Support for additional marine species
- Detection of more categories of marine debris
- Integration of higher-resolution underwater cameras
- Comparison with modern object detectors (YOLOv8, Faster R-CNN)
- Improved bottle cap detection
- Live visualization of detections on an interactive map

---

## 📁 Repository Structure

```text
.
├── dataset/
├── models/
├── training/
├── scripts/
│   ├── image_resize.py
│   ├── data_augmentation.py
│   ├── object_detection.py
│   ├── gps_logger.py
│   └── xml_to_csv.py
├── images/
├── results/
├── thesis/
└── README.md
```

> **Note:** Update this structure to match your repository.

---

## 📸 Example Results

Add screenshots of your trained model here, for example:

- Plastic bottle detection
- Plastic bag detection
- Bottle cap detection
- Marine life detection
- GPS coordinate logging

Visual examples significantly improve the presentation of your repository.

---

## 🎓 Bachelor's Thesis

**Title:**  
**Underwater Marine Life and Plastic Waste Detection and Control of ROV**

Bachelor of Engineering  
Department of Electronics & Communication Engineering

---

## 👨‍💻 About This Project

This project was completed as part of my Bachelor's Thesis and demonstrates practical experience in:

- Computer Vision
- Deep Learning
- Embedded AI
- Raspberry Pi Development
- Edge Machine Learning
- Image Processing

The project covers the complete development lifecycle—from dataset collection and annotation to model training and deployment on embedded hardware.

---

## 📜 License

This repository is intended for educational and research purposes.

---

## ⭐ If you found this project interesting

Feel free to ⭐ star the repository or reach out if you'd like to discuss embedded AI, computer vision, or deep learning projects.
