# Intelligent Computer Vision Document Scanner Pro

[![OpenCV](https://img.shields.io/badge/Computer%20Vision-OpenCV%204.8-5C3EE8.svg)](https://opencv.org/)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB.svg)](https://www.python.org/)
[![NumPy](https://img.shields.io/badge/Math-NumPy-013243.svg)](https://numpy.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-10B981.svg)](LICENSE)

<div align="center">
  <img src="https://raw.githubusercontent.com/sohailahmed-bsrh/myportfolio/main/assets/images/thumbnail/document-scanner.jpeg" width="850" alt="Document Scanner Preview" style="border-radius: 8px; box-shadow: 0 4px 16px rgba(0,0,0,0.2);"/>
</div>

## System Overview
The **Intelligent Computer Vision Document Scanner** is an algorithmic image transformation pipeline that automatically detects paper document boundaries from arbitrary smartphone photos, corrects geometric perspective distortion, removes shadows, and sharpens text readability into clean, professional scan-quality digital assets.

---

## Geometric Transformation Pipeline

```mermaid
flowchart LR
    A[Uncalibrated Mobile Photo] --> B[Grayscale Conversion & Gaussian Blur 5x5]
    B --> C[Canny Edge Detection 75/200]
    C --> D[Contour Approximation & 4-Point Polygon Extraction]
    D --> E[Perspective Warp Matrix Transform cv2.getPerspectiveTransform]
    E --> F[Adaptive Gaussian Thresholding Text Enhancement]
    F --> G[Crisp PDF / JPEG Document Output]
```

---

## Core Algorithmic Capabilities

1. **Automatic Four-Point Polygon Edge Detection**:
   - Uses Douglas-Peucker contour approximation to locate the 4 corners of target paper sheets even on noisy backgrounds (wooden desks, fabric, tables).

2. **Homography & Perspective Transformation**:
   - Calculates the top-down bird-eye view transformation matrix to rectify skewed angles and geometric warping.

3. **Binarization & Contrast Normalization**:
   - Applies local adaptive Gaussian thresholding to isolate handwriting and printed text while canceling non-uniform shadows and lighting glare.

---

## Comparative Visual Demonstration

<div align="center">
  <table>
    <tr>
      <td width="50%" align="center">
        <img src="dataset/input_images/mydoc1.jpg" width="100%" alt="Raw Skewed Input Photo"/>
        <br/><b>Input: Skewed Camera Photo with Shadows</b>
      </td>
      <td width="50%" align="center">
        <img src="dataset/output_images/1792d3ba_test1.jpg" width="100%" alt="Perspective Corrected Output"/>
        <br/><b>Output: Rectified & Binarized Scanned Document</b>
      </td>
    </tr>
  </table>
</div>

---

## Local Execution Guide

```bash
git clone https://github.com/sohailahmed-bsrh/document-scanner-project.git
cd document-scanner-project
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python app.py --image dataset/input_images/mydoc1.jpg
```

---

## Author & Engineering Profile

<div align="center">
  <img src="https://avatars.githubusercontent.com/u/359389843?v=4" width="115" height="115" style="border-radius: 50%; border: 3px solid #5C3EE8;" alt="Sohail Ahmed"/>
  <br/>
  <h3>Sohail Ahmed</h3>
  <p><strong>AI Engineer | Machine Learning Specialist | Full-Stack AI Developer</strong></p>
  <p>Specialized in computer vision pipelines, deep neural architectures, and scalable machine learning systems.</p>

  <p>
    <a href="https://github.com/sohailahmed-bsrh" target="_blank">
      <img src="https://img.shields.io/badge/GitHub-sohailahmed--bsrh-181717?style=flat-square&logo=github" alt="GitHub"/>
    </a>
    <a href="https://sohailahmed-bsrh.github.io/myportfolio/" target="_blank">
      <img src="https://img.shields.io/badge/Portfolio-Live%20Website-0284C7?style=flat-square&logo=google-chrome&logoColor=white" alt="Portfolio"/>
    </a>
    <a href="https://wa.me/923295619719" target="_blank">
      <img src="https://img.shields.io/badge/WhatsApp-%2B92%20329%205619719-25D366?style=flat-square&logo=whatsapp" alt="WhatsApp"/>
    </a>
    <a href="mailto:bsrh.tech@gmail.com">
      <img src="https://img.shields.io/badge/Email-bsrh.tech%40gmail.com-EA4335?style=flat-square&logo=gmail" alt="Email"/>
    </a>
  </p>
</div>

---

### License
This repository is licensed under the [MIT License](LICENSE) - free for educational, commercial, and research benchmarking.
