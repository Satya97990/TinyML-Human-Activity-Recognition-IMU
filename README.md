# TinyML: IMU-Based Human Activity Recognition (HAR)

This project implements a complete TinyML pipeline for recognizing human activities using wrist-mounted inertial sensors. The system collects 6-axis IMU data from an Arduino Nicla Vision, processes it through a custom feature engineering pipeline, and uses a machine learning model to perform real-time activity classification.

> **Coursework note:** This project was done as **Assignment 1** for the course **CP 330: Edge AI**, taught by **Prof. Pandarasamy Arjunan**, at the **Indian Institute of Science (IISc), Bengaluru**, in 2026.

## 🎯 Project Objectives

- **Data Collection:** Capture raw accelerometer (A_x, A_y, A_z) and gyroscope (G_x, G_y, G_z) data at a 50 Hz sampling frequency.
- **Feature Engineering:** Implement a sliding window-based extraction logic to transform raw temporal data into statistical features.
- **Model Development:** Train and evaluate a classification model (Decision Tree) capable of distinguishing between 13 distinct activities.
- **Edge Deployment:** Deploy the trained model for real-time inference on hardware.

## 🛠️ Technical Specifications

### Data Acquisition

- **Hardware:** Arduino Nicla Vision.
- **Sampling Rate:** 50 Hz.
- **Data Volume:** Approximately 9,000 samples (~3 minutes) per activity.
- **Activities (13 classes):** Sitting, Standing, Walking (normal pace), Brisk Walk, Jogging, Jumping, Cycling, Stair Up, Stair Down, Sit-Stand-Sit, Phone Interaction, Eating with Spoon, and Pick & Place.

### Feature Engineering

The raw data is processed using a sliding window approach:

- **Window Size (N):** 20 samples.
- **Overlap:** 50% between consecutive windows (step size = 10).
- **Extracted Features:** 10 time-domain features per channel: mean, min, max, standard deviation, range, RMS, energy, mean absolute deviation, IQR, and zero-crossing rate.

### Machine Learning Model

- **Algorithm:** Decision Tree Classifier (entropy criterion, max depth 13, min samples split 2), chosen after comparing a few depth and split settings.
- **Evaluation Metrics:** Accuracy and Confusion Matrix.
- **Results:** 94.87% accuracy on the test set (2,592 windows), across both static and dynamic activities.

## 🚀 Deployment & Demo

The deployment phase uses the same windowing and feature extraction logic utilized during training. The model provides real-time feedback, successfully demonstrating classification for at least 5 distinct activities in a live environment.

## 📂 Files

- `model_development.ipynb`: data loading, feature extraction, training and evaluation.
- `model_deployment.py`: MicroPython script for real-time inference on the Nicla Vision.
- `processed_features.csv`: extracted feature dataset.
- `*.csv` (one per activity): raw IMU recordings.
- `Report.pdf`: assignment report.

## 🎓 Acknowledgments

Developed as part of Assignment 1 for **CP 330: Edge AI** (Prof. Pandarasamy Arjunan) at the Indian Institute of Science (IISc), Bengaluru.
