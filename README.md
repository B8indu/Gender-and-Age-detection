🎯 Objective

To build a system that can approximately detect the gender and age of a person from a facial image or live webcam feed.

📌 About the Project

This project uses Deep Learning and OpenCV to predict the gender and age group of a person from a single face image.
Pre-trained models developed by Tal Hassner and Gil Levi (Adience benchmark) are used for accurate predictions.

🔍 Predictions

Gender: Male, Female

Age Groups:

(0–2), (4–6), (8–12), (15–20)

(25–32), (38–43), (48–53), (60–100)

Instead of predicting an exact age, the problem is treated as a classification task. This approach is more reliable due to real-world challenges such as lighting conditions, makeup, facial expressions, and image quality.

📊 Dataset

Dataset Used: Adience Benchmark Dataset

Source: Kaggle – Adience Dataset

Details:

26,580 images

2,284 subjects

8 age categories

Real-world images with variations in pose, lighting, and noise

Collected from Flickr under Creative Commons (CC) license

The models used in this project are pre-trained on this dataset.

🛠️ Libraries Required

Make sure the following Python libraries are installed:

OpenCV

pip install opencv-python


Argparse

pip install argparse

📁 Project Structure

├── opencv_face_detector.pbtxt

├── opencv_face_detector_uint8.pb

├── age_deploy.prototxt

├── age_net.caffemodel

├── gender_deploy.prototxt

├── gender_net.caffemodel

├── detect.py

├── sample images

📄 File Description

.pb / .pbtxt → TensorFlow face detection model (binary & text format)

.prototxt → Network configuration (Caffe)

.caffemodel → Trained weights for age & gender models

detect.py → Main script for detection

🚀 Usage
🔹 Step 1: Download the Repository

Clone or download the repository and navigate to the project folder.

🔹 Step 2: Detect Age & Gender from an Image
python detect.py --image <image_name>


📌 Note: The image must be in the same directory as the project files.

🔹 Step 3: Detect Age & Gender Using Webcam
python detect.py

⛔ Stop Execution

Press Ctrl + C to terminate the program.
