
# Contralateral Image Registration and Subtraction of Chest X-ray Images for Pulmonary Nodule Visualization

### Medical Image Processing Using Affine ECC Registration and Contralateral Subtraction

---

##  Project Overview

This project focuses on improving the visualization of pulmonary nodules in chest X-ray images using **Contralateral Image Subtraction (CIS)**.

Pulmonary nodules can be difficult to identify in conventional chest radiographs because they may overlap with anatomical structures such as ribs, blood vessels, and surrounding lung tissues.

To address this challenge, the project implements a contralateral subtraction pipeline in which a horizontally mirrored chest X-ray is geometrically aligned with the original image and subsequently subtracted.

The underlying principle is that approximately symmetrical anatomical structures may be suppressed, while asymmetric structures may become more conspicuous in the resulting subtraction image.

The project investigates the effectiveness of this approach through image registration, subtraction, contrast enhancement, and quantitative Contrast-to-Noise Ratio (CNR) evaluation.

---

##  Dataset

### JSRT – Japanese Society of Radiological Technology

The project uses the publicly available JSRT Standard Digital Image Database.

**Dataset Characteristics:**

- Total images: 247 chest radiographs.
- Nodule-containing images: 154.
- Non-nodule images: 93.
- Original image resolution: 2048 × 2048 pixels.
- Image depth: 12-bit grayscale.

**Additional Data:**

- SCR database for anatomical lung masks.
- Published JSRT metadata containing nodule coordinates, sizes, and subtlety scores.

