# Vehicle Detection and Video Monitoring System

A web-based application for automatic vehicle detection and classification in video footage recorded near a checkpoint or barrier gate.

The application uses TensorFlow.js and the COCO-SSD object detection model to identify vehicles, display detection results, and visualize the video analysis process directly in the browser.

## Features

- **Vehicle Detection:** Recognizes different types of vehicles, including cars, trucks, buses, and motorcycles.
- **MP4 Video Support:** Upload and analyze MP4 video files.
- **Large File Support:** Supports video files up to 2 GB.
- **Real-Time Visualization:** Displays detection results as the video is processed.
- **Detection Bounding Boxes:** Highlights recognized vehicles with red bounding boxes.
- **Confidence Scores:** Displays the predicted vehicle class and detection confidence.
- **Playback Controls:** Start, pause, and reset the analysis process.
- **Progress Tracking:** A progress bar indicates the current position in the video.

## How It Works

1. Upload an MP4 video file.
2. Click **Start Analysis** to begin processing.
3. Watch the video as the application detects vehicles.
4. View bounding boxes around detected objects, along with their predicted classes and confidence scores.
5. Use the playback controls to pause or reset the analysis.

### Detection Visualization

Detected vehicles are highlighted with red bounding boxes. Each box displays:
- The predicted vehicle category.
- The model's confidence score.

The progress bar tracks the current position in the video.

## Technology Stack

| Technology | Purpose |
|---|---|
| **TensorFlow.js** | Machine learning inference in the browser |
| **COCO-SSD** | Pre-trained object detection model |
| **HTML5 Video API** | Video loading and playback |
| **Canvas API** | Rendering detection results and bounding boxes |

## Requirements

- A modern web browser:
  - Google Chrome
  - Microsoft Edge
  - Mozilla Firefox
- Internet connection to load the machine learning models.
- A device with sufficient processing power for video analysis.

## Usage

1. Open the web application.
2. Click **Choose Video File**.
3. Select an MP4 video (up to 2 GB).
4. Click **Start Analysis**.
5. Observe the vehicle detection results.
6. Use **Pause** to temporarily stop the analysis.
7. Click **Reset** to clear the current results and restart.

## Additional Challenge: The Tourist Problem

**Problem:** A tent is located at the North Pole. A traveler moves south, then east, and finally north, returning to the starting point.

**Solution:** The tent is located at the geographic North Pole (90° N).

At the North Pole, every direction leads south. Therefore, after moving south, east, and then north by the appropriate distances, the traveler can return to the starting point.

## Limitations

- Detection accuracy depends on video quality, lighting conditions, camera angle, and object visibility.
- The application relies on the COCO-SSD model, so detection performance is limited by the model's supported object categories and capabilities.
- Video processing performance depends on the hardware and browser environment.
- An internet connection is required to load the detection models.

## Project Goals

The project demonstrates the practical application of browser-based machine learning and computer vision for automated vehicle monitoring.

It combines object detection, video processing, and interactive visualization in a web application without requiring a separate desktop application.
