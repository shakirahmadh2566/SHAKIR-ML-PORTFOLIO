
# Agricultural UGV with a Novel Vision-Based Navigation System

## Project Overview

This project presents the development of a low-cost, vision-based autonomous navigation system for an Unmanned Ground Vehicle (UGV) designed for agricultural environments.

The main objective was to develop an autonomous farm-road navigation approach using **a single standard RGB camera** instead of relying on expensive sensing technologies such as LiDAR, GPS, depth cameras, or multiple environmental sensors.

The system combines deep learning-based semantic segmentation, computer vision, path estimation, obstacle-aware navigation, and embedded AI deployment to enable the vehicle to identify navigable paths and make basic navigation decisions.

This was a **group final-year engineering project** completed at the Department of Electrical and Electronic Engineering, University of Peradeniya.

My individual work covered the technical development from initial research and methodology development through dataset preparation, AI model development, computer-vision algorithms, model optimization, and embedded AI implementation. Other team members primarily contributed to hardware assembly and vehicle control.

## Project Type

**Group Final-Year Project**

**My Individual Contribution:** Research, computer vision, dataset development, deep learning, AI model training and evaluation, navigation algorithm development, model optimization, and embedded AI implementation.

**Other Team Contributions:** Primarily hardware assembly and vehicle control.

---

## Vehicle Prototype

![Agricultural UGV Prototype](vehicle.jpeg)

The prototype integrates a camera-based perception system with embedded computing and motor control. A Raspberry Pi 4 processes camera input, executes the trained segmentation model, and generates movement commands for the vehicle.

### Main Characteristics

- Single standard RGB camera for environmental perception.
- No LiDAR, GPS, or depth camera required for navigation.
- Deep learning-based path and obstacle segmentation.
- Embedded AI inference using Raspberry Pi 4.
- Midpoint-based path estimation and steering logic.
- Obstacle-aware navigation and stopping mechanisms.
- Low-cost hardware architecture.

---

## My Individual Contributions

My work focused on the research and AI development aspects of the project, covering the complete computer-vision pipeline from data preparation to embedded model deployment.

### 1. Research and Technical Development

- Researched vision-based autonomous navigation approaches for agricultural vehicles.
- Investigated camera-only navigation methods as an alternative to LiDAR- and GPS-dependent systems.
- Studied semantic segmentation architectures and their suitability for resource-constrained embedded platforms.
- Investigated methods for converting segmentation outputs into path-following and obstacle-aware navigation decisions.
- Developed the technical methodology for the AI-based navigation pipeline.

### 2. Dataset Collection and Preparation

- Collected and prepared agricultural images from Gannoruwa Agricultural Farm.
- Extracted image frames from recorded farm videos.
- Investigated and incorporated additional farm-path and off-road image datasets.
- Prepared datasets to improve model generalization across different path appearances and environmental conditions.
- Organized training and testing datasets for different development stages.

### 3. Image Annotation and Preprocessing

- Performed manual semantic annotation using LabelMe.
- Annotated navigable paths, obstacles, and background regions.
- Generated segmentation masks from image annotations.
- Standardized annotation formats from different datasets into a unified segmentation-mask representation.
- Prepared the image and mask preprocessing pipeline.
- Applied image normalization and data augmentation techniques.

### 4. Deep Learning Model Development

- Developed U-Net-based semantic segmentation models.
- Investigated and compared U-Net, SegNet, and Fully Convolutional Network (FCN) architectures.
- Developed the initial binary path-versus-background segmentation approach.
- Extended the segmentation approach to identify three classes: navigable path, obstacle, and background.
- Implemented model training using TensorFlow and Keras.
- Configured model optimization, loss functions, evaluation metrics, and data augmentation.
- Trained models from scratch using Google Colab GPU resources.

### 5. Separate Environment-Specific Model Development

- Developed the agricultural navigation model using farm-path and off-road datasets.
- Extended the agricultural segmentation model to include obstacle identification.
- Developed a separate model using environment-specific data for the EngEx demonstration.
- Evaluated the navigation approach in different visual environments.

The EngEx model was trained separately rather than using the agricultural model unchanged.

### 6. Computer-Vision-Based Navigation Algorithms

- Developed midpoint-based path estimation using segmentation outputs.
- Implemented path-centre estimation to determine steering direction.
- Developed obstacle-aware path selection logic.
- Incorporated safety margins around detected obstacle regions.
- Implemented navigable-region evaluation on either side of obstacles.
- Developed threshold-based stopping decisions when sufficient navigable space was unavailable.
- Integrated the segmentation output with the navigation decision pipeline.

