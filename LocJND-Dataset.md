
# LocJND (KonJND++) – Dataset

## Introduction

The **LocJND (KonJND++)** dataset contains source (pristine) images, their associated human-perception-derived HEATmaps, and compressed variants at the "just noticeable difference" (PJND) threshold. Each HEATmap summarizes around 43 subjective ratings and 129 click-points per image, highlighting local regions most sensitive to visual compression artifacts. The dataset enables development and evaluation of models for local perceptual quality assessment.

---

## Process & Label Creation

- **Image Selection:** We used the three available "test" images, each with a reference (original), a HEATmap, and a compressed version at the human PJND threshold.
- **Crowdsourced PJND collection:** For each image, ~43 participants performed a flicker test, adjusting a slider to the compression level where distortion first became perceptible and clicking up to three points where flicker was detected.
- **HEATmap Construction:** Click-points from all users were aggregated (using Gaussian smoothing) to produce a pixel-level HEATmap encoding perceptual sensitivity.
- **Scalar Map Generation:** Each HEATmap is converted to a scalar map (640×480, 1:1 with the image) by mapping RGB to a continuous [0,1] value via the jet colormap.
- **Patch Extraction:**  
    - Each reference image is divided into overlapping or stratified 20×20 patches.  
    - The center 12×12 region in each patch is replaced by the corresponding region from the compressed version, producing a *mixed* patch.
    - The label for each patch is the scalar_map value at its center (reflecting local human perceptual significance).
- **Balanced Sampling:** Patches are sampled from across the label value spectrum, ensuring coverage of both "hotspots" (high sensitivity) and "cold" areas (low sensitivity), using binning and minimum center distance constraints.
- **Data Augmentation:** Each patch undergoes simple augmentations (horizontal/vertical flip, rotation) to increase diversity without artificial duplication.

---

## Dataset breakdown

### Number of Images

- 3 source/reference images:  
  - Test_SRC0027.png (JPEG)  
  - Test_SRC0045.png (JPEG)  
  - Test_SRC0058.png (BPG)
- Each image: 640×480 pixels.
- For each: HEATmap and PJND-level compressed version (e.g., Test_SRC0045_JPEG_048.jpg).
- Example visualization: 

<img width="320" height="240" alt="Test_SRC0045_HEAT" src="https://github.com/user-attachments/assets/8b08d67d-b686-4523-bf12-3269269cce85" />
<img width="320" height="240" alt="Test_SRC0045" src="https://github.com/user-attachments/assets/d1395728-11dd-4c75-b319-92dc8318f9d3" />

<img width="320" height="240" alt="Test_SRC0027_HEAT" src="https://github.com/user-attachments/assets/e1ef7e6c-969f-4cd8-89b9-4e963b8c8f3d" />
<img width="320" height="240" alt="Test_SRC0027" src="https://github.com/user-attachments/assets/86844de7-184e-4770-8de8-480f21039d4c" />

<img width="320" height="240" alt="Test_SRC0058_HEAT" src="https://github.com/user-attachments/assets/9865bd70-632d-48fb-9e55-c437bbc9848e" />
<img width="320" height="240" alt="Test_SRC0058" src="https://github.com/user-attachments/assets/490e1427-d983-43df-92d9-115f606b2d33" />

---

### Label Format

- Each patch has:
    - orig_path: Path to original 20×20 patch.
    - mixed_path: Path to mixed patch (center replaced).
    - center_x, center_y: Patch center in image coordinates.
    - label: Scalar value [0–1] from the scalar map at center.
    - bin: Discrete bin index (by label).
    - aug_type: Augmentation applied (none, flip_h, flip_v, rot90, rot180, rot270).

Example (metadata.csv):

| image_id | patch_id | orig_path                | mixed_path                   | center_x | center_y | label | bin | aug_type |
|----------|----------|-------------------------|------------------------------|----------|----------|-------|-----|----------|
| 0045     | 0001     | orig_patches/0045_0001.png | mixed_patches/0045_0001_none.png | 220      | 156      | 0.75  | 5   | none     |
| 0045     | 0001     | orig_patches/0045_0001.png | mixed_patches/0045_0001_flip_h.png | 220      | 156      | 0.75  | 5   | flip_h   |

---

## Dataset Organization

- dataset/orig_patches/ - 20×20 original patches  
- dataset/mixed_patches/ - 20×20 mixed patches (with compressed center)  
- dataset/metadata.csv - Patch metadata and labels table

---

## Download

Download the complete dataset (patch images and CSV) from SharePoint:  
[Download LocJND Dataset (SharePoint)](https://hitacil-my.sharepoint.com/:f:/g/personal/alexanderap_hit_ac_il/Eryeb3WmoBJOuX8bfbRkAa4B-1PHRPBDgBEQf9nRizaXNQ?e=PDBQU1)

Includes:
- orig_patches/
- mixed_patches/
- metadata.csv
- Example scalar maps/heatmaps

---

## References & Further Reading     
Chen, G., Lin, H., Wiedemann, O., Saupe, D. (2023).     
Localization of Just Noticeable Difference for Image Compression.
QoMEX 2023.
arxiv.org/abs/2306.07678

Original project and code: https://github.com/angchen-dev/LocJND
