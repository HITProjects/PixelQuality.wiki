# Introduction
MCL-JCI (Media Communications Lab - JND-based Coded Images) is a dataset for the study of perceived JPEG image quality, based on the Just-Noticeable Difference (JND) metric.


# Process

For a given image, 100 compressed versions of the image (Quality Factors 1 to 100) are arranged in order of ascending quality (1 --> 100).

Subjects are given 2 images and are asked to decide if they are noticeably different (ND) or unnoticeably different (UD).

JND points are found by repeatedly using a bisection search algorithm:

1. Set the first anchor image to image #100 (QF = 100) -- the 0th JND point.

2. Iterative Bisection:

   * Compare the leftmost image in range to the anchor.
   
   * If ND, move to the range $\left[ \frac{\text{left} + \text{anchor}}{2},\ \text{anchor} \right]$.

   * If UD, move to the range $\left[ \text{left},\ \frac{\text{left} + \text{anchor}}{2} \right]$.


<img width="412" height="300" alt="image" src="https://github.com/user-attachments/assets/e899dc68-0207-4fae-8776-41c99d224b4d" />


3. The process ends and the comparison image becomes the new JND point when either:
   
   (a) the comparison image is adjacent to the anchor, or
   
   (b) the comparison is different from the anchor, but [comparison + 1] isn't.
<img width="320" height="356" alt="image" src="https://github.com/user-attachments/assets/3092b5d4-923b-425e-bf52-4e5b506646a9" />


# Dataset breakdown

## Structure

```
MCL-JCI
├── readme
├── readme.txt
├── SQF_plot
│   ├── image_1_SQF.PNG
│   ├── ...
│   └── image_50_SQF.PNG
├── SQF_data
│   ├── Image_1_l_h.txt
│   ├── ...
│   └── Image_50_l_h.txt
├── JND_samples
│   ├── JND_image_01.txt
│   ├── ...
│   └── JND_image_50.txt
├── source_images
│   └── [BMP]
│       ├── ImageJND_SRC01.BMP
│       ├── ...
│       └── ImageJND_SRC50.BMP
└── distorted_image
    ├── ImageJND_SRC01
    │   ├── ImageJND_SRC01_001.JPG
    │   ├── ...
    │   └── ImageJND_SRC01_100.JPG
    ├── ...
    └── ImageJND_SRC50
```

## Images

   * 50 source images: 
       * Format: BPM. 
       * Resolution: 1920×1080.

   * 5,000 distorted images:
       * 100 JPEG-coded versions per source image -- Quality Factor (QF) varying from 1 to 100.
       * Format: JPG
       * Resolution: 1920×1080.

Source <------> QF = 1

<img width="480" height="270" alt="ImageJND_SRC07" src="https://github.com/user-attachments/assets/88a2ab03-a69f-4f1b-8304-41b2e53b3eaa" />
<img width="480" height="270" alt="ImageJND_SRC07_001" src="https://github.com/user-attachments/assets/2d7b8328-8c5d-400f-828b-d08db876a031" />

<img width="480" height="270" alt="ImageJND_SRC13" src="https://github.com/user-attachments/assets/39bd6d8c-b871-480e-922d-a622e8b1c2ea" />
<img width="480" height="270" alt="ImageJND_SRC13_001" src="https://github.com/user-attachments/assets/88fd9ce2-6f0e-4efc-a052-7fad7915bc47" />

<img width="480" height="270" alt="ImageJND_SRC44" src="https://github.com/user-attachments/assets/1fc3e279-372f-4996-92c4-10fcb3693cdf" />
<img width="480" height="270" alt="ImageJND_SRC44_001" src="https://github.com/user-attachments/assets/52c7b6d7-2bdc-44f1-9c81-3d213c0d9060" />

## Label Format
   * JND_samples: 50 files. Per source image: 1 file with 30 entries, one per test subject. 
JNDs are in descending order.
```
JND_samples
├── JND_image_01.txt
│   ├── ImageJND_SRC<IMG NUM: XX> [JND #1, JND #2, ...]
│   └── ...
├── ...
└── JND_image_50.txt
```

### labels example
First 5 lines of file `JND_image_01`
```
ImageJND_SRC01 [29, 18, 13, 11, 8]
ImageJND_SRC01 [23, 12, 10, 7]
ImageJND_SRC01 [31, 17, 11, 6]
ImageJND_SRC01 [29, 22, 13, 11, 8]
ImageJND_SRC01 [38, 16, 10, 5]
```

   * SQF_data: 50 files. Per source image: 1 file with 2 entries.
Heights are proportional to the area under the step function, left of the corresponding JND.
JNDs (marked "l" for "location", i.e. QF value) and Heights are in descending order.
```
SQF_data
├── Image_1_l_h.txt
│   ├──  JND #0, JND #1, ...
         H #0, H #1, ...
│   └── ...
├── ...
└── Image_50_l_h.txt
```

### labels example
content of file `Image_1_l_h`
```
 100  36  28  21  17  11
 1.00 0.97 0.90 0.78 0.64 0.20
```


## Main Dataset Page
Main page: [USC Media Communications Lab   –  MCL-JCI Dataset](https://mcl.usc.edu/mcl-jci-dataset/#cit)

Dataset link: [Hugging Face](https://huggingface.co/datasets/uscmcl/MCL-JCI_Dataset/tree/main)

## Associated Paper (recommended citation)

1. Detailed description of the MCL-JCI:
Lina Jin, Joe Yuchieh Lin, Sudeng Hu, Haiqiang Wang, Ping Wang, Ioannis Katsavounidis, Anne Aaron and C.-C. Jay Kuo. 
“Statistical Study on Perceived JPEG Image Quality via MCL-JCI Dataset Construction and Analysis.” Electronic Imaging (2016), the Society for Imaging Science and Technology (IS&T). 
[[PDF]](https://scispace.com/pdf/statistical-study-on-perceived-jpeg-image-quality-via-mcl-4u4ko5ugyq.pdf)

2. JND data processing (GMM-based Stair Quality Model):
Sudeng Hu, Haiqiang Wang and C.-C. Jay Kuo, “A GMM-based stair quality model for human perceived JPEG images,” IEEE International Conference on Acoustic, Speech and Signal Processing, Shanghai, China, March 20-25, 2016. [[PDF]](https://citeseerx.ist.psu.edu/document?repid=rep1&type=pdf&doi=a78638f492088f863b8430257539027d3d7cf775)

3. Overview on JND-based quality measure of coded image/video:
Joe Yuchieh Lin, Lina Jin, Sudeng Hu, Ioannis Katsavounidis, Anne Aaron and C.-C. Jay Kuo. “Experimental Design and Analysis of JND Test on Coded Image/Video.” SPIE Optical Engineering+ Applications. International Society for Optics and Photonics, 2015.
[[PDF]](https://mcl.usc.edu/wp-content/uploads/2015/11/2015_SPIE.pdf)