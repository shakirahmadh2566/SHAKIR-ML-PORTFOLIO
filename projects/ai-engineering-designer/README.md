# AI Engineering Design Assistant
### LLM-Powered Electronic Engineering Design Automation

## 1. Project Overview

AI Engineering Design Assistant is a Python-based AI engineering automation project that explores the integration of Large Language Models (LLMs) into electronic engineering design workflows.

The system aims to transform natural-language engineering problem descriptions into structured engineering requirements, functional system architectures, component recommendations, and engineering design outputs.

It combines locally hosted LLMs through Ollama, web-based component research, Python-based processing modules, and conventional engineering design tools to create a multi-layer design automation pipeline.

Rather than relying entirely on AI-generated responses, the system incorporates structured data representations, component specification checks, datasheet-based verification, and engineering constraints to support more consistent design decisions.

## 2. Project Objectives

- Investigate the application of Large Language Models in electronic engineering design automation.
- Convert natural-language problem descriptions into structured engineering requirements.
- Decompose complex engineering problems into functional system modules.
- Support electronic component identification and selection using real-world component information.
- Evaluate component compatibility against technical requirements and datasheet specifications.
- Automate the generation of system architectures, power trees, and communication bus allocations.
- Develop a graph-based representation of the complete engineering system.
- Generate engineering documentation, circuit diagrams, and design-related outputs.

## 3. System Architecture and Technical Methodology

The application follows a modular, multi-layer architecture consisting of several interconnected processing stages.

### Layer 1 – Engineering Requirements Extraction

The initial user input is a natural-language description of an engineering problem.

An LLM processes the description and extracts relevant engineering requirements, including:

- Functional requirements
- Operating conditions
- Electrical specifications
- Input/output requirements
- Communication requirements
- Power requirements
- Technical constraints

The extracted information is organized into a structured JSON representation for subsequent processing.

### Layer 2 – System Decomposition

The extracted requirements are analyzed and decomposed into functional engineering blocks.

For example, a soil moisture monitoring system can be separated into sensing, processing, power management, communication, and user interface modules.

This stage establishes the functional structure required to develop the overall system.

### Layer 3 – Electronic Component Selection

This layer assists in identifying suitable electronic components for the individual functional blocks.

It combines LLM-based recommendations with web searches using DuckDuckGo to obtain real-world component information.

Component selection considers factors such as:

- Operating voltage
- Current requirements
- Measurement ranges
- Communication interfaces
- Functional capabilities
- Availability of technical documentation

The system supports comparing multiple component alternatives before making selections.

### Layer 4 – Component Validation

Selected components are evaluated against the previously extracted engineering requirements.

The validation process considers technical specifications obtained through component research and datasheet information.

It examines compatibility aspects such as:

- Operating voltage compatibility
- Current and power requirements
- Communication protocol compatibility
- Functional suitability
- Other application-specific constraints

The system produces validation information highlighting compatibility issues and potential design limitations.

### Layer 5 – System Synthesis

Validated components are brought together to construct the overall system architecture.

This stage focuses on:

- Power tree generation
- Communication bus allocation (I2C, SPI, UART and GPIO)
- Signal hierarchy and priority assignment
- Component interconnections
- System-level organization

The output is an intermediate structured representation of the complete system.

### Layer 6 – Graph-Based System Representation

One of the key architectural elements is the integration of NetworkX to create a master graph representing the electronic system.

Components are represented as graph nodes, while their relationships and interconnections are represented as edges.

The graph acts as a single source of truth for downstream design-generation modules.

It also supports querying system information, including component relationships, power distribution, and communication connections.

### Layer 7 – Automated Engineering Outputs

The graph representation is used to generate several engineering deliverables through independent modules.

- **Block Diagram Generation:** Uses Graphviz to produce visual representations of the system architecture.
- **Bill of Materials (BOM):** Generates component lists, supplier mappings, and estimated costs, with CSV, Excel, and JSON export options.
- **Engineering Report Generation:** Uses LLMs to generate design descriptions, compatibility analysis, risk assessments, and recommendations.
- **Schematic Generation:** Integrates with KiCad to generate electronic schematic files, with PDF and PNG export options.

### Layer 8 – PCB Design Automation

The planned final stage explores integrating the generated engineering design information with KiCad and FreeRouting for PCB design automation.

This stage is identified as future development in the current project documentation.

## 4. LLM Integration Using Ollama

A significant aspect of the project is the use of Ollama for locally hosted LLM inference.

Instead of depending exclusively on cloud-based AI services, the application integrates locally running language models through Ollama.

Several models were explored for different engineering-related tasks, including:

- Phi-3 Mini – General-purpose language processing.
- DeepSeek Coder 1.3B – Technical processing and engineering-related tasks.
- Qwen 2.5 0.5B – Lightweight and faster processing.
- LFM 2.5 Thinking – Requirements extraction and reasoning-oriented tasks.
- Electrical Engineer V2 – Electronic engineering and hardware-related recommendations.

The LLM integration is managed through a Python-based client, allowing different application modules to interact with the locally hosted models.

This approach provides an opportunity to investigate model suitability, response quality, and computational requirements for engineering applications.

## 5. Technologies and Tools

**Programming and Application Development**
- Python
- Streamlit
- JSON
- Pandas

**Artificial Intelligence**
- Large Language Models (LLMs)
- Ollama
- Prompt Engineering
- Local LLM Inference

**System Modelling and Data Representation**
- NetworkX
- Graphviz
- Structured Data Processing

**Electronic Engineering and Design Automation**
- KiCad
- Netlist Generation
- Electronic Component Datasheet Research
- DuckDuckGo Search Integration

## 6. Key Technical Contributions

- Explored the application of locally hosted LLMs in electronic engineering design workflows.
- Developed a modular Python-based application architecture integrating AI models with engineering processing modules.
- Implemented natural-language engineering requirement processing and structured information extraction.
- Integrated component research and recommendation workflows using web search and LLM assistance.
- Developed component validation workflows based on technical specifications and engineering constraints.
- Implemented graph-based system representation using NetworkX.
- Integrated automated generation of engineering block diagrams, BOMs, reports, and KiCad schematics.
- Developed an interactive Streamlit interface to manage the different stages of the engineering workflow.

## 7. Project Significance

This project explores the possibility of using LLMs beyond conventional conversational applications by integrating them into structured engineering workflows.

It demonstrates how AI-based language processing can be combined with Python programming, engineering specifications, graph-based modelling, and established electronic design tools to support different stages of the electronic engineering design process.

The overall objective is to reduce repetitive engineering tasks, improve the organization of design information, and provide an integrated environment for AI-assisted electronic system development.

## 8. Project Resources

**Source Code:** [GitHub – AI Engineering Designer](https://github.com/shakirahmadh2566/AI_NLP_Electronic_Engineering_Requirement_Extractor.git)

**Primary Technologies:** Python, Ollama, LLMs, Streamlit, NetworkX, Graphviz, KiCad.