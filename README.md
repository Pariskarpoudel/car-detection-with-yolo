# Car Detection with YOLO
An object detection system that identifies and localizes cars in images using the YOLO (You Only Look Once) algorithm, applied to an autonomous driving scenario.

## What it does
- Loads a pretrained YOLO model and its class/anchor box data
- Filters raw YOLO output using a confidence score threshold to discard low-probability boxes
- Applies non-max suppression to remove overlapping duplicate boxes for the same object
- Runs the full pipeline on road images to draw bounding boxes with class labels around detected cars
- Visualizes final detections overlaid on the original image

## Note
Assignment from the [Convolutional Neural Networks](https://www.coursera.org/learn/convolutional-neural-networks) course, part of the Deep Learning Specialization by DeepLearning.AI.