### 7. Model Optimization and Embedded AI Deployment

- Investigated model quantization approaches, including FP32, FP16, and INT8.
- Converted trained TensorFlow/Keras models into TensorFlow Lite format.
- Evaluated model optimization for deployment on resource-constrained hardware.
- Implemented local AI inference on Raspberry Pi 4.
- Developed the image-processing and inference workflow for embedded operation.
- Integrated the AI perception and navigation decision pipeline with the vehicle-control system.

The physical vehicle assembly and primary vehicle-control work were mainly handled by other team members.

---

## System Architecture

The system follows an integrated perception–decision–control pipeline.

1. **Image Acquisition:** Capture environmental images using the onboard RGB camera.
2. **Image Preprocessing:** Resize and normalize input frames to match the trained model.
3. **Semantic Segmentation:** Use the trained U-Net model to identify path, obstacle, and background regions.
4. **Path Estimation:** Determine the navigable region and calculate its midpoint.
5. **Obstacle Assessment:** Identify obstacles and evaluate the available navigable space around them.
6. **Navigation Decision:** Calculate the steering direction or generate a stop command.
7. **Motor Control:** Send the corresponding control signals to the vehicle's motor driver.

The navigation approach uses visual information obtained from a single camera.

---

## Technical Methodology

### 1. Dataset Collection and Preparation

Dataset development was an important part of the project because agricultural environments contain considerable variations in soil texture, lighting, shadows, vegetation, and path geometry.

Several image sources were incorporated during different development stages.

**Gannoruwa Agricultural Farm Dataset**

- Captured agricultural farm videos and extracted individual image frames.
- Collected images representing different farm-road conditions.
- Included variations in illumination, soil types, shadows, and terrain.
- Used as the initial dataset for farm-path segmentation.

**Additional Farm and Off-Road Images**

The initial dataset had limited diversity. To improve the model's ability to recognize different types of traversable paths, additional images were collected from online sources.

An off-road autonomous vehicle dataset was also incorporated because its unstructured paths and environmental characteristics were relevant to agricultural navigation.

**Dataset Development Summary**

| Dataset stage | Total images | Training | Testing |
|---|---:|---:|---:|
| Initial Gannoruwa + internet farm-path dataset | 355 | 242 | 113 |
| Expanded off-road dataset | 2,857 | 1,998 | 859 |
| Enhanced path + obstacle dataset | 1,000 | 700 | 300 |

These figures represent different development stages and should not be interpreted as independent datasets that can simply be added together.

### 2. Image Annotation and Preprocessing

Manual image annotation was performed using **LabelMe**.

The annotation process involved:

- Identifying navigable farm paths.
- Annotating obstacle regions.
- Separating the background from navigable and obstacle regions.
- Generating segmentation masks corresponding to the original RGB images.
- Standardizing annotation formats from different datasets.
- Converting annotations into a consistent grayscale class representation.

For the enhanced segmentation model, three classes were used:

| Class | Representation |
|---|---|
| Navigable path | White |
| Obstacle | Grey |
| Background | Black |

An additional set of 500 obstacle-containing annotated images was introduced during the enhanced model development stage, resulting in a combined dataset of 1,000 images.

**Dataset References**

