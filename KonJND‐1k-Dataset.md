# Introduction

The KonJND-1k dataset is a large-scale crowdsourced dataset for subjective assessment of picture-wise Just Noticeable Difference (JND) in image compression. It's designed to help analyze the boundary between visually lossless and visually lossy image compression. It comes with an excel file containing the results of the PJND(Picture-wise Just Noticeable Difference) assessments.


# Process
The subjective assessment used a flicker test protocol. Participants viewed a source (pristine) image alternating rapidly with a distorted (compressed) version. They controlled the compression level of the distorted image using a slider, typically ranging from 1 to 100.

Raters were asked to: "Adjust the slider until you can just barely perceive a difference between the original and the distorted image in at least three different regions." The slider value at this "just noticeable difference" point was recorded, representing the individual's PJND, and then saved in the Excel file's 'ratings' column.

# Dataset breakdown

## Number of Images
The dataset contains 1,008 source (reference) images. These are split: 504 images are compressed using Better Portable Graphics (BPG), each having 51 distorted versions, and the remaining 504 images are compressed using JPEG, each with 100 distorted versions. All images (source and distorted) maintain a consistent resolution of 640x480 pixels.

<img width="350" height="263" alt="SRC0004" src="https://github.com/user-attachments/assets/8fa0565e-2107-4694-8349-bfc23199890a" />
<img width="350" height="263" alt="SRC0014" src="https://github.com/user-attachments/assets/5bf1bb72-52fd-4980-a44f-43c7d7b62229" />
<img width="350" height="263" alt="SRC0356" src="https://github.com/user-attachments/assets/0fb8dc4c-9ba8-48f9-b352-9819ecd6c7b3" />

## Label Format 
The dataset provides subjective ratings. For each image, an average of 42 samples were collected from 503 crowd workers, resulting in 61,030 PJND (Picture-wise Just Noticeable Difference) samples. The labels are derived from these subjective tests and are provided in an Excel file.

### labels example

| image id | compression type | number of ratings | mean  | std  | ratings                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
|----------|------------------|-------------------|-------|------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| SRC0001  | JPEG             | 42                | 30.79 | 16.81 | [6, 10, 10, 12, 13, 14, 15, 16, 17, 17, 18, 18, 19, 21, 21, 22, 22, 23, 24, 24, 27, 29, 29, 31, 32, 32, 33, 34, 35, 37, 39, 39, 40, 45, 45, 47, 52, 57, 57, 61, 75, 75]                                                                                                                                                                                                                                                                                          |
| SRC1008  | BPG              | 44               | 28 | 5.16 | [8, 10, 23, 24, 25, 25, 26, 26, 26, 26, 26, 26, 26, 27, 27, 27, 27, 27, 28, 28, 28, 28, 28, 29, 29, 29, 29, 29, 30, 30, 30, 30, 31, 31, 31, 31, 32, 32, 33, 33, 34, 35, 35, 37]                                                                                                                                                                                                                                                                                           |


## rating explained

A list or array of the individual raw subjective ratings provided by each crowd worker. These values (ranging from 1 to 100 on the slider) directly correspond to the Quality Factor (QF) for JPEG or the Quantization Parameter (QP) for BPG at which an observer perceived a difference from the original. These QF/QP factors are provided as metadata within the 'ratings' column of the Excel file. To find them, simply access the values listed in that column for each image.

### Understanding QF/QP Factors
The slider values, which are recorded as scores, represent the point where a difference becomes just noticeable. For both JPEG and BPG compression within this dataset, a slider value of 1 signifies the highest visual quality (least distortion), while higher values indicate progressively more noticeable distortion.

For JPEG compression, the slider value corresponds to a Quality Factor (QF). These QF values range from 1 (highest quality, visually lossless) up to 100 (lowest quality, most compression artifacts). This means a QF of 1 in this dataset is nearly pristine, and a QF of 100 is highly compressed.

For BPG (Better Portable Graphics) compression, the slider value corresponds to a Quantization Parameter (QP). These QP values range from 1 (highest quality, visually lossless) up to 51 (lowest quality, most compression artifacts). Similar to JPEG in this dataset, a QP of 1 represents the least distorted BPG image.

## Distortion Type
The primary distortion types in KonJND-1k are those introduced by JPEG and Better Portable Graphics (BPG) compression algorithms. The dataset aims to capture the "just noticeable difference" as compression increases.

<img width="400" height="300" alt="SRC0183" src="https://github.com/user-attachments/assets/4244167d-913d-4e27-bb27-8f9171035cf1" />
<img width="400" height="300" alt="SRC0183_JPEG_050" src="https://github.com/user-attachments/assets/6af6b9ce-e91a-4e53-94e7-c5c7d6f1070c" />
<img width="400" height="300" alt="SRC0183_JPEG_072" src="https://github.com/user-attachments/assets/33e491d8-f524-42b8-b2c5-3261928c6922" />
<img width="400" height="300" alt="SRC0183_JPEG_093" src="https://github.com/user-attachments/assets/6f44b81b-c950-4c2e-a6ce-d59a119fff04" />

## Dataset Organization
The dataset typically consists of the original images and their compressed versions, along with the corresponding subjective rating data (QF/QP values and crowdworker responses). The source images are original, "clean" images.

## Main Dataset Page
[http://database.mmsp-kn.de/konjnd-1k-database.html](http://database.mmsp-kn.de/konjnd-1k-database.html)

## Associated Paper (recommended citation)

Lin, H., Chen, G., Jenadeleh, M., Hosu, V., Reips, U.-D., Hamzaoui, R., & Saupe, D. (2022). Large-scale crowdsourced subjective assessment of picturewise just noticeable difference. IEEE Transactions on Circuits and Systems for Video Technology, 32(9), 5859-5873. doi:10.1109/TCSVT.2022.3163860