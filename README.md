# Smart Driving: Integrating EEG and Computer Vision for Safety Monitoring

![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.19.0-FF6F00?logo=tensorflow&logoColor=white)
![sklearn](https://img.shields.io/badge/scikit--learn-1.6.1-F7931E?logo=scikitlearn&logoColor=white)
![Ultralytics](https://img.shields.io/badge/Ultralytics-8.4.24-00ADEF)
![License](https://img.shields.io/badge/License-MIT-green)

Multidimensional framework integrating **EEG signal processing**, **image classification**, and **object detection** to monitor and classify driver safety states. 

Course project for *Digital Signal and Image Management* - Università degli Studi di Milano-Bicocca.

---

## Results

### 01. EEG Cognitive State Classification (1D)

| Model | Feature Set | Macro F1 |
|---|---|---|
| **Random Forest** | **Combined** | **0.662 ± 0.074** |
| SVM | Combined | 0.646 ± 0.073 |
| KNN | Combined | 0.634 ± 0.067 |

3-class classification (Focused, Unfocused, Drowsed) from raw EEG signals. Leave-One-Subject-Out cross-validation across 5 subjects.

### 02. Distracted Driving Detection (2D - Images)

| Model | Accuracy | F1 | Loss |
|---|---|---|---|
| **CNN from Scratch** | **0.948** | **0.95** | 0.399 |
| MobileNet V2 (Transfer Learning) | 0.933 | 0.93 | 0.234 |

5-class image classification (Safe Driving, Texting Phone, Talking Phone, Turning, Other Activities).

### 03. Object Detection

| Model | Precision | Recall | mAP50 | mAP50-95 |
|---|---|---|---|---|
| YOLOv8 | 0.886 | 0.849 | 0.905 | 0.645 |
| YOLOv11 | 0.890 | 0.848 | 0.907 | 0.645 |
| YOLOv8 Balanced | 0.888 | 0.855 | 0.910 | 0.648 |
| **YOLOv11 Balanced** | **0.881** | **0.860** | **0.909** | **0.652** |

5 object classes: Open Eye, Closed Eye, Cigarette, Phone, Seatbelt.