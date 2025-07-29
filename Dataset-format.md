# Generate image patches of size 20x20

1. Do not recompress (use PNG file format)
2. Randomly sample K regions from each full-size image

# Create JSON metadata file
JSON array  of elements
{"unique_sampel_id": unique string for a pair,
"clean_image": file_namename,
"distorted_image": file_name,
"score": number [0..1], 1 is different,
"metadata":{  #preserve all original methadata
  "region": coordinates,
  "method": new_ref,
  src_image":fuziki,
    
}}

# Fusing patches
1. Input: 2 patches from the clean and target
2. Select 12x12 center from clean and paste into target(see PPT)
3. Possible paste mode: copy, blend with alpha x*a+y(1-a)

#Evaluate and filter
1. Make a histogram of PSNR values of the center
2. If too many infinite values, might need to filter if the difference is zero


#Task Description
1. Code to create pairs (with patse3 12x12 center to clean patch 20x20)
2. Save PNG files of pairs and cerate metadata json in standard format (put all dataset-specific info under metadata key)
3. Produce histogram of PSNR , check if there is real difference between distorted and clean patches after 12x12 trick






