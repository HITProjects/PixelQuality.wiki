# Introduction
The data provided by the Samsung client for Pixel Interpolation Perception Quality Prediction task.
Contains 2 main folders:
   
* Images: the 3 sources for patches and Bad Pixel (BP) maps - Fuziki, Res40 and TE42.
* crops: the patches taken from source images and the BP maps used on the patches. Refer to in-file JSON for details.

Crop quality is graded with color and numerical score:
* Bad: Red / 0
* Moderate: Yellow / 0.5
* Good: Green / 1


# Process
?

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
   * 8044 PNG file: File name is it's crop_id; each file is a 12x12 crop of an image; patches are rank

   Crops are not arranged or grouped. Correlating crops is done programmatically by metadata.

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