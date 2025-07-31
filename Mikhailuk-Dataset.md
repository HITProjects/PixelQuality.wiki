## Introduction
The **Tampere Image Database 2013 (TID2013)** is a large-scale dataset designed for the evaluation of **full-reference image visual quality assessment metrics**. It contains **25 reference images** and **3,000 distorted images** across **24 distortion types** and **5 levels of distortion** each.

TID2013 extends the earlier TID2008 database by introducing **7 new distortion types** and one more level of distortion intensity, making it a more challenging benchmark for human-visual-system (HVS)-based image quality metrics.

The dataset also provides **Mean Opinion Scores (MOS)**, derived from 971 subjective experiments conducted across **five countries** (Finland, France, Italy, Ukraine, and USA). These MOS values allow researchers to compare objective metrics with human perception.

***

## Process
The subjective evaluation was carried out using a **tristimulus methodology**:

- Each test displayed **three images simultaneously**: one reference and two distorted versions.
- Observers were asked:  
  *"Select the distorted image that looks closer in quality to the reference."*
- Each distorted image participated in **nine pair-wise comparisons**, ensuring robust scoring.
- MOS values were computed as the **average preference score** across all observers, after removing outlier judgments.

The experiments were conducted both **in laboratories (under ITU-R BT.500 recommendations)** and **via the Internet**. The total number of comparisons exceeded **524,000**, making TID2013 one of the most comprehensive subjective image quality datasets.

***

## Dataset Breakdown

### Structure
```text
TID2013
├── refrence_images
│   ├── i01.bmp
│   ├── ...
│   └── i25.bmp
├── distorted_images
│   ├── i01_01_01.bmp
│   ├── i01_01_02.bmp
│   ├── ...
│   └── i25_24_05.bmp
├── metrics_values # PSNR, SSIM, FSIM, etc.
│   ├── kendall.exe
│   ├── spearman.exe
│   ├── FSIM.txt
│   ├── PSNR.txt
│   ├── ...
├── papers
│   ├── tid2013.pdf
│   ├── euvip_tid2013.pdf
├── mos.txt         # Mean Opinion Scores
├── mos_std.txt     # Standard deviations of MOS
├── mos_with_names.txt
└── readme.txt
```

***

### Distortion Types
TID2013 includes 24 types of distortions:

1. Additive Gaussian noise  
2. Additive noise in color components (more intensive in chroma)  
3. Spatially correlated noise  
4. Masked noise  
5. High frequency noise  
6. Impulse noise  
7. Quantization noise  
8. Gaussian blur  
9. Image denoising (residual noise)  
10. JPEG compression  
11. JPEG2000 compression  
12. JPEG transmission errors  
13. JPEG2000 transmission errors  
14. Non-eccentricity pattern noise  
15. Local block-wise distortions  
16. Mean shift (intensity shift)  
17. Contrast change  
18. Change of color saturation  
19. Multiplicative Gaussian noise  
20. Comfort noise  
21. Lossy compression of noisy images  
22. Image color quantization with dither  
23. Chromatic aberrations  
24. Sparse sampling and reconstruction  

***

### Label Format
Each file is named according to the convention:

iXX_YY_Z.bmp

- **XX** = Reference image number (01–25)  
- **YY** = Distortion type number (01–24)  
- **Z**  = Distortion level (01–05)  

**Example:**  
`i07_09_03.bmp` → Reference image 7, distortion type 9 (Image denoising), distortion level 3. 

