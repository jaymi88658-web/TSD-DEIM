# TSD-DEIM

Official implementation of TSD-DEIM for industrial surface defect detection.

## Dataset preparation

**[Download the split lists and preprocessing scripts](TSD-DEIM-datasets.zip)**

Extract the archive and open its `TSD-DEIM` directory before running the commands below. The archive contains only text files and Python scripts.

SHA-256 `5e07bf9fd86bedc5716d40ffdb00965cb1b5946e1f820829e9e1793420ec4e6a`


This release covers the dataset splits and preprocessing for GC10-DET, DeepPCB and NEU-DET. The lists identify every image used in each split. The scripts rebuild detection annotations from the original datasets and check the results against reference hashes. Obtain images and labels from the dataset authors under their respective terms.

| Dataset | Train images / boxes | Validation images / boxes | Test images / boxes | Total images / boxes |
| --- | ---: | ---: | ---: | ---: |
| GC10-DET | 1,770 / 2,773 | 135 / 213 | 375 / 555 | 2,280 / 3,541 |
| DeepPCB | 900 / 6,085 | 100 / 788 | 500 / 3,140 | 1,500 / 10,013 |
| NEU-DET | 1,440 / 3,347 | 180 / 438 | 180 / 404 | 1,800 / 4,189 |

### 1. Obtain the source files

- [GC10-DET](https://github.com/lvxiaoming2019/GC10-DET-Metallic-Surface-Defect-Datasets) by Lv et al. Use the JPEG images and XML annotations. Archives can differ. The manifest identifies the files used here by hash.
- [DeepPCB](https://github.com/tangsanli5201/DeepPCB) by Tang et al. Keep PCBData and its two original split lists. The authors restrict use to research.
- [NEU-DET](https://faculty.neu.edu.cn/songkechen/zh_CN/zhym/263269/) by Song and Yan. Choose the NEU-DET download with XML annotations.

Cite the dataset authors when using their work. Extract files locally and preserve the original bytes, including line endings. The expected layout is shown below.

    data/raw/
    ├── GC10/
    │   ├── images/<class>/*.jpg
    │   └── label/*.xml
    ├── DeepPCB-master/
    │   └── PCBData/
    │       ├── trainval.txt
    │       ├── test.txt
    │       └── group.../
    └── NEU-DET/
        ├── IMAGES/
        └── ANNOTATIONS/

### 2. Rebuild and verify

Use Python 3.12. The reference environment used CPython 3.12.16 and Pillow 13.0.0. Run the following commands from the directory containing this README. No GPU is needed.

    python3 -m pip install -r requirements-data.txt
    python3 tools/prepare_datasets.py --source data/raw --output data/processed

Append `--dataset GC10-DET`, `--dataset DeepPCB` or `--dataset NEU-DET` to prepare a single dataset. Each split prints PASS when all checks succeed. The command refuses to replace an existing dataset directory.

If the GC10 archive has a different folder structure, use the following commands instead for GC10 alone. The first command finds the 2,280 JPEG and 2,280 XML files by SHA-256 and copies them into a new folder. Omit `--stage data/matched` to check availability without copying. A missing or modified file stops staging.

    python3 tools/locate_gc10.py /path/to/extracted/collection --stage data/matched
    python3 tools/prepare_datasets.py --dataset GC10-DET --source data/matched --output data/processed

To verify existing outputs without writing, run the following command. Add `--source data/raw` to check the input files too.

    python3 tools/prepare_datasets.py --output data/processed --verify-only

### 3. Use the outputs

Each output directory contains `images/<split>/` and `<split>/annotations/data.json`. GC10 also contains `labels/<split>/` with the six-decimal YOLO labels. Use `remap_mscoco_category: False` with the category IDs below.

| Directory | Categories | Image IDs start at | Annotation IDs start at |
| --- | --- | ---: | ---: |
| GC10_Pure | 0–9 | 0 | 0 |
| DeepPCB_COCO | 0–5 | 1 | 1 |
| NEU-DET_COCO | 0–5 | 1 | 1 |

IDs are local to each split. GC10 preserves the historical numbering for exact reproduction. COCOeval uses 0 for an unmatched detection, so assigning strictly positive annotation IDs for a separate evaluation can change the metrics. Keep that evaluation distinct from the historical run.

### Reference files

| File | Contents |
| --- | --- |
| train.txt, val.txt, test.txt | One filename per line in COCO image ID order. Preserve leading zeros and line order. |
| manifest.csv | Split, image ID, original paths relative to the source root, dimensions, box count, grouping field and SHA-256 digests. GC10 includes a digest for each YOLO label file. |
| classes.csv | Category IDs and names in output order. |
| checksums.csv | Expected image and box counts and SHA-256 of each COCO JSON. |
| GC10-DET/group_order.txt | Group keys in their original order before shuffling. |

### Split protocols

**GC10-DET.** Our source copy contained 2,306 JPEG files. We matched files to XML by stem and retained 2,280 images. Of 3,542 XML objects, one had the unmapped label `d`. The remaining 3,541 boxes cover ten classes. Both `10_yaozhe` and `10_yaozhed` map to class 9. The conversion clips the source boxes to the image bounds and rounds normalized YOLO coordinates to six decimal places before converting to COCO.

The grouping key is the first underscore-delimited numeric field longer than three digits in the XML filename, including the extension in the final field. If no field qualifies, the key is the filename stem. The preprocessing script shuffled 532 keys with seed 42 and assigned 372, 53 and 107 groups to training, validation and testing. The converter checks these assignments and uses the saved order of images within each split. The test annotation file matches the historical evaluation digest. The train and validation digests refer to the reconstructed JSON files.

**DeepPCB.** Keep the inspected image from each pair and exclude clean templates. The suffix `_test.jpg` denotes the inspected image in every split. Keep the official 500-image test set. From the 1,000-image development pool, select 100 validation images with seed 0 while balancing box counts, class presence and source-directory proportions. Seven of the eleven directories occur in all three splits. This image-level protocol does not establish physical board independence. Convert source classes 1–6 to 0–5.

**NEU-DET.** Sort XML files by name, group images by filename prefix and shuffle within each of the six groups using seed 0. Assign 240 images per group to training, 30 to validation and 30 to testing. Shuffle each split. Retain valid boxes, including those marked difficult. The lists preserve the original experimental assignments.

All seeds here concern dataset partitioning. Training seeds are separate.
