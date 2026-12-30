# Medical Image Scaling Using Bilinear Interpolation

**A MATLAB/Simulink-Based Functional Simulation**

Digital Image Processing | Hardware-Oriented Architecture | MATLAB & Simulink

---

## 1. Project Overview

Image scaling is a fundamental operation in digital image processing, particularly in applications requiring images to be adapted to different spatial resolutions.

This project presents the design and functional simulation of a hardware-oriented image scaling system using MATLAB and Simulink.

The system performs two operations:

- **Upscaling:** Increasing image resolution from 200 × 200 to 300 × 300 pixels.
- **Downscaling:** Reducing image resolution from 200 × 200 to 100 × 100 pixels.

Bilinear interpolation is used for both operations. An anti-aliasing filtering stage is additionally incorporated into downscaling to attenuate high-frequency components before interpolation.

The architecture includes BRAM-like memory modeling, an FSM-based controller, address generation, pixel capture, image processing, and frame buffering.

---

## 2. System Architecture

The developed system consists of six main functional components.

| Component | Function |
|---|---|
| BRAM Memory Model | Stores and provides access to image pixel values. |
| FSM Controller | Coordinates the processing sequence. |
| Address Generator | Generates memory addresses for pixel access. |
| Pixel Capture Unit | Retrieves four neighboring pixels. |
| Image Processing Unit | Performs interpolation and anti-aliasing. |
| Frame Buffer | Stores processed pixel values. |

### Processing Pipeline

The main data processing sequence is illustrated below:

```text
       INPUT IMAGE
            |
            v
      BRAM MEMORY
            |
            v
    ADDRESS GENERATOR
            |
            v
      PIXEL CAPTURE
            |
            v
   IMAGE PROCESSING UNIT
            |
            v
       FRAME BUFFER
            |
            v
       OUTPUT IMAGE
```

The FSM controller coordinates these stages and manages the processing sequence.

---

## 3. Image Scaling Methods

### 3.1 Bilinear Interpolation

Bilinear interpolation estimates a new pixel intensity using four neighboring pixels surrounding the target coordinate.

The interpolation equation is:

**P(x,y) = (1 − a)(1 − b)P₀₀ + a(1 − b)P₁₀ + (1 − a)bP₀₁ + abP₁₁**

Where:

- P₀₀, P₁₀, P₀₁, and P₁₁ represent the four neighboring pixel values.
- a and b represent fractional distances in horizontal and vertical directions.

Q8 fixed-point representation is used in the upscaling implementation.

### 3.2 Upscaling

The input image is enlarged from 200 × 200 to 300 × 300 pixels.

Bilinear interpolation estimates additional pixel values using the surrounding input pixels.

### 3.3 Downscaling and Anti-Aliasing

The input image is reduced from 200 × 200 to 100 × 100 pixels.

A separable low-pass filter is applied before interpolation to reduce high-frequency components.

The filter coefficients are:

**h = ¼ [1  2  1]**

The filtering process consists of:

1. Horizontal filtering.
2. Vertical filtering.

The filtered image is subsequently processed using bilinear interpolation.

---

## 4. Simulation Results

The system was evaluated using a 200 × 200 grayscale sample image.

### 4.1 Original Input Image

![Original Input Image](results/Original_200x200.png)

*Figure 1. Original grayscale input image (200 × 200).*

### 4.2 Upscaling Result

![Upscaling Result](results/Upscale_300x300.png)

*Figure 2. Upscaled output image (300 × 300).*

### 4.3 Downscaling Result

![Downscaling Result](results/Downscale_100x100.png)

*Figure 3. Downscaled output image (100 × 100).*

### 4.4 Downscaling with Anti-Aliasing

![Anti-Aliasing Result](results/Downscaled_AntiAliasing_100x100.png)

*Figure 4. Downscaled image with anti-aliasing filtering.*

---

## 5. Performance Evaluation

The generated images are compared with MATLAB reference outputs using four image quality metrics:

- Mean Squared Error (MSE)
- Mean Absolute Error (MAE)
- Peak Signal-to-Noise Ratio (PSNR)
- Global Structural Similarity Index (SSIM)

### Quantitative Results

| Evaluation Metric | Upscaling | Downscaling |
|---|---:|---:|
| Input Dimensions | 200 × 200 | 200 × 200 |
| Output Dimensions | 300 × 300 | 100 × 100 |
| MSE | 1.5239 | 76.3122 |
| MAE | 0.5617 | 4.6118 |
| PSNR | 46.3012 dB | 29.3049 dB |
| Global SSIM | 0.9996 | 0.9817 |

The upscaling experiment achieves a PSNR of 46.30 dB and a Global SSIM of 0.9996, indicating high similarity to the MATLAB reference output.

The downscaling experiment achieves a PSNR of 29.30 dB and a Global SSIM of 0.9817, demonstrating strong structural similarity to its corresponding reference.

### 5.1 Upscaling Comparison

![Upscaling Comparison](results/Upscale_Comparison.png)

*Figure 5. Comparison between the original image, Simulink output, and MATLAB reference.*

### 5.2 Downscaling Comparison

![Downscaling Comparison](results/Downscale_Comparison.png)

*Figure 6. Comparison between the original image, Simulink output, and MATLAB reference.*

The numerical evaluation results are available in `data/Final_Metrics_Table.csv`.

---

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
│   ├── Upscale_Comparison.fig
│   └── Downscale_Comparison.fig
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

---

## 7. How to Run

### Requirements

- MATLAB
- Simulink
- Compatible MATLAB environment for the saved model

### Execution Steps

1. Clone or download this repository.
2. Open MATLAB.
3. Navigate to the repository directory.
4. Load the saved workspace if required:

```matlab
load('data/Project_Workspace.mat');
```

5. Open the Simulink model:

```matlab
open_system('simulink/Project_Simulink.slx');
```

6. Run the simulation through the Simulink interface.
7. Examine the generated images and evaluation metrics.

To inspect the saved simulation results:

```matlab
results = load('data/Project4_Final_Results.mat');
```

---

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

---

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