- [Initial Gannoruwa Farm Dataset](https://drive.google.com/drive/folders/13IqJwmF01fA4jTSC0ICwLx8vajd_rWm8?usp=sharing)
- [Annotated Images with Obstacles – Sample Dataset](https://drive.google.com/drive/folders/1WZTdoiGs09KvAdRF2v747rdnpJzEU0yf?usp=sharing)

*Note: The complete annotated dataset is not publicly released. The shared folder provides a selected set of annotated images for reference.*

### 3. Deep Learning Model Development

**U-Net Semantic Segmentation**

U-Net was selected as the primary architecture for semantic segmentation because of its encoder-decoder structure and skip connections, which help preserve spatial information and identify narrow and irregular path regions.

The model was initially developed for binary segmentation:

- Navigable path
- Background

It was subsequently extended to multi-class segmentation to identify:

- Navigable path
- Obstacles
- Background

The enhanced architecture used a 128 × 128 × 3 RGB input and three output segmentation classes.

**Model Architecture Evaluation**

Three semantic segmentation architectures were considered:

| Architecture | Role in the project |
|---|---|
| U-Net | Primary segmentation architecture |
| SegNet | Comparative segmentation model |
| FCN | Comparative segmentation model |

U-Net was selected based on its segmentation performance and its ability to preserve fine spatial details, particularly around narrow and irregular path boundaries.

**Training Configuration**

| Parameter | Configuration |
|---|---|
| Framework | TensorFlow / Keras |
| Development platform | Google Colab |
| GPU | Google Colab GPU (T4 specified in training configuration) |
| Input resolution | 128 × 128 × 3 |
| Batch size | 4 |
| Optimizer | Adam |
| Loss functions | Categorical Cross-Entropy and Dice Loss |
| Evaluation metrics | Accuracy, Dice Coefficient and IoU |
| Input normalization | Pixel values scaled to [0, 1] |
| Data augmentation | Rotation, flipping, brightness and contrast adjustments |

The models were trained from scratch to learn the visual characteristics of the target environments.

### 4. Separate Model Development for Agricultural and EngEx Environments

The project involved separate training stages for different demonstration environments.

**Agricultural Farm Navigation Model**

The agricultural model was developed using images from Gannoruwa Agricultural Farm, additional farm-path images, and relevant off-road datasets.

The objective was to identify traversable agricultural paths and support navigation under different farm-road conditions.

The model was subsequently extended to include obstacle segmentation, enabling obstacle-aware navigation decisions.

**EngEx Demonstration Model**

A separate model was trained specifically for the EngEx demonstration environment.

This training stage used environment-specific images and training data to adapt the segmentation model to the characteristics of the EngEx demonstration setup.

The EngEx model should be considered a separate environment-specific training effort rather than the same agricultural model being used unchanged.

This approach allowed the navigation concept to be demonstrated in different visual environments while retaining the same general perception–decision–control methodology.

### 5. Vision-Based Path Estimation and Steering

After segmentation, the predicted mask is processed to determine the navigable region.

A midpoint-based method is used to estimate the centre of the available path.

The horizontal deviation between the estimated path midpoint and the image centre is used to determine the steering direction.

- If the path midpoint aligns with the image centre, the vehicle proceeds straight.
- If the midpoint shifts to the left, the steering command is adjusted accordingly.
- If the midpoint shifts to the right, the steering command is adjusted in the opposite direction.

This method provides a computationally simple way to convert semantic segmentation results into vehicle steering commands.

### 6. Obstacle Detection and Avoidance

The segmentation model was extended to identify obstacles in addition to navigable paths.

The obstacle-aware navigation mechanism includes:

- Identification of obstacle regions from the segmentation output.
- Definition of safety margins around detected obstacles.
- Exclusion of restricted regions from navigable-path selection.
- Evaluation of available path pixels on both sides of an obstacle.
- Selection of a suitable navigable gap when sufficient space is available.
- Generation of a stop command when the available navigable region is insufficient.

A threshold-based decision mechanism evaluates the available path area to determine whether the vehicle can safely continue.

The system prioritizes the nearest valid navigable region rather than relying on distant or partially visible path segments.

This allows the vehicle to adjust its steering direction or stop when an obstacle blocks the available route.

### 7. Model Optimization and Raspberry Pi Deployment

An important part of the project was moving the AI inference process from cloud-based development to an embedded computing platform.

The initial model development and training were performed using Google Colab. However, continuous cloud-based inference introduced communication latency and dependency on network connectivity.

To address this limitation, model optimization and embedded deployment were implemented.

**Quantization and TensorFlow Lite Conversion**

The trained TensorFlow/Keras model was converted into TensorFlow Lite format.

Different numerical precision approaches were considered:

- FP32 – Full precision.
- FP16 – Half precision.
- INT8 – Integer quantization.

Quantization was investigated to reduce model memory requirements and improve inference efficiency while maintaining acceptable segmentation performance.

The optimized TensorFlow Lite model was deployed on the Raspberry Pi 4 for local inference.

**Embedded Hardware Configuration**

| Component | Specification |
|---|---|
| Processing platform | Raspberry Pi 4 |
| RAM | 8 GB |
| Camera | Pi Camera Module |
| Inference framework | TensorFlow Lite |
| Model | Quantized U-Net |
| Motor control | Motor driver and DC motors |
| Power supply | Battery-based system |

The Raspberry Pi performs image acquisition, preprocessing, segmentation, path estimation, obstacle assessment, and motor command generation locally.

This removes the need for continuous cloud-based inference during embedded operation.

### 8. Experimental Performance

The following figures are reported in the final project report.

| Parameter | Reported result |
|---|---|
| Path segmentation accuracy | Approximately 90% |
| Average inference time | Approximately 0.33 seconds/frame |
| Inference rate | Approximately 3 FPS |
| Vehicle operating speed | Approximately 0.5 m/s |
| Embedded platform | Raspberry Pi 4 (8 GB) |

The enhanced segmentation model was also evaluated qualitatively using input images, manually annotated ground-truth masks, and predicted segmentation outputs.

The project demonstrated:

- Farm-path segmentation under different outdoor conditions.
- Identification of obstacle regions.
- Midpoint-based steering estimation.
- Obstacle-aware steering adjustments.
- Threshold-based stopping decisions.
- Embedded inference using Raspberry Pi.

Performance limitations were observed under difficult lighting conditions, shadows, uneven terrain, and partial occlusions. The processing frequency and reactive control strategy also impose limitations on operation in more complex environments.

### 9. EngEx Demonstration

The developed UGV navigation concept was also demonstrated in an EngEx environment.

A separate model was trained for this environment to account for its visual characteristics.

The demonstration highlighted the ability of the camera-only navigation approach to:

- Interpret the environment using a standard RGB camera.
- Identify traversable regions.
- Recognize obstacles through semantic segmentation.
- Generate navigation decisions based on the detected path.
- Demonstrate obstacle-aware navigation in a controlled setup.

The EngEx demonstration provided an additional practical validation of the vision-based navigation concept beyond the agricultural image dataset.

---

## Technologies and Tools

| Category | Technologies |
|---|---|
| Programming | Python |
| Deep Learning | U-Net, SegNet, FCN |
| AI Frameworks | TensorFlow, Keras |
| Edge AI | TensorFlow Lite |
| Computer Vision | OpenCV, Image Processing |
| Annotation | LabelMe |
| Training Platform | Google Colab |
| Embedded Computing | Raspberry Pi 4 (8 GB) |
| Hardware | RGB Camera, Motor Driver, DC Motors |
| Model Optimization | Quantization (FP32, FP16, INT8 approaches) |

---

## Project Resources

### Training Notebooks

- [Agricultural Path and Obstacle Segmentation – Google Colab](https://colab.research.google.com/drive/1jGx6AiFnz0P-5ZgYLEQpQvL5QoW5DJ7b?usp=sharing)
- [Off-Road Dataset Training – Google Colab](https://colab.research.google.com/drive/1jZHxKLbKtuR8yy05qVQIQ2MHHLT8w3mI?usp=sharing)
- [EngEx Environment-Specific Training – Google Colab](https://colab.research.google.com/drive/1TMAhuK_fp4vm1eJTkPRt6q9P_sxD28cU?usp=sharing)

### Dataset References

- [Initial Gannoruwa Agricultural Dataset](https://drive.google.com/drive/folders/13IqJwmF01fA4jTSC0ICwLx8vajd_rWm8?usp=sharing)
- [Annotated Path and Obstacle Images – Selected Samples](https://drive.google.com/drive/folders/1WZTdoiGs09KvAdRF2v747rdnpJzEU0yf?usp=sharing)

### Demonstration Videos

- [Final-Year Project Demonstration](https://drive.google.com/file/d/14AS2PfQjkv1vxOMxqBkpI3AwksYzrB8p/view?usp=drive_link)
- [EngEx Demonstration](https://drive.google.com/file/d/1Dj12AKcVzzgN0DKrNo4oJ2Lby8dnAUfX/view?usp=sharing)
- [EngEx-Style Environment with Obstacles](https://drive.google.com/file/d/1_yoAstvGgTe-P-55MwwkdoaAZLFsMWle/view?usp=drive_link)

### Project Documentation

**Final-Year Project Report:** [View Report](./FYP%20Report.pdf)

The complete project report provides further details about the methodology, model architectures, dataset development, experimental results, hardware implementation, and system evaluation.

---

## Conclusion

This project demonstrates the development of a low-cost autonomous navigation system for an agricultural UGV using a single standard RGB camera.

My individual contribution covered the research and development of the AI-based navigation approach, including dataset preparation, semantic segmentation, model development and evaluation, path estimation, obstacle-aware navigation algorithms, model optimization, and embedded AI implementation.

The project combines computer vision, deep learning, and embedded processing with the physical UGV platform developed collaboratively by the project team.

The implementation of TensorFlow Lite quantization and Raspberry Pi deployment demonstrates the feasibility of executing AI-based perception on resource-constrained embedded hardware.

The separate EngEx model development and demonstrations also highlight the adaptability of the camera-only navigation approach to different visual environments.

**Project:** Agricultural UGV with a Novel Vision-Based Navigation System  
**Project Type:** Group Final-Year Project  
**Institution:** Department of Electrical and Electronic Engineering, Faculty of Engineering, University of Peradeniya  
**Project Report:** August 2025
