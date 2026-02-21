TinyML: IMU-Based Human Activity Recognition (HAR)
This project implements a complete TinyML pipeline for recognizing human activities using wrist-mounted inertial sensors. The system collects 6-axis IMU data from an Arduino Nicla Vision, processes it through a custom feature engineering pipeline,

🎯 Project Objectives
Data Collection: Capture raw Accelerometer (A_x, A_y, A_z) and Gyroscope (G_x, G_y, G_z) data at a 50Hz sampling frequency.
Feature Engineering: Implement a sliding window-based extraction logic to transform raw temporal data into statistical features.
Model Development: Train and evaluate a classification model (Random Forest) capable of distinguishing between 12 distinct activities.
Edge Deployment: Deploy the trained model for real-time inference on hardware.

🛠️ Technical Specifications
Data Acquisition
Hardware: Arduino Nicla Vision.

Sampling Rate: 50 Hz.

Data Volume: Approximately 9,000 samples (~3 minutes) per activity.

Activities: 12 classes including Sitting, Standing, Walking, Jogging, Cycling, Stair-Up, Stair-Down, Phone Interaction, Eating with Spoon, and Pick & Place.

Gemini said
Here is a professional README file for your GitHub repository, TinyML-Human-Activity-Recognition-IMU, incorporating the specific technical details from your IISc assignment and the files you've uploaded.

TinyML: IMU-Based Human Activity Recognition (HAR)
This project implements a complete TinyML pipeline for recognizing human activities using wrist-mounted inertial sensors. The system collects 6-axis IMU data from an Arduino Nicla Vision, processes it through a custom feature engineering pipeline, and uses a machine learning model to perform real-time activity classification.

🎯 Project Objectives
Data Collection: Capture raw Accelerometer (A 
x
​
 ,A 
y
​
 ,A 
z
​
 ) and Gyroscope (G 
x
​
 ,G 
y
​
 ,G 
z
​
 ) data at a 50Hz sampling frequency.

Feature Engineering: Implement a sliding window-based extraction logic to transform raw temporal data into statistical features.

Model Development: Train and evaluate a classification model (Random Forest) capable of distinguishing between 12 distinct activities.

Edge Deployment: Deploy the trained model for real-time inference on hardware.

🛠️ Technical Specifications
Data Acquisition
Hardware: Arduino Nicla Vision.

Sampling Rate: 50 Hz.

Data Volume: Approximately 9,000 samples (~3 minutes) per activity.

Activities: 12 classes including Sitting, Standing, Walking, Jogging, Cycling, Stair-Up, Stair-Down, Phone Interaction, Eating with Spoon, and Pick & Place.

Feature Engineering
The raw data is processed using a sliding window approach:

Window Size (N): 20 samples.

Overlap: 50% between consecutive windows.

Extracted Features: 10 time-domain features per channel, including Mean, Standard Deviation, Max, Min, Range, and Energy.

Machine Learning Model
Algorithm: Random Forest Classifier.

Evaluation Metrics: Accuracy and Confusion Matrix.

Results: Achieved high classification accuracy across both static and dynamic activities.

🚀 Deployment & Demo
The deployment phase uses the same windowing and feature extraction logic utilized during training. The model provides real-time feedback, successfully demonstrating classification for at least 5 distinct activities in a live environment.

🎓 Acknowledgments
Developed as part of Assignment #1 for the TinyML course at the Indian Institute of Science (IISc), Bengaluru.
