[README.md](https://github.com/user-attachments/files/35085023/README.md)
[README-2.md](https://github.com/user-attachments/files/35085090/README-2.md)
# Dental Radiograph Detection

Four-class object detection in dental radiographs using YOLO.

## Classes

| ID | Condition |
|---|---|
| 0 | Periapical Lesions |
| 1 | Dental caries |
| 2 | Impacted teeth |
| 3 | Periodontitis |

## Notebook

`senior project.ipynb` contains the whole pipeline in one file: preprocessing, annotation conversion, splitting, cleanup, augmentation preview, YOLO training and evaluation.

The notebook loads one teal theme in the cell after the imports, taken from the application GUI: primary `#0F766E`, dark `#134E4A`, mint `#14B8A6`, light `#DFF3EF` and white `#FFFFFF`. Segmentation overlays, bounding boxes, class labels, plots and progress bars all use this palette.

## Project workflow

1. **Periapical lesions:** Match each original image to its XML annotation, clamp and validate boxes, save the image as PNG and write the XML and YOLO label.
2. **Segmentation-derived classes:** Convert the Dental caries, Impacted teeth and Periodontitis masks into bounding boxes (connected components of at least 30 pixels) and write the image, XML annotation and YOLO label. The three-stage relabelling figure (mask, mask with boxes, boxes only) is saved as `re-labelling_pipeline.png`.
3. **Splitting:** Split every category 80/20 with `random_state=42` into `train` and `test`, copy images, annotations and labels into each split and mirror the images into `classification/`. The unsplit folders are removed after the copies are checked.
4. **Verified cleanup:** Confirm every original file is present in exactly one split with identical content (XML files excluded, as their image paths were updated) before the unsplit folders are deleted.
5. **Augmentation:** Preview rotation, translation, brightness and contrast changes; training applies the YOLO settings listed below.
6. **Quality checks:** Validate images, labels and splits, and report exact duplicate images by SHA-256 within and across splits. YOLO preparation continues only when there are no validation errors and no cross-split duplicates.
7. **YOLO dataset:** Build temporary `train`, `val` and `test` folders. Validation uses 20% of the original training images (fixed seed); augmented copies stay with their original, and the validation split contains originals only. The test split is the held-out test set.
8. **Training and selection:** Train `yolo11n.pt` (640 px, batch 4, AdamW, up to 100 epochs, patience 15, lr0 0.001), fine-tune from the best weights (up to 50 epochs, patience 10, lr0 0.0001) and keep whichever run has the higher validation mAP@50–95.
9. **Evaluation:** Evaluate once on the held-out test split and display the results in the notebook.

## Augmentation settings

| Parameter | Value |
|---|---|
| `fliplr`, `flipud` | 0.0 |
| `degrees` | 5.0 |
| `translate` | 0.05 |
| `scale` | 0.10 |
| `hsv_h`, `hsv_s`, `hsv_v` | 0.015, 0.30, 0.20 |
| `mosaic` | 0.5 |
| `mixup` | 0.0 |

## Dataset organisation

Source data, relative to the project folder:

```text
Panoramic radiographs with periapical lesions Dataset/
└── Periapical Dataset/
    └── Periapical Lesions/
        ├── Original JPG Images/
        └── Image Annots/

dataset/
└── segmentation/
    ├── Dental caries/
    ├── Impacted teeth/
    └── Periodontitis/
        ├── train/{img,mask}/
        └── test/test1 … test4/{img,mask}/
```

Prepared data after preprocessing and splitting:

```text
dataset_preprocessed/
├── detection/
│   ├── Periapical Lesions/
│   ├── Dental caries/
│   ├── Impacted teeth/
│   └── Periodontitis/
│       ├── train/{Images,Annotations,Labels}/
│       └── test/{Images,Annotations,Labels}/
└── classification/
    ├── train/<category>/
    └── test/<category>/
```

Files are numbered within each category (`1.png`, `1.xml`, `1.txt`). The temporary YOLO dataset names files `<class id>_<stem>`. YOLO labels use the class IDs in the table above.

## Evaluation outputs

The held-out test split is evaluated for precision, recall, F1-score (computed from mean precision and mean recall), mAP@50, mAP@50–95 and per-class AP@50–95. The notebook also displays training and validation curves, a comparison of the baseline and fine-tuned runs, the confusion matrix, per-class average precision, and ground-truth versus predicted detections. Nothing is exported: checkpoints and the YOLO dataset live in a temporary folder that is removed when the session ends.

## Requirements

Python 3.12 (3.11 or later is required for `hashlib.file_digest`) and Jupyter Notebook or JupyterLab with `ipywidgets`, which renders the progress bars.

```bash
python -m pip install numpy pandas pillow scipy scikit-learn matplotlib pyyaml torch torchvision ultralytics tqdm ipywidgets jupyterlab
```

Training uses Apple Silicon (`mps`) when available and the CPU otherwise. `yolo11n.pt` is downloaded by Ultralytics on first use.

## Running the notebook

Launch Jupyter from the project folder, because paths are resolved from the current working directory, then run the cells in order. Completion messages are collected and printed once the progress bars have finished.

## Dataset sources

The periapical lesion radiographs and XML annotations (class 0) come from the Panoramic radiographs with periapical lesions dataset. The Dental caries, Impacted teeth and Periodontitis images and masks (classes 1–3) come from the multi-center dental panoramic radiography segmentation dataset, stored under `dataset/segmentation/`. The source datasets are not included in this repository.

### Periapical lesions (class 0)

Do, Viet (2024). "Panoramic radiographs with periapical lesions Dataset", Mendeley Data, V3. doi: [10.17632/kx52tk2ddj.3](https://doi.org/10.17632/kx52tk2ddj.3)

Dataset page: <https://data.mendeley.com/datasets/kx52tk2ddj/>

### Dental caries, impacted teeth and periodontitis (classes 1–3)

Li X, Ma X, Zhao Y, et al. A Multi-center Dental Panoramic Radiography Image Dataset for Impacted Teeth, Periodontitis, and Dental Caries: Benchmarking Segmentation and Classification Tasks. *Journal of Imaging Informatics in Medicine*, 2024, 37(2): 831–841.

Code and dataset repository: <https://github.com/qinxin99/qinxini>

Dataset download (Google Drive): <https://drive.google.com/drive/folders/1FyfEligbx_8qczeaX1vHViGvOhcu-HZ4?usp=share_link>
