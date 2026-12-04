# Agricultural UGV with a Vision-Based Navigation System

## Project Overview

This project focuses on developing a low-cost vision-based navigation system for an agricultural unmanned ground vehicle (UGV).

The system uses a single RGB camera to understand the surrounding agricultural road environment, identify traversable paths, and support autonomous navigation without relying on LiDAR, GPS, or additional navigation sensors.

## Objectives

- Develop a vision-based agricultural road understanding system.
- Identify traversable paths and obstacles.
- Estimate the navigation path using semantic segmentation.
- Deploy the trained model on an embedded computing platform.
- Implement navigation control using visual information.

## Technical Methodology

1. **Dataset Preparation:** Prepare and annotate agricultural road images.
2. **Semantic Segmentation:** Train a U-Net model to classify path, obstacle, and background regions.
3. **Model Optimization:** Convert the trained model into TensorFlow Lite format.
4. **Edge Deployment:** Deploy the model on Raspberry Pi 4.
5. **Path Estimation:** Estimate the traversable path using segmentation output.
6. **Navigation Control:** Apply midpoint-based path estimation, obstacle exclusion, and stopping logic.

## Technologies Used

- Python
- U-Net
- Semantic Segmentation
- TensorFlow
- TensorFlow Lite
- OpenCV
- Google Colab
- Raspberry Pi 4

## Implementation Details

- Input: Single RGB camera.
- Computing Platform: Raspberry Pi 4 (8 GB).
- Inference Framework: TensorFlow Lite.
- Observed inference performance: Approximately 3 FPS.
- Operating speed: Approximately 0.5 m/s.

## Key Contributions

- Dataset preparation and annotation.
- Semantic segmentation model development.
- Model conversion and embedded deployment.
- Vision-based path estimation.
- Obstacle-aware navigation logic.

## Resources

- **Google Colab:** [Open Notebook](ADD_FYP_COLAB_LINK)
- **Demonstration:** [Watch Video](ADD_FYP_VIDEO_LINK)

## Project Outcome

The project demonstrates the integration of deep learning-based semantic segmentation with embedded computing for low-cost agricultural robot navigation.