# AI_male_female_detection
This project detect the gender(male and female) by using face.

# Real-Time Gender Detection System using Deep Learning

## Overview
This project is a real-time gender detection system developed using Python, OpenCV, and Deep Learning. It captures live video from a webcam, detects human faces, and predicts the gender (Male/Female) using pre-trained Deep Neural Network (DNN) models.

## Features
- Real-time webcam detection
- Face detection using OpenCV DNN
- Gender prediction (Male/Female)
- Bounding box around detected face
- Live gender label display
- Fast and lightweight implementation

## Technologies Used
- Python
- OpenCV
- Deep Learning (DNN)
- Caffe Pre-trained Model

## Project Structure

```
Real-Time-Gender-Detection/
│── main.py
│── opencv_face_detector.pbtxt
│── opencv_face_detector_uint8.pb
│── gender_deploy.prototxt
│── gender_net.caffemodel
│── README.md
```

## Requirements

Install the required library:

```bash
pip install opencv-python
```

## How to Run

1. Clone the repository

```bash
git clone https://github.com/YourUsername/Real-Time-Gender-Detection.git
```

2. Open the project folder.

3. Update the model file paths if required.

4. Run the project

```bash
python main.py
```

5. Press **Q** to exit the application.

## How It Works

1. Captures live video from the webcam.
2. Detects faces using the OpenCV DNN Face Detector.
3. Extracts the detected face region.
4. Passes the face to the pre-trained Gender Detection Model.
5. Displays the predicted gender with a bounding box.

## Output

- Detects face in real time.
- Predicts gender as **Male** or **Female**.
- Displays the result on the webcam screen.

## Future Improvements

- Age Detection
- Face Recognition
- Attendance System Integration
- Multiple Face Tracking
- Better Accuracy using Modern Deep Learning Models

## Author

**Subhan Raza**

## License

This project is created for educational and learning purposes.
