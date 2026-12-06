# YOLO-Based Glove Measurement System

A computer-vision system developed to automate glove dimension measurement using **YOLOv8 instance segmentation, geometric image processing, and ArUco-based pixel-to-millimetre calibration**.

## Project Overview

This project explores the application of deep learning and computer vision to automate the measurement of key glove dimensions from captured images.

A trained YOLOv8 segmentation model identifies two regions:

- **Glove** – the upper/main portion of the glove.
- **Cuff** – the lower portion of the glove.

The detected segmentation regions are processed using geometric calculations to determine the required dimensions. An ArUco marker with a known physical size provides a reference for converting pixel measurements into millimetres.

The measurement pipeline combines deep learning-based segmentation, contour extraction, geometric processing, and reference-based image calibration to obtain physical glove dimensions.

The project also explored two inference approaches: **Ultralytics/PyTorch and ONNX**, using the same underlying measurement methodology.

## Main Features

- YOLOv8-based glove and cuff segmentation.
- Automated geometric measurement from segmentation boundaries.
- ArUco marker-based pixel-to-real-world calibration.
- Extraction of five key glove dimensions.
- Contour-based geometric analysis.
- Automated glove and cuff region separation.
- Annotated visualization of detected regions and measurements.
- Numerical measurement reports.
- PyTorch and ONNX inference experimentation.

## Technologies Used

- Python
- YOLOv8 Large Segmentation
- Ultralytics
- PyTorch
- ONNX Runtime
- OpenCV and ArUco
- NumPy
- SciPy
- LabelMe
- Google Colab

## Dataset and Model Training

The dataset contains **344 annotated glove images**.

The images were annotated using LabelMe with two segmentation classes:

| Class | Description |
|---|---|
| Glove | Upper/main portion of the glove |
| Cuff | Lower portion of the glove |

The annotations were prepared in YOLO segmentation format, and the YOLOv8 segmentation model was trained using Google Colab.

The implementation uses a trained **YOLOv8 Large segmentation model** for identifying glove and cuff regions.

## Measurement Pipeline

The measurement process combines deep learning-based segmentation with geometric image processing.

1. Capture glove images using a consistent camera setup.
2. Detect the glove and cuff using the trained YOLOv8 segmentation model.
3. Extract segmentation boundaries and relevant geometric features.
4. Determine the glove orientation using the detected cuff geometry.
5. Apply geometric measurement algorithms to identify the required dimensions.
6. Use the ArUco reference marker to calculate the pixel-to-millimetre scale.
7. Generate measurement visualizations and numerical results.

## Glove Measurements

The system calculates five glove dimensions:

| Measurement | Description |
|---|---|
| C – Cuff Top Width | Width across the top of the cuff |
| B – Cuff Height | Height of the cuff |
| E – Upper Glove Height | Height from the cuff–glove separation line to the top of the glove |
| F – Full Glove Height | Complete height from the bottom of the cuff to the top of the glove |
| D – Glove Width | Width calculated using the glove outline and geometric measurement procedure |

The glove width calculation uses detected glove geometry, a turning point, and horizontal measurement lines to determine the required width.

## Reference-Based Calibration

An ArUco marker is used as a physical reference to convert image measurements into millimetres.

The calibration configuration uses:

- **Dictionary:** `DICT_6X6_50`
- **Marker ID:** `0`
- **Physical marker size:** 171 mm

The reference image and glove measurement images must be captured at the same camera height and under a consistent imaging setup.

Camera position, orientation, focus, and marker configuration should remain consistent to reduce measurement errors.

## Measurement Results

The system was evaluated using **30 test images**, including 10 images with slight rotation.

Four measurements from each image were compared against actual measurements taken using a measuring device with a least count of 1 mm.

This produced a total of 120 measurement comparisons.

| Deviation | Number of measurements | Percentage |
|---|---:|---:|
| Within 1 mm | 99 / 120 | 82.50% |
| Within 1.5 mm | 17 / 120 | 14.17% |
| Within 2 mm | 4 / 120 | 3.33% |
| **Total within 2 mm** | **120 / 120** | **100%** |

**Key Result:** All 120 measurement comparisons were within 2 mm deviation, with 82.50% of the measurements falling within 1 mm deviation.

## Inference and Deployment Approaches

Two inference approaches were explored:

| Approach | Framework | Model Format |
|---|---|---|
| PyTorch Inference | Ultralytics / PyTorch | `.pt` |
| ONNX Inference | ONNX Runtime | `.onnx` |

Both approaches follow the same measurement workflow and produce the same types of outputs.

The ONNX model was exported from the trained PyTorch model to investigate an alternative inference approach.

## Important Image Acquisition Conditions

For reliable measurement results:

- Use the same camera height for the reference and glove images.
- Keep camera position and orientation consistent.
- Disable autofocus where possible and maintain fixed focus.
- Ensure the lower cuff edge is visible.
- Position the glove with the thumb on the left side of the image.
- Avoid image rotations greater than 10°.
- Ensure the ArUco marker settings match the actual reference marker.

## Additional Calibration Testing

An additional calibration experiment was conducted using ArUco markers to evaluate the reference-based measurement approach.

The experiment uses a known-size reference marker to calculate the image scale in pixels per millimetre, then applies that scale to another marker to estimate its perimeter.

This provides an additional validation approach for marker detection and reference-scale calibration.

## Project Scope and Contributions

This project demonstrates the integration of deep learning and geometric computer vision for an automated industrial measurement application.

Key areas of development and experimentation included:

- Custom image annotation and dataset preparation.
- YOLOv8 instance segmentation model training.
- Glove and cuff region identification.
- Contour extraction and geometric image processing.
- ArUco-based reference-scale calibration.
- Automated dimensional measurement.
- PyTorch and ONNX inference experimentation.
- Quantitative measurement evaluation.

## Source Code Availability

**The source code for this project is not publicly available.**

The project was developed as part of industrial engineering work. This repository serves as a technical portfolio presentation of the project, its methodology, technologies, development work, and evaluation results.

The implementation, source files, trained model weights, and associated development resources are not included in this public repository.