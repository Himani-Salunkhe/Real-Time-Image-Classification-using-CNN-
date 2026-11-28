# Real-Time Image Classification using CNN

This project uses a webcam and a pretrained MobileNetV2 convolutional neural network (CNN) to classify what it sees in real time. The model uses ImageNet weights and displays its top prediction and confidence on the camera feed.

> **Note:** The current script performs general ImageNet classification. It does not train a model or use the `CrackDataset` folders (`Positive` and `Negative`).

## Requirements

- Python version supported by TensorFlow
- A working webcam
- Internet access the first time the model is loaded, so TensorFlow can download the pretrained weights

## Setup on Windows (CMD)

Open Command Prompt in the project folder and create a virtual environment:

```cmd
py -m venv .venv
.venv\Scripts\activate
python -m pip install --upgrade pip
python -m pip install opencv-python numpy tensorflow
```

## Run

With the virtual environment activated, run:

```cmd
python Marvellous_Realtime_Image_Classification.py
```

The program opens the default webcam, predicts the most likely ImageNet label for each frame, and overlays the label and confidence on the video. Press **q** in the video window to exit.

## How it works

1. Loads MobileNetV2 with pretrained ImageNet weights.
2. Captures frames from the default webcam.
3. Converts each frame from BGR to RGB, resizes it to 224 × 224 pixels, and preprocesses it for MobileNetV2.
4. Displays the top predicted class and confidence on the original frame.
5. Releases the webcam and closes the display window when you quit.

## Troubleshooting

- If the camera does not open, check that it is connected, not in use by another application, and allowed in your operating system's camera privacy settings.
- If the first launch fails while loading model weights, check your internet connection and try again.
- If TensorFlow cannot be installed, check that your Python version and system architecture are supported by the TensorFlow release you are installing.
