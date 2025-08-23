# Introduction
The data provided by the Samsung client for Pixel Interpolation Perception Quality Prediction task.
Contains 2 main folders:
   
* Images: the 3 sources for patches and Bad Pixel (BP) maps - Fuziki, Res40 and TE42.
* crops: the patches taken from source images and the BP maps used on the patches. Refer to in-file JSON for details.

Crop quality is graded with color and numerical score:
* Bad: Red / 0
* Moderate: Orange / 0.5
* Good: Green / 1


# Process
For each source (Fuziki, RE40, TE42) and each case number:
1. Take the GT image.
2. Subtracted the entire BP map from it.
3. Fix the image - once with new interpolation and once with reference interpolations, resulting in @new and @ref images. 
4. Give the image to a subject, who gives each BP region a similarity rating - red, orange or green (from least to most similar).
4. Take crops - corresponding (same ROI) BP region from @new, @ref and @bp_map.


# Dataset breakdown

## Structure

```
Samsung
├── crops
│   └── ws990_with_BPmap.zip
│       └── ws990
│           ├── 4547601.png
│           ├── ...
│           └── annotations_metadata.json
└── Images
    ├── Fuziki
    │   ├── Fuziki_case1_Regular@bp_map.png
    │   ├── Fuziki_case1_Regular@gt.bmp
    │   ├── Fuziki_case1_Regular@new.bmp
    │   ├── Fuziki_case1_Regular@new_raw_bp_map.imgprops
    │   ├── Fuziki_case1_Regular@ref.bmp
    │   ├── Fuziki_case1_Regular@ref_raw_bp_map.imgprops
    │   └── ...
    ├── RES40
    │   └── ...
    └── TE42
        └── ...
```

## Images
* In "Images":
   * 108 files per sources file - Fuziki, Res40 and TE42.

      Format: BAYER10 GBRG
   * Files are grouped by name, not folders: each BP case marks a groups (e.g. "case1").
There are 18 groups of 6 files:

		1. @bp_map: BP maps from which a 12x12 BP case was sampled.
		2. @gt: Ground truth. Source image of the patch.
		3. @new: Image after new interpolation.
		4. @new_raw_bp_map: @new image metadata.
		5. @ref: Image after reference interpolation.
		6. @ref_raw_bp_map: @ref image metadata.

* In "crops":
   * 1 metadata JSON file - annotations_metadata.json.
   * 8044 PNG file: File name is it's crop_id. Most files are 20x20 crops of an image in "Images". There are 160 crop groups (640 crops) that are not 20x20.

   * Crops are not grouped by crop_id - they are correlated by metadata using image_source, bp_case and roi.

     Most correlated crops are groups of 4: new, ref, bd_map, gt. 8 outlier crops exist that don't correlate with other crops (ids: 4579906, 4579908, 4579990, 4580086, 4580282, 4580390, 4580546, 4620194).
   

## Label Format
The file annotations_metadata.json contains dictionaries of the form:
```
{
        "crop_id": 4550564,
        "image_source": "Fuziki",
        "bp_case": "12",
        "method": "gt",
        "color": "GREEN",
        "score": 1,
        "roi": [
            2903,
            606,
            20,
            20
        ],
        "IQE_workspace_number": 990
},
```
roi[0] = image column. roi[1] = image row.


## Main Dataset Page
Main page: [Project OneDrive](https://hitacil-my.sharepoint.com/personal/alexanderap_hit_ac_il/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Falexanderap%5Fhit%5Fac%5Fil%2FDocuments%2Fsamsung%2FDatasets%2FSamsung&ga=1)