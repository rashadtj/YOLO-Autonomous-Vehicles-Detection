## Contributors
* [Ahmad AlKhawaldeh](https://github.com/12amkh)
* [Rashad Jarbou](https://github.com/rashadtj)

# YOLOv8 Real-Time Object Detection for Self-Driving Applications

## Introduction
Object detection is critical for applications like autonomous vehicles, requiring both high speed and strict accuracy. This project implements **YOLOv8** (using pre-trained `yolov8m.pt` weights) to robustly identify and localize pedestrians, vehicles, and traffic signs in real-time.

## Dataset Details
* **Source:** Kaggle Self-Driving Cars dataset (over 10,000 labeled images).
* **Classes:** Cars, trucks, persons, bicycles, and traffic lights.
* **Preprocessing:** Data shuffling, class balancing, and bounding box validation.

## Methodology
* Fine-tuning the **YOLOv8m** model on the annotated dataset.
* Adjusting confidence and Intersection over Union (IoU) thresholds for optimal results.
* Evaluation and inference visualization using Pandas and Matplotlib.

## Performance & Challenges
* **Results:** Average confidence levels for detections ranged from **85% to 95%**.
* **Challenges:** Small object detection was less accurate, and handling overlapping bounding boxes required complex thresholding.

