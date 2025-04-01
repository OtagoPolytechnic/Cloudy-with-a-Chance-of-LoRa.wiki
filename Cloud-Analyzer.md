# Cloud Image Recognition Robot
![image](https://github.com/user-attachments/assets/6d739f3e-d1b4-45a7-86fe-f7e6d806e730)

## Overview
This project involves building a robot equipped with a webcam that captures images of the sky. The images are relayed to a cloud-based AI system, which analyzes the data to determine the current cloud conditions. The results are then displayed on a website, providing real-time cloud coverage updates for the Polytechnic area and city.

## Project Goals
- **Capture Images**: Use a webcam mounted on a robot to periodically take pictures of the sky.
- **Cloud-Based AI Processing**: Send the captured images to an AI system in the cloud for analysis.
- **Classification and Reporting**: Identify cloud types, coverage, and weather conditions.
- **Website Display**: Update a web platform with the latest cloud data for public viewing.

## System Architecture
1. **Robot Hardware**
   - Webcam for capturing images
   - Processing unit (Raspberry Pi 2018)
   - Internet connectivity for uploading images
2. **Cloud AI**
   - Image processing and classification using machine learning models
   - Cloud storage and computing resources
3. **Web Application**
   - Frontend displaying cloud conditions
   - Backend for retrieving processed data from the AI system

## Workflow
1. The robot captures an image at regular intervals.
2. The image is uploaded to the cloud AI system.
3. The AI analyzes the image, classifies cloud types, and determines weather patterns.
4. The processed data is stored in a database.
5. The website fetches and displays the latest cloud information.

![Media](https://github.com/user-attachments/assets/42f6560d-d2ea-4c53-9464-2e5292074b0e)


## Webcam Timelapse Script

This script captures an image every 2 minutes using a Raspberry Pi webcam.

```python
import cv2  # OpenCV for camera access
import time  # Time module to handle delays
from datetime import datetime  # For timestamping images
import os  # OS module to handle directories

# Create a directory to store images if it doesn't exist
save_dir = "/home/pi/webcam_images"  # Path where images will be saved
os.makedirs(save_dir, exist_ok=True)  # Creates directory if not already present

# Initialize the camera
camera = cv2.VideoCapture(0)  # Use the default camera (0)

# Set the camera resolution (adjust based on your camera capability)
camera.set(cv2.CAP_PROP_FRAME_WIDTH, 1920)  # Set width to 1920 pixels
camera.set(cv2.CAP_PROP_FRAME_HEIGHT, 1080)  # Set height to 1080 pixels

print("Webcam script started. Taking pictures every 2 minutes...")

# Infinite loop to capture images at intervals
while True:
    ret, frame = camera.read()  # Capture a single frame from the camera
    
    if ret:  # Check if the frame was successfully captured
        # Generate a timestamp for the image filename
        timestamp = datetime.now().strftime("%Y-%m-%d_%H-%M-%S")
        filename = os.path.join(save_dir, f"image_{timestamp}.jpg")  # Full path for image
        
        cv2.imwrite(filename, frame)  # Save the captured image
        print(f"Captured {filename}")  # Print confirmation message
    else:
        print("Failed to capture image")  # Error message if capture fails
    
    time.sleep(120)  # Wait for 120 seconds (2 minutes) before capturing the next image
```

![image](https://github.com/user-attachments/assets/19d1c79f-e55b-489e-be2a-4f57a4f1d83e)



## Starting the Webcam Timelapse Script

I am excited to begin utilizing the webcam timelapse script to continuously capture images and store them on my Raspberry Pi.

To facilitate seamless access and integration with my frontend website, I will employ SSH for secure file transfers.

My understanding of these processes has been enriched by resources such as [Raspberry Pi Essential Training](https://www.linkedin.com/learning/raspberry-pi-essential-training-14476312/welcome-to-raspberry-pi-essential-training) and [Learning SSH](https://www.linkedin.com/learning/learning-ssh/welcome) on LinkedIn Learning.

These courses have provided me with the necessary knowledge to set up and manage my Raspberry Pi effectively, as well as to utilize SSH for secure and efficient file transfers.

## Using Paramiko to Transfer Images from Raspberry Pi to Local PC

To streamline the process of transferring images captured by the Raspberry Pi's webcam to a local PC at the Polytechnic, we'll use the **Paramiko** library. **Paramiko** is a Python implementation of the SSH protocol that allows for secure remote connections, including file transfers using SFTP (Secure File Transfer Protocol). 

### Why Paramiko?
Paramiko provides a simple and secure way to connect to remote servers, execute commands, and transfer files. In our case, we’ll be using it to upload images taken by the Raspberry Pi to a local PC every time an image is captured. This process is automated, ensuring that the images are safely transferred without needing manual intervention.

### Steps:
1. **Set up SSH Server on the Local PC:**
   First, you will need to ensure that the local PC at the Polytechnic has an **SSH server** running (e.g., OpenSSH). This will allow the Raspberry Pi to securely connect and transfer files over the network.

2. **Install Paramiko on the Raspberry Pi:**
   On the Raspberry Pi, install **Paramiko** using pip:
   ```bash
   pip install paramiko
