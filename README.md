# Object-Detection-Using-Deep-Learning
🧠This project demonstrates real-time object detection using YOLOv8 (You Only Look Once) deep learning model and OpenCV. The system can detect and classify multiple objects in images and live video streams with high accuracy and speed.


📖 Overview

This project demonstrates real-time object detection using YOLOv8 (You Only Look Once) deep learning model and OpenCV. The system can detect and classify multiple objects in images and live video streams with high accuracy and speed.

Object detection is a crucial task in computer vision, enabling applications like autonomous driving, surveillance, retail analytics, and smart assistants.

🚀 Features

🎥 Real-time Webcam Detection – Detects objects live from your webcam.

📸 Snapshot Capture – Save annotated frames with bounding boxes & labels.

⚡ YOLOv8 Integration – Utilizes state-of-the-art pretrained models from Ultralytics.

📊 FPS Counter – Displays real-time performance for monitoring.

🖼️ Customizable Thresholds – Adjust confidence levels and image size for speed/accuracy trade-offs.

🔄 Extensible – Can be trained with custom datasets for domain-specific detection.

🛠️ Tech Stack

Python 🐍

OpenCV – Image processing & visualization

Ultralytics YOLOv8 – Deep learning model for object detection

NumPy / Pathlib – Utilities for handling data and file management

📂 Project Workflow

Load YOLOv8 Pretrained Model (yolov8n.pt or yolov8s.pt)

Access Webcam or Video Feed via OpenCV

Run Model Inference on each frame

Annotate Frame with bounding boxes & labels

Display in Real-Time with FPS and control keys:

Press q → Quit

Press s → Save snapshot

📸 Sample Output

🔍 Detected objects such as person, car, laptop, bottle, phone with bounding boxes and confidence scores in live video.

<img width="1920" height="1080" alt="Screenshot (366)" src="https://github.com/user-attachments/assets/ebf15b19-d137-45e1-a448-988545866248" />


📦 Installation

Clone the repository and install dependencies:

git clone https://github.com/yourusername/Object-Detection-DeepLearning.git
cd Object-Detection-DeepLearning

# Create venv (optional)
python -m venv .venv
.\.venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt


Run the project:

python main.py

🔮 Future Enhancements

✅ Train YOLOv8 on custom datasets

✅ Add object tracking with IDs

✅ Export results to CSV / JSON reports

✅ Deploy as a Streamlit Web App

📌 Use Cases

🚗 Autonomous Vehicles – Detect pedestrians, cars, traffic signs

🏪 Retail Analytics – Monitor customer behavior & product tracking

🎥 Surveillance – Real-time monitoring for security applications

🖼️ AI Research – Benchmarking deep learning models

✨ This project is a great starting point for anyone interested in Computer Vision, AI, and Deep Learning applications.
