# Introduction
MCL-JCI (Media Communications Lab - JND-based Coded Images) is a dataset for the study of perceived JPEG image quality, based on the Just-Noticeable Difference (JND) metric.


# Process

For a given image, 100 compressed versions of the image (Quality Factors 1 to 100) are arranged in order of ascending quality (1 --> 100).

Subjects are given 2 images and are asked to decide if they are noticeably different (ND) or unnoticeably different (UD).

JND points are found by repeatedly using a bisection search algorithm:

1. Set the first anchor image to image #100 (QF = 100) -- the 0th JND point.

2. Iterative Bisection:

   * Compare the leftmost image in range to the anchor.
   
   * If ND, move to the range [(left + anchor) / 2, anchor].

   * If UD, move to the range [left, (left + anchor) / 2].


<img width="412" height="300" alt="image" src="https://github.com/user-attachments/assets/e899dc68-0207-4fae-8776-41c99d224b4d" />


3. The process ends and the comparison image becomes the new JND point when either:
   
   (a) the comparison image is adjacent to the anchor, or
   
   (b) the comparison is different from the anchor, but [comparison + 1] isn't.
<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/65035080-da9c-4a3f-afe1-ce7ab0e76ef0" />


# Dataset breakdown

## Number of Images

## Label Format 

### labels example


## rating explained

### Understanding QF/QP Factors


## Distortion Type

## Dataset Organization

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