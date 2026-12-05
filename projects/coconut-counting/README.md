# Coconut Detection, Tracking and Counting Using Computer Vision

## Project Overview

This project explores AI-based coconut detection, tracking, and counting using Computer Vision and Deep Learning techniques.

The main objective was to investigate the possibility of achieving effective object detection using a relatively small number of annotated training images.

Two object detection architectures, **YOLOv8n** and **D-FINE**, were investigated through small-dataset training experiments. Additionally, **ByteTrack** was used with YOLOv8 for tracking individual coconuts across video frames.

The work involved image annotation, dataset preparation, model training, detection, object tracking, and visual result evaluation.

## Project Objectives

- Investigate automated coconut detection using computer vision.
- Prepare and annotate coconut image datasets.
- Experiment with object detection using a limited number of training images.
- Investigate YOLOv8n and D-FINE detection architectures.
- Explore the performance of D-FINE-S with a small training dataset.
- Implement object tracking using ByteTrack.
- Demonstrate coconut detection and tracking in video sequences.

## Dataset Preparation and Annotation

Coconut images were prepared and manually annotated for object detection model training.

The full annotated dataset contains:

| Dataset | Number of Images |
|---|---:|
| Training | 745 |
| Validation | 187 |
| **Total** | **932** |

An example of the image annotation process is shown below.

![Coconut Image Annotation](Labelling.jpg)

## Object Detection Models

### 1. YOLOv8n

YOLOv8n was investigated for coconut object detection using relatively small datasets.

Experiments included:

- Initial experiment: 30 training images and 5 validation images.
- Demonstration experiment: 50 images with 100 training epochs.

**Google Colab:** [YOLOv8n Training Notebook](https://colab.research.google.com/drive/1rreJdGoj-0ovBMRKwkzvpjHeKKkTaUnh?usp=sharing)

**Demonstration:** [Watch YOLOv8n Detection and Tracking](https://drive.google.com/file/d/1cb3g92coOn6itMmUpcULgkfOJGaU-z72/view?usp=drive_link)

### 2. D-FINE-S

D-FINE was investigated as an alternative object detection architecture.

The D-FINE-S configuration was used for the small-dataset experiment.

The main experiment used:

| Parameter | Configuration |
|---|---|
| Architecture | D-FINE-S |
| Training images | 50 |
| Validation images | 10 |
| Total images | 60 |
| Training environment | Google Colab |
| Compute device | CUDA GPU |

The experiment focused on investigating object detection using a limited number of annotated images.

**Google Colab:** [D-FINE Training Notebook](https://colab.research.google.com/drive/1ds8TiO4wVMFSQus_DiXBqo5d09iS8ZUz?usp=sharing)

**Demonstration:** [Watch D-FINE Detection and Tracking](https://drive.google.com/file/d/1S77OcKYPzfDYpBQRyORikI1kCxA5_00w/view?usp=sharing)

## Object Tracking Using ByteTrack

ByteTrack was integrated with YOLOv8 detection results to track individual coconuts across consecutive video frames.

The tracking implementation assigns unique IDs to detected objects, allowing individual coconuts to be followed throughout a video sequence.

The tracking approach was demonstrated using conveyor-belt video footage.

## Experimental Overview

| Model | Dataset | Training Epochs |
|---|---|---:|
| YOLOv8n | 30 training + 5 validation images | — |
| YOLOv8n | 50 images | 100 |
| D-FINE-S | 50 training + 10 validation images | — |
| D-FINE | 60 images | 100 |

The experiments focused on investigating object detection approaches with limited training data.

## Technologies and Tools

- Python
- PyTorch
- YOLOv8n
- D-FINE / D-FINE-S
- ByteTrack
- OpenCV
- Google Colab
- Computer Vision
- Deep Learning
- Image Annotation

## Key Contributions

- Coconut image dataset preparation and annotation.
- Small-dataset object detection experimentation.
- YOLOv8n model training and experimentation.
- D-FINE-S model training and experimentation.
- Investigation of different object detection architectures.
- ByteTrack integration for multi-object tracking.
- Video-based coconut detection and tracking demonstrations.

## Dataset and Project Resources

**Full Annotated Dataset**

The complete dataset contains 745 training images and 187 validation images.

[Access Coconut Dataset on Google Drive](https://drive.google.com/drive/folders/1ai6qD9dS6cE2aEkyugDK1pEdCuOaKg2L?usp=drive_link)

---

**Note:** This repository provides a portfolio-level overview of selected project activities and demonstrations. Certain implementation details and development resources are not publicly disclosed due to company policies.