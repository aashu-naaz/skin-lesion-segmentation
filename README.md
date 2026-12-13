# Skin Lesion Segmentation Pipeline with Adaptive Contrast Enhancement

A medical imaging pipeline for dermoscopic skin lesion segmentation built for **Applied Signal & Image Processing**.

## Pipeline Overview
- **Preprocessing:** Resolution standardization (`256x256`) and Gaussian noise smoothing to handle varying lighting and image scales.
- **Adaptive Contrast Enhancement:** Contrast Limited Adaptive Histogram Equalization (**CLAHE**) applied to the LAB luminance channel to enhance local lesion boundaries without over-amplifying noise.
- **Segmentation:** **Otsu's automatic thresholding** combined with morphological closing and opening to isolate the lesion mask.
- **Evaluation & Visualization:** Quantitative **Dice Coefficient** and **Intersection over Union (IoU)** metrics computed against ground truth masks, alongside 4-panel visual overlays.
