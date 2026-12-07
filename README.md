# UAV Object Detection and Tracking

A computer vision project for detecting and tracking objects in UAV (Unmanned Aerial Vehicle) footage using a pretrained YOLO11n model and ByteTrack.

## Project Overview

This project explores object detection and multi-object tracking in aerial traffic footage. It uses a pretrained YOLO11n model to detect objects and ByteTrack to assign and maintain tracking IDs across video frames.

The project focuses on applying computer vision techniques to UAV footage without training a custom detection model.

## Technologies Used

- Python
- OpenCV
- PyTorch
- Ultralytics YOLO11n
- ByteTrack
- Matplotlib
- Jupyter Notebook
- PyYAML

## Project Structure

```text
UAV-Object-Detection-Tracking/
├── configs/
│   └── bytetrack_custom.yaml
├── data/
│   └── raw/
├── models/
├── notebooks/
│   ├── 01_opencv_fundamentals.ipynb
│   ├── 02_pytorch_fundamentals.ipynb
│   ├── 03_object_detection.ipynb
│   └── 04_object_tracking.ipynb
├── outputs/
│   ├── detection/
│   └── tracking/
├── .gitignore
└── README.md
```

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/khanim-abdullayeva/UAV-Object-Detection-Tracking.git
cd UAV-Object-Detection-Tracking
```

### 2. Create a Virtual Environment

```bash
conda create -n uav-cv python=3.12
conda activate uav-cv
```

### 3. Install Dependencies

```bash
pip install ultralytics opencv-python matplotlib jupyter pyyaml
```

Install PyTorch according to your system configuration using the official [PyTorch installation guide](https://pytorch.org/get-started/locally/).

### 4. Download the Model

Download the pretrained YOLO11n weights and place `yolo11n.pt` inside the `models/` directory.

### 5. Prepare Input Data

Place your input UAV image and video inside `data/raw/`.

### 6. Run the Notebooks

```bash
jupyter notebook
```

Run the notebooks in numerical order, starting with `01_opencv_fundamentals.ipynb`.

## Implementation

### 1. OpenCV Fundamentals

Explored image processing, video handling, frame extraction, and basic computer vision operations.

### 2. PyTorch Fundamentals

Practiced fundamental PyTorch concepts, including tensors, neural network components, and model operations.

### 3. Object Detection

Applied pretrained YOLO11n to detect objects in an aerial image and video footage.

### 4. Object Tracking

Integrated ByteTrack to track detected objects across video frames and assign tracking IDs.

Also investigated tracking inconsistencies, including ID switches and duplicate tracks.

## Results

### Input Video

- Resolution: 1280 × 720
- Frame rate: 59.94 FPS
- Frame count: 834
- Duration: Approximately 13.91 seconds

### Detection Results

| Object Class | Detections |
|---|---:|
| Person | 1,682 |
| Car | 654 |
| Motorcycle | 124 |
| Truck | 25 |
| Bird | 13 |
| Skateboard | 14 |
| Snowboard | 2 |

A total of 26 unique tracking IDs were generated throughout the video.

These counts represent frame-level detections, not unique physical objects.

## Tracking Analysis

Several tracking inconsistencies were identified during evaluation:

- ID switches: The same person received different tracking IDs.
- Duplicate tracks: Multiple IDs were assigned to the same person.
- Track fragmentation: A continuous object trajectory was split into separate tracking identities.

Increasing `track_buffer` from 30 to 60 did not resolve the observed ID switch.

Changing `match_thresh` from 0.8 to 0.9 also did not eliminate the duplicate tracking problem.

An IoU of 0.5713 was measured between two bounding boxes belonging to the same person at frame 405.

## Limitations

- Some objects received different tracking IDs during the video.
- Duplicate tracks were observed for the same person.
- Some false-positive classifications occurred.
- Small aerial objects can be difficult to classify accurately.
- The pretrained model was not fine-tuned on a UAV-specific dataset.

## Future Improvements

- Evaluate tracking performance using additional UAV videos.
- Explore alternative tracking algorithms.
- Improve detection accuracy for small aerial objects.
- Evaluate performance using tracking metrics such as IDF1 and HOTA.
- Experiment with UAV-specific datasets.

## Notes

The pretrained model weights, raw video files, and generated output videos are not included in this repository.

Users should provide their own input footage and obtain the pretrained YOLO11n weights before running the notebooks.