![I07](https://github.com/user-attachments/assets/7e26ddc5-24b3-48e6-827a-7f2288a73ce7)

![i07_15_4](https://github.com/user-attachments/assets/27d64f7e-cc73-4514-813e-69deb2596bd3)

![i07_09_5](https://github.com/user-attachments/assets/431ae829-9169-4b68-b7c5-62af038a364f)

***

### Mean Opinion Scores (MOS)
- **File:** `mos.txt`  
- **Scale:** 0 (lowest quality) → 9 (highest quality)  
- **Accuracy:** Standard error ≈ 0.018  
- **Distribution:** Most MOS values fall between 3 and 6, making quality comparisons non-trivial.  

**MOS Example (first 5 lines):**
i01_01_01 5.73
i01_01_02 4.89
i01_01_03 3.42
i01_01_04 2.67
i01_01_05 1.98

***

### Metric Performance Ranking

TID2013 also includes benchmark correlations of common image quality metrics with the human-judged MOS, using both **Spearman** and **Kendall** rank correlation coefficients. These values help assess how well a metric reflects actual human perception.

| Rank | Measure   | Spearman Corr. | Rank | Measure   | Kendall Corr. |
|------|-----------|----------------|------|-----------|---------------|
| 1    | FSIMc     | 0.851          | 1    | FSIMc     | 0.667         |
| 2    | PSNR-HA   | 0.819          | 2    | PSNR-HA   | 0.643         |
| 3    | PSNR-HMA  | 0.813          | 3    | PSNR-HMA  | 0.632         |
| 4    | FSIM      | 0.801          | 4    | FSIM      | 0.630         |
| 5    | MSSIM     | 0.787          | 5    | MSSIM     | 0.608         |
| 6    | PSNRc     | 0.687          | 6    | VSNR      | 0.508         |
| 7    | VSNR      | 0.681          | 7    | PSNR-HVS  | 0.508         |
| 8    | PSNR-HVS  | 0.654          | 8    | PSNRc     | 0.496         |
| 9    | PSNR      | 0.640          | 9    | PSNR-HVS-M| 0.482         |
| 10   | SSIM      | 0.637          | 10   | PSNR      | 0.470         |
| 11   | NQM       | 0.635          | 11   | NQM       | 0.466         |
| 12   | PSNR-HVS-M| 0.625          | 12   | SSIM      | 0.464         |
| 13   | VIFP      | 0.608          | 13   | VIFP      | 0.457         |
| 14   | WSNR      | 0.580          | 14   | WSNR      | 0.446         |

***

### Available Quality Metric Files

The dataset provides precomputed values for several widely used objective metrics:

- `psnrc.txt` - Peak Signal-to-Noise Ratio (chroma)  
- `psnr.txt` - Peak Signal-to-Noise Ratio (luminance only)  
- `ssim.txt` - Structural Similarity Index (SSIM)  
- `mssim.txt` - Multi-Scale SSIM (MSSIM)  
- `psnrhvs.txt` - PSNR-HVS (with HVS modeling)  
- `psnrhvsm.txt` - PSNR-HVS-M  
- `psnrha.txt` - PSNR-HA  
- `psnrhma.txt` - PSNR-HMA  
- `vifp.txt` - Pixel-domain Visual Information Fidelity (VIFP)  
- `nqm.txt` - Noise Quality Measure (NQM)  
- `wsnr.txt` - Weighted Signal-to-Noise Ratio (WSNR)  
- `vsnr.txt` - Visual Signal-to-Noise Ratio (VSNR)  
- `fsim.txt` - Feature Similarity Index (FSIM)  
- `fsimc.txt` - Color FSIM (FSIMc)  

These files allow direct benchmarking of your algorithm against known metrics.

***

### Correlation Testing Tools

The dataset includes executables for ranking correlation analysis:

- `spearman.exe` → computes Spearman rank correlation  
- `kendall.exe` → computes Kendall rank correlation  

**Usage Examples:**
```bash
spearman mos.txt ssim.txt
kendall mos.txt psnr.txt
```

**Example Output**

```bash
kendall.exe mos.txt FSIMc.txt
Noise  : 0.722
Actual : 0.742
Simple : 0.792
Exotic : 0.651
New    : 0.611
Color  : 0.592
Full   : 0.666
```

These tools provide correlation results for the entire dataset and for predefined subsets (e.g., Noise, Simple, Color, Exotic distortions).

***

### Subset-Based Correlation Analysis

In addition to overall correlation values, TID2013 provides correlations computed for **specific distortion subsets**, which reveal how well metrics perform under particular conditions.

| Subset | Description                               | Example Distortions                                     |
|--------|-------------------------------------------|--------------------------------------------------------|
| Noise  | Noise-related distortions                 | Additive Gaussian noise, Impulse noise, Comfort noise  |
| Actual | Common real-world distortions             | JPEG, JPEG2000, Denoising                              |
| Simple | Basic distortions                         | Blur, Contrast change, Color saturation change         |
| Exotic | Unusual/artificial distortions            | Local block-wise distortions, Sparse sampling          |
| New    | Distortions added in TID2013              | Comfort noise, Chromatic aberrations, Sparse sampling  |
| Color  | Color-specific distortions                | Noise in color components, Color quantization          |
| Full   | All 24 distortion types                   | Complete dataset                                       |

**Example Kendall Correlation Results (using FSIMc):**
```bash
Noise : 0.722
Actual : 0.742
Simple : 0.792
Exotic : 0.651
New : 0.611
Color : 0.592
Full : 0.666
```

These results highlight that **no single metric performs perfectly across all categories**.  
For example, FSIMc performs very strongly in the **Simple** subset, but less so in **Exotic** or **Color** distortions.  
This subset analysis helps researchers identify **strengths and weaknesses** of their metrics under different distortion conditions.

***

## Main Dataset Page
- **Official Website & Download**: [http://ponomarenko.info/tid2013.htm](http://ponomarenko.info/tid2013.htm)  
- **Archive Size**: ~913 MB (tid2013.rar)  
- **Format**: Bitmap (BMP)  

***

## Associated Papers (Recommended Citation)

If you use TID2013 in your research, please cite at least one of the following papers:

1. **Ponomarenko, N., Jin, L., Ieremeiev, O., Lukin, V., Egiazarian, K., Astola, J., Vozel, B., Chehdi, K., Carli, M., Battisti, F., & Kuo, C.-C. J.**  
   *Image database TID2013: Peculiarities, results and perspectives.*  
   Signal Processing: Image Communication, 30, 57–77, Jan. 2015.  
   doi: [10.1016/j.image.2014.10.009](https://doi.org/10.1016/j.image.2014.10.009)

2. **Ponomarenko, N., Ieremeiev, O., Lukin, V., Egiazarian, K., Jin, L., Astola, J., Vozel, B., Chehdi, K., Carli, M., Battisti, F., & Kuo, C.-C. J.**  
   *Color Image Database TID2013: Peculiarities and Preliminary Results.*  
   Proceedings of EUVIP 2013, Paris, France, June 10–12, pp. 106–111.

3. **Ponomarenko, N., Ieremeiev, O., Lukin, V., Egiazarian, K., Jin, L., Astola, J., Vozel, B., Chehdi, K., Carli, M., Battisti, F., & Kuo, C.-C. J.**  
   *A New Color Image Database TID2013: Innovations and Results.*  
   Proceedings of ACIVS 2013, Poznan, Poland, Oct. 2013, pp. 402–413.