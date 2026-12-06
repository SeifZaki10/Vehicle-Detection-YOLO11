# Vehicle Detection Using YOLO11

## Overview

A computer vision project that detects and classifies vehicles in images using a custom-trained YOLO11n object detection model.

The model is trained to identify 12 different vehicle categories, including cars, buses, and trucks of various sizes.

## Technologies Used
# Vehicle Detection Using YOLO11

## Overview

A computer vision project that detects and classifies vehicles in images using a custom-trained YOLO11n object detection model.

The model is trained to identify 12 different vehicle categories, including cars, buses, and trucks of various sizes.

## Technologies Used

- Python
- YOLO11n (Ultralytics)
- Roboflow
- OpenCV
- PyTorch
- Matplotlib
- Google Colab

## Features

- Multi-class vehicle detection
- Bounding box localization
- Custom dataset training
- Transfer learning
- Model performance evaluation
- Image inference and visualization

## Training Configuration

| Parameter | Value |
|---|---|
| Model | YOLO11n |
| Image Size | 640 × 640 |
| Maximum Epochs | 30 |
| Batch Size | 16 |
| Early Stopping Patience | 5 |
| Number of Classes | 12 |

## Validation Results

| Metric | Score |
|---|---:|
| mAP@50 | 44.7% |
| mAP@50:95 | 31.7% |
| Precision | 50.2% |
| Recall | 57.1% |

The model achieved an AP@50 of 80.2% on the car category. Performance varies across vehicle categories, with underrepresented classes presenting additional challenges.

## Getting Started

1. Open `Vehicle_Detection.ipynb` in Google Colab.
2. Enable GPU acceleration.
3. Store your Roboflow API key in Colab Secrets as `ROBOFLOW_API_KEY`.
4. Run the notebook to download the dataset, train the model, and evaluate its performance.

## Future Improvements

- Address class imbalance.
- Improve detection performance.
- Implement real-time vehicle tracking.
- Add vehicle counting and traffic analysis.
- Support video-based inference.

## Author

Seif Mohamed Zaki
- Python
- YOLO11n (Ultralytics)
- Roboflow
- OpenCV
- PyTorch
- Matplotlib
- Google Colab

## Features

- Multi-class vehicle detection
- Bounding box localization
- Custom dataset training
- Transfer learning
- Model performance evaluation
- Image inference and visualization

## Training Configuration

| Parameter | Value |
|---|---|
| Model | YOLO11n |
| Image Size | 640 × 640 |
| Maximum Epochs | 30 |
| Batch Size | 16 |
| Early Stopping Patience | 5 |
| Number of Classes | 12 |

## Validation Results

| Metric | Score |
|---|---:|
| mAP@50 | 44.7% |
| mAP@50:95 | 31.7% |
| Precision | 50.2% |
| Recall | 57.1% |

The model achieved an AP@50 of 80.2% on the car category. Performance varies across vehicle categories, with underrepresented classes presenting additional challenges.

## Getting Started

1. Open `Vehicle_Detection.ipynb` in Google Colab.
2. Enable GPU acceleration.
3. Store your Roboflow API key in Colab Secrets as `ROBOFLOW_API_KEY`.
4. Run the notebook to download the dataset, train the model, and evaluate its performance.

## Future Improvements

- Address class imbalance.
- Improve detection performance.
- Implement real-time vehicle tracking.
- Add vehicle counting and traffic analysis.
- Support video-based inference.

## Author

Seif Mohamed Zaki# Vehicle-Detection-YOLO11
Custom vehicle detection model using YOLO11, Roboflow, and OpenCV to detect and classify 12 vehicle categories.
