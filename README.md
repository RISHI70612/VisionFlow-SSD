# VisionFlow-SSD

**VisionFlow-SSD** is a lightweight, real-time object detection system powered by OpenCV and MobileNet-SSD. It uses a pre-trained Caffe model to detect 20+ classes of objects (like people, cars, birds, and more) directly from your webcam feed.

![Demo](real_time_output_gif/real_time_output.gif)

## 🚀 Getting Started

Follow these simple steps to run the project on your machine.

### 1. Prerequisites
Make sure you have Python installed. You will need to install a few dependencies:

```bash
pip install opencv-python opencv-contrib-python imutils matplotlib
```

### 2. Run the Project
Navigate to the project directory and run the following command in your terminal:

```bash
python real_time_object_detection.py --prototxt MobileNetSSD_deploy.prototxt.txt --model MobileNetSSD_deploy.caffemodel
```

### 3. Controls
*   **To Exit**: Click on the video window to focus it, then press the **`q`** key.

## 🧠 How It Works
*   **Model**: MobileNet-SSD (Single Shot Detector)
*   **Library**: OpenCV (dnn module)
*   **Input**: Webcam / Video Stream

## 📄 License
This project uses the MobileNet-SSD model. Please refer to `LICENSE` for more details.
