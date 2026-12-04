# Glove Measurement System
### Automated Glove Measurement Using Computer Vision

## Project Overview

The Glove Measurement System is a computer vision-based application developed to automate the dimensional measurement of gloves using deep learning-based image segmentation and image calibration.

The system identifies glove regions, extracts relevant measurement landmarks, and calculates physical dimensions from image coordinates using a reference object.

## Objectives

- Automate glove dimension measurement.
- Identify glove and cuff regions using image segmentation.
- Establish image-to-real-world scale calibration.
- Extract measurement reference points.
- Evaluate measurement accuracy under different image orientations.

## Technical Methodology

1. **Image Acquisition:** Capture glove images using an industrial camera.
2. **Image Segmentation:** Apply YOLOv8 segmentation to identify glove and cuff regions.
3. **Reference Detection:** Detect an ArUco marker to establish the physical image scale.
4. **Landmark Extraction:** Identify relevant geometric reference points.
5. **Dimension Calculation:** Calculate physical dimensions using calibrated image coordinates.
6. **Evaluation:** Compare automated measurements with reference measurements.

## Technologies Used

- Python
- YOLOv8 Instance Segmentation
- OpenCV
- ArUco Markers
- Image Processing
- Computer Vision

## Experimental Results

The system was evaluated using 30 test images, including rotated glove images, with 120 measurement comparisons.

| Measurement Accuracy | Percentage |
|---|---:|
| Within 1 mm | 82.50% |
| Within 1.5 mm | 96.67% |
| Within 2 mm | 100% |

The evaluation included images with rotations up to 10 degrees.

## Key Contributions

- Dataset preparation and annotation.
- Deep learning-based segmentation implementation.
- Reference-based image calibration.
- Automated measurement extraction.
- Experimental accuracy evaluation.

## Resources

- **Source Code:** [GitHub Repository](ADD_GLOVE_GITHUB_LINK)
- **Demonstration:** [Watch Video](ADD_GLOVE_VIDEO_LINK)

## Future Development

Potential improvements include enhanced landmark extraction, improved robustness to image variations, and integration with industrial measurement workflows.