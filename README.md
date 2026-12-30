# Medical Image Scaling Using Bilinear Interpolation

\<p align="center">   \<strong>A MATLAB/Simulink-Based Functional Simulation\</strong> \</p>

\<p align="center">   Digital Image Processing | Hardware-Oriented Architecture | MATLAB & Simulink \</p>

---

## 1. Project Overview

Image scaling is a fundamental operation in digital image processing, particularly in applications requiring images to be adapted to different spatial resolutions.

This project presents the design and functional simulation of a hardware-oriented image scaling system using MATLAB and Simulink. The system performs both upscaling and downscaling operations using bilinear interpolation.

The developed architecture incorporates BRAM-like memory modeling, a Finite State Machine (FSM)-based controller, address generation, pixel capture, image processing, and frame buffering.

Two scaling operations are implemented:

- **Upscaling:** Increasing image resolution from 200 × 200 to 300 × 300 pixels.
- **Downscaling:** Reducing image resolution from 200 × 200 to 100 × 100 pixels.

An additional anti-aliasing filtering stage is integrated into the downscaling process to attenuate high-frequency components before interpolation.

## 2. System Architecture

The system is organized into modular functional units, each responsible for a specific stage of the image processing pipeline.

### Main Components

| Component             | Function                                                       |
| --------------------- | -------------------------------------------------------------- |
| BRAM Memory Model     | Stores and provides access to image pixel values.              |
| FSM Controller        | Coordinates the processing sequence and control signals.       |
| Address Generator     | Generates memory addresses for pixel access.                   |
| Pixel Capture Unit    | Retrieves four neighboring pixels required for interpolation.  |
| Image Processing Unit | Performs bilinear interpolation and anti-aliasing operations.  |
| Frame Buffer          | Stores processed pixel values for output image reconstruction. |

### Processing Pipeline

```mermaid
flowchart TD
    A["Input Image (200 × 200)"] --> B["BRAM Memory Model"]
    B --> C["Address Generator"]
    C --> D["Pixel Capture"]
    D --> E["Image Processing Unit"]
    E --> F["Frame Buffer"]
    F --> G["Output Image"]
```

The FSM controller coordinates the processing stages and manages the operation sequence.

## 3. Image Scaling Methods

### 3.1 Bilinear Interpolation

Bilinear interpolation is a two-dimensional interpolation technique that estimates a new pixel intensity using four neighboring pixels.

The interpolation equation is:

```math
P(x,y) = (1-a)(1-b)P_{00} + a(1-b)P_{10} + (1-a)bP_{01} + abP_{11}
```

Where:

- P00, P10, P01, and P11 represent the four neighboring pixel values.
- a and b represent the fractional distances in horizontal and vertical directions.

Q8 fixed-point representation is used in the upscaling implementation.

### 3.2 Upscaling

The upscaling operation increases the input image dimensions from 200 × 200 to 300 × 300 pixels.

Bilinear interpolation estimates the additional pixel values using the surrounding input pixels.

### 3.3 Downscaling and Anti-Aliasing

The downscaling operation reduces the input image dimensions from 200 × 200 to 100 × 100 pixels.

To minimize potential aliasing artifacts, a separable low-pass filter is applied before interpolation.

The filter coefficients are:

```math
h = \frac{1}{4}\begin{bmatrix}1 & 2 & 1\end{bmatrix}
```

The filtering process consists of two stages:

1. Horizontal filtering.
2. Vertical filtering.

The filtered image is subsequently processed using bilinear interpolation.

## 4. Simulation Results

The system was evaluated using a 200 × 200 grayscale sample image.

### 4.1 Original Input Image



### 4.2 Upscaling Result



The input image is enlarged to 300 × 300 pixels using bilinear interpolation.

### 4.3 Downscaling Result



The image is reduced to 100 × 100 pixels.

### 4.4 Downscaling with Anti-Aliasing



A low-pass filtering stage is incorporated before interpolation to reduce high-frequency components.

## 5. Performance Evaluation

The generated images are compared with MATLAB reference outputs using four quantitative image quality metrics:

- Mean Squared Error (MSE)
- Mean Absolute Error (MAE)
- Peak Signal-to-Noise Ratio (PSNR)
- Global Structural Similarity Index (SSIM)

### Quantitative Results

| Evaluation Metric |  Upscaling | Downscaling |
| ----------------- | ---------: | ----------: |
| Input Dimensions  |  200 × 200 |   200 × 200 |
| Output Dimensions |  300 × 300 |   100 × 100 |
| MSE               |     1.5239 |     76.3122 |
| MAE               |     0.5617 |      4.6118 |
| PSNR              | 46.3012 dB |  29.3049 dB |
| Global SSIM       |     0.9996 |      0.9817 |

The upscaling experiment achieves a PSNR of 46.30 dB and a Global SSIM of 0.9996, indicating high similarity to the MATLAB reference output.

The downscaling experiment achieves a PSNR of 29.30 dB and a Global SSIM of 0.9817, demonstrating strong structural similarity to its corresponding reference.

### 5.1 Upscaling Comparison



### 5.2 Downscaling Comparison



The numerical results are also provided in `data/Final_Metrics_Table.csv`.

## 6. Repository Structure

```text
medical_image_scaling/
│
├── simulink/
│   └── Project_Simulink.slx
│
├── results/
│   ├── Original_200x200.png
│   ├── Upscale_300x300.png
│   ├── Downscale_100x100.png
│   ├── Downscaled_AntiAliasing_100x100.png
│   ├── Upscale_Comparison.png
│   ├── Downscale_Comparison.png
│   ├── Upscale_MATLAB_Reference.png
│   ├── Downscale_MATLAB_Reference.png
│   └── matlab_figures/
│       ├── Upscale_Comparison.fig
│       └── Downscale_Comparison.fig
│
├── data/
│   ├── Final_Metrics_Table.csv
│   ├── Project4_Final_Results.mat
│   └── Project_Workspace.mat
│
├── documentation/
│
└── README.md
```

## 7. How to Run

### Requirements

- MATLAB
- Simulink
- MATLAB environment compatible with the saved model

### Execution Steps

1. Clone or download this repository.
2. Open MATLAB and navigate to the repository directory.
3. If required by the model, load the saved workspace:

```matlab
load('data/Project_Workspace.mat');
```

4. Open the Simulink model:

```matlab
open_system('simulink/Project_Simulink.slx');
```

5. Run the simulation through the Simulink interface.
6. Examine the generated images and evaluation results.

To inspect the saved simulation results:

```matlab
results = load('data/Project4_Final_Results.mat');
```

The results file includes the original image, resized outputs, MATLAB reference images, pixel data, and evaluation metrics.

## 8. Limitations and Future Work

The current project focuses on functional simulation rather than physical hardware implementation.

The main limitations are:

- No physical FPGA implementation or hardware synthesis was performed.
- FPGA resource utilization and power consumption were not measured.
- Experiments were conducted using a grayscale sample image rather than a real medical imaging dataset.
- Evaluation was limited to the selected image and scaling configurations.

Potential future improvements include:

- Testing with real medical imaging datasets.
- Comparing different interpolation algorithms.
- Optimizing anti-aliasing filters.
- Implementing the architecture on FPGA hardware.
- Evaluating hardware resource utilization and processing performance.

## 9. Technologies Used

- MATLAB
- Simulink
- MATLAB Function Blocks
- Bilinear Interpolation
- BRAM Memory Modeling
- Finite State Machine (FSM)
- Fixed-Point Arithmetic
- Digital Image Processing

---

**Project Category:** Digital Image Processing and Hardware-Oriented Functional Simulation


