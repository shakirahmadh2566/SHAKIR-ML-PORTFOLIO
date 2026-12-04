# YOLO-Based Glove Measurement System

A computer-vision system that automatically measures glove dimensions from images using **YOLOv8 instance segmentation, geometric image processing, and ArUco-based pixel-to-millimetre calibration**.

## Project Overview

This project was developed to automate the measurement of key glove dimensions from captured images. A trained YOLOv8 segmentation model identifies two regions:

- **Glove** – the upper/main portion of the glove
- **Cuff** – the lower portion of the glove

The detected segmentation regions are processed using geometric calculations to determine the required dimensions. An ArUco marker with a known physical size provides the reference for converting pixel measurements into millimetres.

The project supports two inference options: **Ultralytics/PyTorch** and **ONNX**. Both use the same measurement logic, calibration approach, input images, and output format.

## Main Features

- YOLOv8-based glove and cuff segmentation
- Automated geometric measurement from segmentation boundaries
- ArUco marker-based pixel-to-real-world calibration
- Five glove measurement outputs
- Annotated visualization images
- Numerical measurement reports
- Two inference options: PyTorch and ONNX

## Technologies Used

- Python
- YOLOv8 Segmentation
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

The current implementation uses a trained **YOLOv8 Large segmentation model**.

The training notebook and dataset are maintained separately from the local measurement application.

## Measurement Pipeline

1. Capture glove images using a consistent camera setup.
2. Detect the glove and cuff using the trained YOLOv8 segmentation model.
3. Extract the segmentation boundaries and relevant geometric features.
4. Determine the glove orientation using the detected cuff geometry.
5. Apply the geometric measurement algorithms.
6. Use the ArUco reference marker to calculate the pixel-to-millimetre scale.
7. Generate measurement visualizations and numerical results.

## Measurements

The system calculates five glove dimensions:

| Measurement | Description |
|---|---|
| C – Cuff Top Width | Width across the top of the cuff |
| B – Cuff Height | Height of the cuff |
| E – Upper Glove Height | Height from the cuff–glove separation line to the top of the glove |
| F – Full Glove Height | Complete height from the bottom of the cuff to the top of the glove |
| D – Glove Width | Width calculated using the glove outline and geometric measurement procedure |

The glove width calculation uses detected glove geometry, a turning point, and horizontal measurement lines to determine the required width.

## Calibration

An ArUco marker is used as a physical reference to convert image measurements into millimetres.

The glove measurement configuration uses:

- Dictionary: `DICT_6X6_50`
- Marker ID: `0`
- Physical marker size: `171 mm`

The reference image and glove measurement images must be captured at the same camera height and under a consistent imaging setup.

Camera position, orientation, focus, and marker configuration should remain consistent to reduce measurement errors.

## Measurement Results

The system was evaluated using **30 test images**, including 10 images with slight rotation.

Four measurements from each image were compared against actual measurements taken using a measuring device with a least count of 1 mm.

This produced 120 measurement comparisons.

| Deviation | Number of measurements | Percentage |
|---|---:|---:|
| Within 1 mm | 99 / 120 | 82.50% |
| Within 1.5 mm | 17 / 120 | 14.17% |
| Within 2 mm | 4 / 120 | 3.33% |
| Total within 2 mm | 120 / 120 | 100% |

**Result:** All 120 measurement comparisons were within 2 mm deviation.

## Runtime Options

The project provides two supported ways to run the measurement system.

| Runtime | Model | Script | Dependencies |
|---|---|---|---|
| Ultralytics / PyTorch | `models/model.pt` | `scripts/measurement.py` | `requirements.txt` |
| ONNX | `models/model.onnx` | `scripts/measurement_onnx.py` | `requirement_onnx.txt` |

Both options use the same measurement workflow and produce the same types of outputs.

The ONNX model is exported from the trained PyTorch model using the provided conversion notebook.

## Running the Project

The project is designed for **Python 3.11**.

### Option 1 – Ultralytics / PyTorch

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the measurement script:

```bash
python scripts/measurement.py
```

### Option 2 – ONNX

Install dependencies:

```bash
pip install -r requirement_onnx.txt
```

Run the measurement script:

```bash
python scripts/measurement_onnx.py
```

Place the input glove images in `images/` and the ArUco reference image in `aruco/`.

## Output

The system generates two types of results:

```text
outputs/
├── visualization/
└── measurements/
```

- **Visualization:** Annotated images showing detected glove geometry and measurement results.
- **Measurements:** Text files containing the numerical measurements for each input image.

## Important Image Acquisition Conditions

For reliable measurement results:

- Use the same camera height for the reference and glove images.
- Keep camera position and orientation consistent.
- Disable autofocus where possible and maintain fixed focus.
- Ensure the lower cuff edge is visible.
- Position the glove with the thumb on the left side of the image.
- Avoid image rotations greater than 10°.
- Ensure the ArUco marker settings match the actual reference marker.

## Project Structure

```text
YOLO GLOVE/
├── models/
│   ├── model.pt
│   └── model.onnx
├── images/
├── aruco/
├── scripts/
│   ├── measurement.py
│   ├── measurement_onnx.py
│   └── measurement_with_time.py
├── outputs/
│   ├── visualization/
│   └── measurements/
├── requirements.txt
├── requirement_onnx.txt
├── ultralytic_to_onnx.ipynb
└── README.md
```

## Additional Calibration Test

The project also includes a separate ArUco calibration test script, `scripts/test_aruco.py`.

It uses a known-size reference marker to calculate the image scale in pixels per millimetre, then applies that scale to a second marker to estimate its perimeter. This provides an additional way to test the marker-detection and calibration workflow.

## Project Scope

This project demonstrates the application of deep learning and computer vision to an automated industrial measurement task, combining:

- Custom image annotation and dataset preparation
- YOLOv8 segmentation model training
- Geometric image processing
- ArUco-based scale calibration
- PyTorch and ONNX inference options
- Quantitative measurement evaluation

## Source Code 
[Source Code](https://github.com/shakirahmadh2566/GLOVE_SIZE_YOLO.git)