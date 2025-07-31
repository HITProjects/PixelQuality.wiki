## Introduction  
The **First Comprehensive Dataset with Multiple Distortion Types for Visual Just-Noticeable Differences (JND)** is the first dataset to provide a wide range of **25 different distortion types** for JND modeling. Unlike prior JND datasets that focused only on compression distortions, this dataset extends JND analysis to multiple types of image degradations, making it valuable for developing **generalized JND models** that can reflect the human visual system’s sensitivity to varied distortions.  

This dataset was introduced in the paper:  
> **Yaxuan Liu, Jian Jin, Yuan Xue, Weisi Lin.** *The First Comprehensive Dataset with Multiple Distortion Types for Visual Just-Noticeable Differences*.  
Harbin Engineering University · Nanyang Technological University · Fudan University  

---

## Process  
The dataset was created using a **coarse-to-fine JND selection scheme**:

1. **Coarse JND Candidate Selection**  
   - Candidate images were extracted from existing Image Quality Assessment (IQA) datasets: **TID2008**, **TID2013**, and **KADID-10k**.  
   - Distorted images were filtered based on **Mean Opinion Scores (MOS)** thresholds to quickly identify high-quality candidates likely to be at JND levels.  

2. **Fine JND Map Selection**  
   - A **crowdsourced subjective assessment** was conducted via Amazon Mechanical Turk (AMT).  
   - Workers participated in a **flicker test** where pristine and candidate images alternated at 8 Hz.  
   - They classified each candidate as **no flicker**, **slight flicker**, or **obvious flicker**.  
   - Images rated as *no flicker* or *slight flicker* were kept as final JND maps.  

**Calibration** was performed to ensure images appeared the same physical size across devices using a credit-card-sized reference, and workers were asked to maintain a 30 cm viewing distance.  

---

## Dataset Breakdown  

- **Reference Images**: 106 pristine source images (`ref_img` folder)  
- **Distorted Images**: 1,642 JND maps (`jnd_img` folder)  
- **Distortion Types**: 25 categories  
- **Resolution**: All images are high quality, resolutions inherited from source IQA datasets (mainly around 512×512 to 1024×1024 pixels).  
- **Semantic Diversity**: Source images span 8 categories: People (12), Animals (16), Plants (12), Objects (21), Landscapes (9), Outdoor Scenes (15), Buildings (12), and Nature (9).  

---

## Image Format  
- Images are stored in **PNG** format to preserve quality without introducing additional compression artifacts.  

---

## Label Format  

Filenames encode both **reference image ID**, **distortion type**, and **distortion level**.

**Naming Convention**  
- Example: `I01_02_01`  
  - `I01`: Reference image number  
  - `02`: Distortion type serial number  
  - `01`: Distortion level  

**Structure Example**  

| Filename   | Reference ID | Distortion Type | Distortion Level |
|------------|-------------|----------------|-----------------|
| I01_02_01  | I01         | 02             | 01              |
| I12_14_03  | I12         | 14             | 03              |

**Ratings**  
- Subjective labels were collected using scores:  
  - **1** = No Flicker  
  - **2** = Slight Flicker  
  - **3** = Obvious Flicker  
- After outlier removal using ITU-R BT.500 guidelines, images with an **average score < 2.5** were classified as JND maps.  

---

## Distortion Types  

The dataset covers 25 types of distortions:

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

---

## Main Dataset Page  
- **Google Drive Download**: [Dataset Link](https://drive.google.com/file/d/14sy2k5SXNDkrFCZIf-oQ7tVSSQsdjbnT/view)  
- **GitHub Repository**: [Dataset GitHub](https://github.com/jianjin008/Dataset-with-Multiple-Distortion-Types-for-Visual-Just-Noticeable-Differences/tree/main)  

---

## Associated Paper  
**Yaxuan Liu, Jian Jin, Yuan Xue, Weisi Lin**  
*The First Comprehensive Dataset with Multiple Distortion Types for Visual Just-Noticeable Differences*  
Harbin Engineering University, Nanyang Technological University, and Fudan University.  
