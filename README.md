# Shakir Ahmadh

### AI/ML Engineer | Computer Vision | Deep Learning | Engineering Automation

Electrical and Electronics Engineering graduate from the University of Peradeniya, with practical experience in developing AI and machine learning applications, particularly in computer vision, deep learning, image processing, and AI-assisted engineering automation.

My project experience includes developing vision-based measurement systems, semantic segmentation for autonomous navigation, object detection and tracking, automated counting, and LLM-powered engineering design automation.

I am interested in developing practical AI/ML solutions that connect intelligent algorithms with real-world engineering applications.

---

## Technical Skills

**Programming:** Python

**Computer Vision:** OpenCV, Image Processing, Image Annotation, Object Detection, Object Tracking, Instance Segmentation, Semantic Segmentation

**Machine Learning & Deep Learning:** Model Training, Model Evaluation, YOLOv8, U-Net, D-FINE, PyTorch, TensorFlow

**AI & LLM Applications:** Large Language Models, Prompt Engineering, LLM Integration, AI-assisted Engineering Automation

**Development & Deployment:** Git, GitHub, Google Colab, Streamlit, TensorFlow Lite, Raspberry Pi

---

## Featured Projects

### 01. Glove Measurement System
**Computer Vision | Instance Segmentation | Automated Measurement**

A computer vision-based system developed to automate glove dimension measurement using deep learning-based segmentation and reference-based image calibration.

**Key Features**
- Glove and cuff segmentation using YOLOv8-Seg.
- Automated extraction of measurement reference points.
- ArUco marker-based image calibration.
- Automated dimensional measurement.
- Experimental evaluation of measurement accuracy.

**Technologies:** Python, YOLOv8-Seg, OpenCV, ArUco, Computer Vision.

