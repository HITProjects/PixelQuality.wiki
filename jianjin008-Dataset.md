## Introduction  
The **First Comprehensive Dataset with Multiple Distortion Types for Visual Just-Noticeable Differences (JND)** is the first JND dataset to cover a wide range of **25 different distortion types**.  
Unlike earlier JND datasets which focused mainly on compression distortions, this dataset provides a **generalized benchmark** for modeling human perceptual sensitivity across multiple distortions.  
It enables training and evaluation of deep learning models for **interpolation detection, perceptual quality assessment, and screen pixel burn-in identification**.  

***

## Process  

The dataset was built through a **two-stage JND selection scheme** combining objective filtering with subjective human testing.  

### Step 1: Coarse Candidate Selection  
- Distorted images were taken from established Image Quality Assessment (IQA) datasets: **TID2008**, **TID2013**, and **KADID-10k**.  
- **Mean Opinion Scores (MOS)** were normalized for each dataset to ensure comparability.  
- Images with high MOS (i.e., nearly indistinguishable from their reference) were chosen as JND candidates.  
  - MOS thresholds:  
    - **KADID-10k** → 0.855  
    - **TID2013 / TID2008** → 0.795  

### Step 2: Fine JND Selection via Flicker Test  
- Candidates were evaluated through **crowdsourced subjective assessment** on Amazon Mechanical Turk (AMT).  
- **Test Protocol:**  
  - Each candidate alternated with its pristine reference at **8 Hz**.  
  - Raters judged visibility of differences as:  
    - **1 = No Flicker** (no visible change)  
    - **2 = Slight Flicker** (subtle differences, e.g., mild brightness change)  
    - **3 = Obvious Flicker** (clear differences across the image)  
- **Calibration:** Workers resized a frame to match a credit-card-sized reference (85mm × 53.98mm) to ensure consistent viewing scale, and viewed images from a distance of 30 cm.  
- Only images with an **average rating < 2.5** (after removing unreliable responses using ITU-R BT.500) were selected as final JND maps.  

***

## Dataset Breakdown  

**Structure**
<pre>
Dataset-JND
├── ref_img
│ ├── I01.png
│ ├── ...
│ └── I106.png
├── jnd_img
│ ├── I01_02_01.png
│ ├── ...
│ └── I106_25_03.png
├── mos.txt
├── paper.pdf
└── README.txt
</pre>


***

**Images**  
- **Reference Images**: 106 pristine source images  
- **Distorted Images**: 1,642 JND images  
- **Format**: PNG  
- **Resolution**: 512×512 to 1024×1024  
- **Semantic Categories**: People (12), Animals (16), Plants (12), Objects (21), Landscapes (9), Outdoor (15), Buildings (12), Nature (9)  

<img width="512" height="384" alt="I34" src="https://github.com/user-attachments/assets/b637f819-515e-4f42-ab3e-9d63220f1ffc" />

<img width="512" height="384" alt="I34_19_01" src="https://github.com/user-attachments/assets/4e8b174b-6d31-488b-8b48-90ac4c2e1c9c" />

<img width="512" height="384" alt="I34_14_01" src="https://github.com/user-attachments/assets/6e6b8984-4dfe-4419-81a1-1a16e3a80f13" />

***

## Label Format  

**Naming Convention**  
- Example: `I01_02_01`  
  - `I01` → Reference image ID  
  - `02` → Distortion type ID  
  - `01` → Distortion level  

**Label Structure Example**  

| image id | distortion type | number of ratings | mean | std | ratings |
|----------|----------------|------------------|------|-----|---------|
| I01_02_01 | Additive noise in color components | 30 | 1.9 | 0.42 | [1, 2, 2, 1, 2, 1, 2, 1, 1, 2, 1, 1, 2, 1, 2, 2, 1, 2, 1, 1, 2, 2, 1, 2, 1, 1, 2, 1, 2, 1] |
| I12_14_03 | JPEG | 28 | 2.2 | 0.36 | [2, 3, 2, 2, 2, 3, 2, 2, 2, 3, 2, 2, 3, 2, 2, 2, 2, 3, 2, 2, 3, 2, 3, 2, 2, 2, 3, 2] |

**Explanation**  
- **Ratings**: Raw subjective scores from raters (1–3 scale).  
- **Mean/Std**: Statistical summary across raters for each distorted image.  
- **Threshold**: Images with mean < 2.5 were considered JND maps.  

***

## Distortion Types  

1. Additive Gaussian noise (19 maps)  
2. Additive noise in color components (115)  
3. Masked noise (50)  
4. High frequency noise (38)  
5. Denoise (50)  
6. Multiplicative noise (55)  
7. Comfort noise (18)  
8. Motion blur (91)  
9. Gaussian blur (128)  
10. Color diffusion (60)  
11. Color shift (25)  
12. Color quantization (25)  
13. Color saturation (70)  
14. JPEG (95)  
15. JPEG transmission errors (26)  
16. JPEG2000 (123)  
17. Darken (138)  
18. Brighten (68)  
19. Mean shift (233)  
20. Jitter (40)  
21. Non-eccentricity patch (25)  
22. Quantization (36)  
23. Contrast change (54)  
24. Sparse sampling and reconstruction (13)  
25. Chromatic aberrations (47)  

***

## Main Dataset Page  
- **Google Drive**: [Download Here](https://drive.google.com/file/d/14sy2k5SXNDkrFCZIf-oQ7tVSSQsdjbnT/view)  
- **GitHub Repository**: [Project Page](https://github.com/jianjin008/Dataset-with-Multiple-Distortion-Types-for-Visual-Just-Noticeable-Differences/tree/main)  

***

## Associated Paper (Recommended Citation)  
**Yaxuan Liu, Jian Jin, Yuan Xue, Weisi Lin**  
*The First Comprehensive Dataset with Multiple Distortion Types for Visual Just-Noticeable Differences*.  
IEEE Transactions on Circuits and Systems for Video Technology, 2023.  
