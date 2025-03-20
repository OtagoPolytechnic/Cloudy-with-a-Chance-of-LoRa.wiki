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



