# 🌊 Underwater Plastic Waste Detection Using YOLO11n

An AI-powered underwater plastic waste detection system using **Computer Vision, Deep Learning, and YOLO11n**. The system detects and classifies plastic waste in underwater images, identifying plastic bags, plastic bottles, and other plastic debris using bounding boxes and confidence scores.

## 📌 Project Overview

Plastic pollution is a major threat to marine ecosystems. Detecting underwater plastic waste is challenging because of poor visibility, colour distortion, suspended particles, and complex underwater backgrounds.

This project uses the YOLO11n object detection algorithm to identify plastic waste in underwater images and highlight detected objects with bounding boxes.

## 🎯 Objectives

- Detect plastic waste in underwater images.
- Identify plastic bags, plastic bottles, and other plastic debris.
- Localise detected objects using bounding boxes.
- Display confidence scores for predictions.
- Provide an image-based plastic detection system using Google Colab.

## 🛠️ Technologies Used

- Python
- YOLO11n
- PyTorch
- OpenCV
- Google Colab
- Google Drive
- Ultralytics

## 📂 Dataset

**Dataset:** [Underwater Plastic Pollution Detection – Kaggle](https://www.kaggle.com/datasets/arnavs19/underwater-plastic-pollution-detection)

The original dataset contains 5,130 images divided into:

| Dataset | Number of Images |
|---|---:|
| Training | 3,628 |
| Validation | 1,001 |
| Testing | 501 |
| **Total** | **5,130** |

The original dataset contains 15 classes. For this project, only three plastic-related classes are selected.

### Selected Classes

| Class ID | Class Name | Description |
|---|---|---|
| 0 | pbag | Plastic bags |
| 1 | pbottle | Plastic bottles |
| 2 | plastic | Other plastic waste |

The original annotations are filtered and remapped to create a three-class dataset for YOLO11n training.

## ⚙️ Methodology

1. **Dataset Collection:** Download underwater plastic pollution images from Kaggle.
2. **Dataset Preparation:** Extract images and annotations and filter plastic-related classes.
3. **Model Selection:** Use the lightweight YOLO11n object detection model.
4. **Model Training:** Train using Google Colab GPU.
5. **Image Upload:** Upload an underwater image for prediction.
6. **Plastic Detection:** Identify plastic waste and draw bounding boxes.
7. **Result Visualisation:** Display detected objects with class labels and confidence scores.

## 🧠 Model Configuration

| Parameter | Value |
|---|---|
| Model | YOLO11n |
| Image Size | 640 × 640 |
| Training Epochs | Up to 30 |
| Batch Size | 16 |
| Confidence Threshold | 0.25 |
| Number of Classes | 3 |
| Platform | Google Colab |

## 📊 Model Evaluation

The model is evaluated using the following metrics:

- Precision
- Recall
- F1-score
- Mean Average Precision (mAP@50)
- Mean Average Precision (mAP@50–95)

The reported test-set results are:

| Metric | Score |
|---|---:|
| Precision | 0.789 |
| Recall | 0.526 |
| F1-score | 0.631 |
| mAP@50 | 0.564 |
| mAP@50–95 | 0.411 |

These values should be associated with the specific trained checkpoint and evaluation run documented in the project report.

## 🚀 Project Workflow

```text
Underwater Image
       |
       v
Image Upload
       |
       v
YOLO11n Detection Model
       |
       v
Plastic Waste Detection
       |
       v
Bounding Box Generation
       |
       v
Class Labels + Confidence Scores
       |
       v
Detected Image Output
```

## 💻 How to Run

1. Open Google Colab.
2. Connect Google Drive.
3. Upload or access the prepared dataset.
4. Install the Ultralytics library.
5. Load the YOLO11n model.
6. Train the model using the prepared dataset.
7. Upload an underwater image.
8. Run prediction to detect plastic waste.
9. View and download the detected image.

Install the required library:

```python
!pip install ultralytics
```

Load the trained model:

```python
from ultralytics import YOLO

model = YOLO("best.pt")
```

Upload an image:

```python
from google.colab import files

uploaded = files.upload()
image_path = next(iter(uploaded))
```

Perform detection:

```python
results = model.predict(
    source=image_path,
    conf=0.25,
    save=True
)
```

## 🌱 Future Enhancements

- Underwater video-based plastic detection.
- Real-time plastic waste monitoring.
- Streamlit-based web application.
- Integration with underwater cameras and ROVs.
- Improved detection under low-light and low-visibility conditions.
- Deployment using Edge AI devices.

## 📌 Current Project Scope

The current implementation focuses on **underwater plastic waste detection from uploaded images**. Video detection and real-time monitoring are considered future enhancements.

## 👩‍💻 Project Title

**Underwater Plastic Waste Detection and Monitoring Using Computer Vision and Deep Learning**

---
⭐ If you find this project useful, consider giving the repository a star!
