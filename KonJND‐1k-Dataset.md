# Introduction

The KonJND-1k dataset is a large-scale crowdsourced dataset for subjective assessment of picture-wise Just Noticeable Difference (JND) in image compression. It's designed to help analyze the boundary between visually lossless and visually lossy image compression.

# Here's a breakdown of the dataset:

## Number of Images: 
The dataset contains 1,008 source (reference) images. Additionally, it includes distorted versions of these images compressed with various quality settings. All images are 640x480.

<img width="350" height="263" alt="SRC0004" src="https://github.com/user-attachments/assets/8fa0565e-2107-4694-8349-bfc23199890a" />
<img width="350" height="263" alt="SRC0014" src="https://github.com/user-attachments/assets/5bf1bb72-52fd-4980-a44f-43c7d7b62229" />
<img width="350" height="263" alt="SRC0356" src="https://github.com/user-attachments/assets/0fb8dc4c-9ba8-48f9-b352-9819ecd6c7b3" />

## Label Format: 
The dataset provides subjective ratings. For each image, an average of 42 samples were collected from 503 crowd workers, resulting in 61,030 PJND (Picture-wise Just Noticeable Difference) samples. The labels are derived from these subjective tests and are provided in an Excel file.

### labels example:

| image id | compression type | number of ratings | mean  | std  | ratings                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
|----------|------------------|-------------------|-------|------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| SRC0001  | JPEG             | 42                | 30.79 | 16.81 | [6, 10, 10, 12, 13, 14, 15, 16, 17, 17, 18, 18, 19, 21, 21, 22, 22, 23, 24, 24, 27, 29, 29, 31, 32, 32, 33, 34, 35, 37, 39, 39, 40, 45, 45, 47, 52, 57, 57, 61, 75, 75]                                                                                                                                                                                                                                                                                          |
| SRC1008  | BPG              | 44               | 28 | 5.16 | [8, 10, 23, 24, 25, 25, 26, 26, 26, 26, 26, 26, 26, 27, 27, 27, 27, 27, 28, 28, 28, 28, 28, 29, 29, 29, 29, 29, 30, 30, 30, 30, 31, 31, 31, 31, 32, 32, 33, 33, 34, 35, 35, 37]                                                                                                                                                                                                                                                                                           |

## Distortion Type: 
The primary distortion types in KonJND-1k are those introduced by JPEG and Better Portable Graphics (BPG) compression algorithms. The dataset aims to capture the "just noticeable difference" as compression increases.

<img width="400" height="300" alt="SRC0183" src="https://github.com/user-attachments/assets/4244167d-913d-4e27-bb27-8f9171035cf1" />
<img width="400" height="300" alt="SRC0183_JPEG_050" src="https://github.com/user-attachments/assets/6af6b9ce-e91a-4e53-94e7-c5c7d6f1070c" />
<img width="400" height="300" alt="SRC0183_JPEG_072" src="https://github.com/user-attachments/assets/33e491d8-f524-42b8-b2c5-3261928c6922" />
<img width="400" height="300" alt="SRC0183_JPEG_093" src="https://github.com/user-attachments/assets/6f44b81b-c950-4c2e-a6ce-d59a119fff04" />

## Dataset Organization: 
The dataset typically consists of the original images and their compressed versions, along with the corresponding subjective rating data (QF/QP values and crowdworker responses). The source images are original, "clean" images.

## Main Dataset Page: 
[http://database.mmsp-kn.de/konjnd-1k-database.html](https://www.google.com/search?q=http://database.mmsp-kn.de/konjnd-1k-database.html)

## Associated Paper (recommended citation):

Lin, H., Chen, G., Jenadeleh, M., Hosu, V., Reips, U.-D., Hamzaoui, R., & Saupe, D. (2022). Large-scale crowdsourced subjective assessment of picturewise just noticeable difference. IEEE Transactions on Circuits and Systems for Video Technology, 32(9), 5859-5873. doi:10.1109/TCSVT.2022.3163860