**Dataset Sources:**
- [JSRT Official Dataset](http://db.jsrt.or.jp/eng.php)
- [SCR Database](https://zenodo.org/records/7056076)

---

##  Project Objectives

- Implement contralateral mirroring of chest radiographs.
- Register mirrored images with original radiographs using affine ECC registration.
- Restrict image processing to lung regions using anatomical masks.
- Generate raw contralateral subtraction images.
- Apply contrast enhancement for improved visualization.
- Quantitatively evaluate image contrast using CNR.
- Investigate the strengths and limitations of registration-based subtraction.

---

##  Methodology

The proposed image-processing pipeline consists of the following stages:

### 1. Image Preprocessing

- Load original 12-bit JSRT chest radiographs.
- Convert image intensity values into 8-bit grayscale.
- Resize images from 2048 × 2048 to 512 × 512 pixels.
- Prepare images for subsequent registration and subtraction.

### 2. Contralateral Image Generation

The original chest X-ray is horizontally flipped to generate a mirrored representation of the opposite side of the chest.

### 3. Affine Image Registration

The mirrored image is aligned with the original radiograph using the **Enhanced Correlation Coefficient (ECC)** algorithm.

- Registration model: Affine transformation.
- Implementation: OpenCV `findTransformECC()`.
- Gaussian smoothing is applied during registration.
- The original image is treated as the fixed image and the mirrored image as the moving image.

### 4. Lung Region Restriction

Lung-region masks obtained from the SCR database are used to restrict the subtraction process.

The available lung annotation is resized and mirrored to construct an approximate bilateral lung ROI.

A registration validity mask is also generated to exclude invalid pixels after image transformation.

### 5. Intensity Normalization

Mean and standard deviation of the original and registered images are matched within the valid lung region to reduce global intensity differences.

### 6. Image Subtraction

Absolute pixel-wise subtraction is performed between the original radiograph and the intensity-normalized registered mirror.

Pixels outside the valid lung region are suppressed.

### 7. Contrast Enhancement

Contrast Limited Adaptive Histogram Equalization (CLAHE) is applied to the subtraction image to improve visualization of asymmetric structures.

**Important:** Quantitative CNR evaluation is performed using the raw subtraction image, not the CLAHE-enhanced visualization.

---

##  Project Workflow

```text
       JSRT CHEST X-RAY DATASET
                  |
                  ▼
          IMAGE PREPROCESSING
       12-bit to 8-bit Conversion
          Resizing to 512 × 512
                  |
                  ▼
       CONTRALATERAL MIRRORING
                  |
                  ▼
         AFFINE ECC REGISTRATION
                  |
                  ▼
          REGISTRATION VALIDITY
                MASK
                  |
                  ▼
          LUNG ROI RESTRICTION
                  |
                  ▼
          INTENSITY NORMALIZATION
                  |
                  ▼
           IMAGE SUBTRACTION
                  |
                  ▼
          CLAHE ENHANCEMENT
                  |
                  ▼
          CNR-BASED EVALUATION
                  |
                  ▼
        RESULTS VISUALIZATION
```

---

##  Quantitative Evaluation

The primary quantitative evaluation metric is **Contrast-to-Noise Ratio (CNR)**.

CNR measures the contrast between the nodule region and its surrounding background relative to background intensity variation.

### CNR Formula

CNR is calculated using:

CNR = |μ_nodule - μ_background| / σ_background

Where:

- μ_nodule = Mean intensity of the nodule ROI.
- μ_background = Mean intensity of the surrounding background ROI.
- σ_background = Standard deviation of the background ROI.

Published nodule coordinates and sizes are used to define circular nodule regions and surrounding background regions.

### Evaluation Results

The formal project report evaluates 10 published JSRT nodule cases.

| Evaluation Parameter | Result |
|---|---:|
| Evaluated Cases | 10 |
| Mean ECC Registration Score | 0.9192 |
| Mean Original CNR | 1.0438 |
| Mean Raw Subtraction CNR | 1.2916 |
| Cases with Improved CNR | 7 / 10 |
| Mean Individual CNR Improvement | 36.2% |

The mean CNR increased from 1.0438 to 1.2916 after contralateral subtraction in the evaluated subset.

The mean of individual per-case percentage improvements was 36.2%.

These results indicate increased local image contrast in several evaluated cases, although performance varied across images.

### Batch Processing Summary

An additional batch-processing experiment on the 154 selected nodule images reported:

- Successfully processed images: 153.
- Failed images: 1.
- Images with increased CNR: 100.
- Images with decreased CNR: 53.

These batch-processing results are reported separately from the 10-case quantitative evaluation in the formal project report.

---

##  Technology Stack

- **Programming Language:** Python
- **Image Processing:** OpenCV
- **Numerical Computing:** NumPy
- **Data Handling:** Pandas
- **Visualization:** Matplotlib
- **Development Environment:** Google Colab

---

##  Current Development Status

**Image Processing Implementation and Quantitative Evaluation Completed**

Implemented components include:

- JSRT chest X-ray dataset preprocessing.
- Contralateral image generation through horizontal mirroring.
- Affine image registration using ECC.
- Registration validity masking.
- Approximate bilateral lung ROI construction.
- Intensity normalization.
- Raw image subtraction.
- CLAHE-based visualization enhancement.
- CNR-based quantitative evaluation.
- Batch image processing and performance analysis.

---

##  Limitations

- Affine registration is less flexible than advanced deformable registration techniques.
- The left and right lungs are not perfectly anatomically symmetrical.
- The bilateral lung ROI is approximate rather than a ground-truth bilateral segmentation.
- Residual anatomical structures may introduce subtraction artefacts.
- CNR improvement does not establish improved clinical detection or diagnostic accuracy.
- Quantitative evaluation in the formal report is limited to 10 published JSRT nodule cases.
- No radiologist-based evaluation has been performed.
- The circular nodule ROI is based on published metadata and is not a pixel-level nodule segmentation mask.

---

##  Future Scope

- Implement B-spline or other deformable image registration techniques.
- Improve bilateral lung segmentation accuracy.
- Reduce residual anatomical structures and subtraction artefacts.
- Investigate performance based on nodule size and subtlety.
- Evaluate the approach using additional chest X-ray datasets.
- Conduct radiologist-based visual assessment.
- Investigate downstream pulmonary nodule detection applications.

---

##  Research References

1. Kawaguchi T, Harada Y, Nagata R, Miyake H. *Image Registration Methods for Contralateral Subtraction of Chest Radiographs.* Medical Imaging Technology. 2010;28(5):351–361.

2. Tsukuda S, et al. *Detection of lung nodules on digital chest radiographs: potential usefulness of a new contralateral subtraction technique.* Radiology. 2002;223(1):199–203.

3. Li Q, Katsuragawa S, Doi K. *Improved contralateral subtraction images by use of elastic matching technique.* Medical Physics. 2000;27(8):1934–1942.

---

##  Project Focus

`Medical Image Processing` `Chest X-ray` `Image Registration` `Contralateral Subtraction` `Affine ECC` `OpenCV` `CLAHE` `CNR Evaluation` `Pulmonary Nodule Visualization` `Python`

---

##  Disclaimer

This project is an academic medical image-processing and visualization study. It is not a clinically validated diagnostic system and should not be used as a substitute for professional radiological assessment.