[Source Code](https://github.com/shakirahmadh2566/GLOVE_SIZE_YOLO.git)

---

### 02. Agricultural UGV with a Novel Vision-Based Navigation System
**Computer Vision | Semantic Segmentation | Autonomous Navigation | Edge AI**

Development of a low-cost agricultural unmanned ground vehicle (UGV) navigation system using a **single standard RGB camera** for visual path understanding and obstacle-aware navigation.

The central idea was to develop a vision-based navigation approach without relying on LiDAR, GPS, depth cameras, or additional environmental navigation sensors. A deep learning-based semantic segmentation model processes camera images to identify navigable paths and obstacles, providing visual information for navigation decisions.

![Agricultural UGV Prototype](vehicle.jpeg)

**Key Features**
- Single RGB camera-based environmental perception.
- Semantic segmentation using U-Net.
- Comparison of U-Net, SegNet, and FCN architectures.
- Agricultural path and obstacle segmentation.
- Dataset preparation and annotation using LabelMe.
- Vision-based path estimation using the segmented path region.
- Obstacle-aware navigation using path availability and safety-region evaluation.
- Stop decisions when sufficient navigable space is unavailable.
- TensorFlow Lite conversion and model quantization.
- On-device inference using Raspberry Pi 4 (8 GB RAM).

**Dataset Development**

The dataset was developed in multiple stages:

| Dataset stage | Images | Training | Testing |
|---|---:|---:|---:|
| Initial Gannoruwa and online farm-path images | 355 | 242 | 113 |
| Expanded off-road dataset | 2,857 | 1,998 | 859 |
| Enhanced path and obstacle dataset | 1,000 | 700 | 300 |

The initial Gannoruwa images were collected without obstacles. The model was subsequently extended to recognize obstacles by incorporating additional annotated images. Off-road images were also used to expand the dataset because their visual characteristics were similar to agricultural paths.

The dataset stages represent the development and expansion of the training data, rather than independent datasets to be added together. The complete dataset is not publicly released; selected annotated samples are shared for reference.

**Model Development and Navigation**

- U-Net was selected as the primary semantic segmentation architecture.
- Model development and training were carried out using TensorFlow/Keras and Google Colab.
- The segmentation output represents the path, obstacle, and background regions using separate classes.
- Path midpoint estimation was used to determine the vehicle's steering direction relative to the image centre.
- Obstacle-aware navigation logic evaluates available navigable regions and avoids directing the vehicle through detected obstacles.
- A stopping condition is applied when the available path region is insufficient for safe navigation.

**Separate Environment-Specific Model Development**

Agricultural and EngEx demonstrations involved separate environment-specific model training and development. The EngEx environment had its own training process; it was not simply the agricultural model used unchanged in a different environment.

**Edge Deployment**

- TensorFlow/Keras model conversion to TensorFlow Lite.
- Exploration of FP32, FP16, and INT8 quantization approaches.
- Raspberry Pi 4 deployment with 8 GB RAM.
- Local CPU-based inference using the TensorFlow Lite interpreter.
- Approximately 3 FPS inference performance.
- Demonstrated vehicle movement at approximately 0.5 m/s.

The prototype was demonstrated in controlled environments, including an EngEx environment. These demonstrations should be understood as prototype testing rather than full-scale agricultural field deployment.

**Technologies:** Python, U-Net, TensorFlow, Keras, TensorFlow Lite, OpenCV, LabelMe, Google Colab, Raspberry Pi 4.

**Training Resources**

- [Agricultural Path and Obstacle Training Notebook](https://colab.research.google.com/drive/1jGx6AiFnz0P-5ZgYLEQpQvL5QoW5DJ7b?usp=sharing)
- [Off-Road Dataset Training Notebook](https://colab.research.google.com/drive/1jZHxKLbKtuR8yy05qVQIQ2MHHLT8w3mI?usp=sharing)
- [EngEx Environment-Specific Training Notebook](https://colab.research.google.com/drive/1TMAhuK_fp4vm1eJTkPRt6q9P_sxD28cU?usp=sharing)

**Dataset Samples**

- [Selected Annotated Images with Obstacles](https://drive.google.com/drive/folders/1WZTdoiGs09KvAdRF2v747rdnpJzEU0yf?usp=sharing)
- [Initial Gannoruwa Dataset Without Obstacles](https://drive.google.com/drive/folders/13IqJwmF01fA4jTSC0ICwLx8vajd_rWm8?usp=sharing)

**Demonstrations**

- [EngEx Navigation Demonstration](https://drive.google.com/file/d/1Dj12AKcVzzgN0DKrNo4oJ2Lby8dnAUfX/view?usp=sharing)
- [EngEx-Style Environment with Obstacles](https://drive.google.com/file/d/1_yoAstvGgTe-P-55MwwkdoaAZLFsMWle/view?usp=drive_link)
- [Final-Year Project Demonstration](https://drive.google.com/file/d/14AS2PfQjkv1vxOMxqBkpI3AwksYzrB8p/view?usp=drive_link)

**Project Documentation:** `FYP Report.pdf`

---

### 03. Coconut Detection, Tracking and Counting
**Computer Vision | Object Detection | Multi-Object Tracking**

An AI-based computer vision project investigating coconut detection and tracking using different object detection architectures and a limited number of annotated training images.

The work focused on experimenting with YOLOv8n and D-FINE, particularly D-FINE-S, to investigate object detection using small training datasets. ByteTrack was also integrated with YOLOv8 for tracking individual coconuts across consecutive video frames.

**Key Features**
- Coconut image dataset preparation and manual annotation.
- YOLOv8n object detection experiments.
- D-FINE-S training using 50 training images and 10 validation images.
- Small-dataset object detection experimentation.
- Investigation of different object detection architectures.
- ByteTrack integration with YOLOv8.
- Video-based coconut detection and tracking demonstrations.

**Dataset:** Full annotated dataset containing 745 training images and 187 validation images.

**Technologies:** Python, YOLOv8n, D-FINE-S, PyTorch, ByteTrack, OpenCV, Google Colab.

**Resources:**

- [YOLOv8n Training Notebook](https://colab.research.google.com/drive/1rreJdGoj-0ovBMRKwkzvpjHeKKkTaUnh?usp=sharing)
- [D-FINE Training Notebook](https://colab.research.google.com/drive/1ds8TiO4wVMFSQus_DiXBqo5d09iS8ZUz?usp=sharing)
- [Full Annotated Dataset](https://drive.google.com/drive/folders/1ai6qD9dS6cE2aEkyugDK1pEdCuOaKg2L?usp=drive_link)
- [D-FINE Demonstration](https://drive.google.com/file/d/1S77OcKYPzfDYpBQRyORikI1kCxA5_00w/view?usp=sharing)
- [YOLOv8n Demonstration](https://drive.google.com/file/d/1cb3g92coOn6itMmUpcULgkfOJGaU-z72/view?usp=drive_link)

---

### 04. AI Engineering Design Assistant
**Large Language Models | AI Application Development | Engineering Design Automation**

An LLM-powered electronic engineering design automation system developed to explore the integration of artificial intelligence into structured engineering design workflows.

The system transforms natural-language engineering problem descriptions into structured requirements, functional system architectures, component recommendations, and engineering design outputs. It integrates locally hosted LLMs with Python-based processing modules, web-based component research, engineering validation workflows, and electronic design automation tools.

**Key Features**

- **AI-Based Requirements Extraction:** Uses LLMs to process natural-language engineering problem descriptions and extract structured technical requirements, including functional, electrical, power, and communication constraints.
- **System Decomposition:** Breaks down engineering requirements into functional modules and identifies the components needed for each subsystem.
- **Intelligent Component Selection:** Integrates LLM-assisted recommendations with DuckDuckGo web searches to identify electronic components and retrieve relevant technical information.
- **Technical Component Validation:** Evaluates selected components against engineering requirements using technical specifications and datasheet information, considering voltage, current, power, and communication compatibility.
- **System Architecture Synthesis:** Generates power distribution trees, communication bus allocations (I2C, SPI, UART, GPIO), signal hierarchies, and component interconnections.
- **Graph-Based System Modelling:** Implements NetworkX to construct a master graph representing electronic components and their interconnections, serving as the central data model for downstream design generation.
- **Automated Block Diagram Generation:** Integrates Graphviz to generate visual representations of the electronic system architecture.
- **Bill of Materials Generation:** Generates component lists with supplier mapping, cost estimation, and export support in CSV, Excel, JSON, and other formats.
- **AI-Assisted Engineering Reports:** Uses LLMs to generate design descriptions, component compatibility analysis, technical risk assessments, and engineering recommendations.
- **Electronic Schematic Generation:** Integrates KiCad to generate electronic schematic files and export design outputs in PDF and PNG formats.
- **Interactive Application Interface:** Develops a modular Streamlit interface for managing individual stages of the engineering design workflow.

**LLM Integration and Experimentation**

- Integrated Ollama for locally hosted LLM inference.
- Explored multiple models, including Phi-3 Mini, DeepSeek Coder 1.3B, Qwen 2.5 0.5B, LFM 2.5 Thinking, and Electrical Engineer V2.
- Investigated model suitability for engineering requirements extraction, technical processing, component recommendations, and engineering report generation.
- Developed Python-based integration between LLMs and individual engineering workflow modules.

**System Architecture**

The application follows a multi-layer architecture:

1. Requirements Extraction
2. System Decomposition
3. Component Selection
4. Component Validation
5. System Synthesis
6. NetworkX-Based Graph Modelling
7. Automated Design Outputs:
   - Block Diagrams
   - Bill of Materials
   - Engineering Reports
   - KiCad Schematics

PCB generation through KiCad and FreeRouting is identified as a future development stage.

**Technologies:** Python, Ollama, Large Language Models (LLMs), Streamlit, NetworkX, Graphviz, KiCad, Pandas, JSON, DuckDuckGo Search Integration.

**Source Code:** [GitHub – AI Engineering Designer](https://github.com/shakirahmadh2566/AI_NLP_Electronic_Engineering_Requirement_Extractor.git)

## Education

**Bachelor of Science of Engineering (Honours)**

Electrical and Electronic Engineering

University of Peradeniya, Sri Lanka

---

## Industrial Experience

**Industrial Trainee – Orise (Pvt) Ltd**

Industrial training experience involving:

- AI-assisted engineering automation.
- Large Language Model research and experimentation.
- Python-based application development and integration.
- Engineering requirements analysis.
- Electronic component research and technical validation.
- Streamlit application development.

---


## Contact

**LinkedIn:** [linkedin.com/in/shakir-ahmadh](https://linkedin.com/in/shakir-ahmadh)

**Email:** shakirahmadh2566@gmail.com

**Phone:** +94 71 200 8461 / +94 70 200 8461

---

*This portfolio presents selected academic and industrial project experience, highlighting practical applications of artificial intelligence, machine learning, computer vision, and engineering automation.*

**Note:** Certain project implementation details and development resources are not publicly disclosed due to company confidentiality and project-sharing policies.