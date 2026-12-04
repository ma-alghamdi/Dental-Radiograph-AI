# Dental Radiograph Detection Using YOLO26

## Overview

This project develops a deep learning-based object detection system for identifying and localising dental abnormalities in panoramic radiographs using YOLO26. The pipeline integrates multiple dental imaging datasets into a unified detection framework, covering data preprocessing, annotation conversion, dataset splitting, augmentation, model training, fine-tuning and performance evaluation.

## Target Dental Conditions

| Class ID | Dental condition |
|---|---|
| 0 | Periapical Lesions |
| 1 | Dental Caries |
| 2 | Impacted Teeth |
| 3 | Periodontitis |

## Datasets

- [Panoramic Radiographs with Periapical Lesions — Mendeley Data](https://data.mendeley.com/datasets/kx52tk2ddj/3)
- [Dental Segmentation Dataset — Google Drive](https://drive.google.com/drive/folders/1FyfEligbx_8qczeaX1vHViGvOhcu-HZ4?usp=share_link)

The datasets are automatically downloaded, extracted and organised within the project directory.

## Methodology

### 1. Data Preprocessing

- Image and annotation matching.
- Image format standardisation.
- XML annotation conversion into YOLO bounding boxes.
- Segmentation mask conversion into bounding boxes using connected component analysis.
- Class label standardisation.
- Duplicate image removal.
- Annotation validation.
- Integration of the four dental conditions.

### 2. Dataset Splitting

- Initial training and testing split of approximately 80:20.
- Separate validation subset derived from the training data.
- Grouping original images and their augmented versions to minimise data leakage.
- Training-time data augmentation.
- Evaluation on a held-out test dataset.

### 3. Model Architecture

The project employs YOLO26s, a deep learning-based object detection model, to simultaneously identify and localise dental abnormalities.

### 4. Training Configuration

| Parameter | Configuration |
|---|---|
| Model | YOLO26s |
| Pretrained weights | `yolo26s.pt` |
| Image size | 800 × 800 |
| Batch size | 4 |
| Training epochs | 100 |
| Fine-tuning epochs | 50 |
| Optimiser | AdamW |
| Initial learning rate | 0.001 |
| Fine-tuning learning rate | 0.0002 |
| Weight decay | 0.001 |
| Learning rate scheduling | Cosine annealing |
| Early stopping | Disabled |
| Dataset splitting seed | 42 |
| Hardware acceleration | CUDA, Apple MPS or CPU |

### 5. Performance Evaluation

- Precision
- Recall
- F1-score calculated from aggregate precision and recall
- mAP@0.50
- mAP@0.50:0.95
- Per-class average precision
- Confusion matrix

## Visualisations

- Original radiographs and corresponding annotations.
- Segmentation mask overlays.
- Bounding box visualisations.
- Dataset distribution analysis.
- Training and validation loss curves.
- Validation performance curves.
- Confusion matrix.
- Per-class average precision.
- Sample dental abnormality predictions.

## Requirements

Python, Jupyter Notebook, PyTorch, Ultralytics, NumPy, Pandas, Matplotlib, SciPy, Scikit-learn, Pillow, OpenCV, PyYAML, tqdm and gdown.

### Installation

```bash
pip install jupyter torch torchvision ultralytics numpy pandas matplotlib scipy scikit-learn pillow opencv-python pyyaml tqdm gdown
```

## Project Structure

```text
Dental Radiograph Detection/
├── senior project code(20261204-192410).ipynb
├── README.md
├── .gitignore
├── segmentation/
├── Panoramic radiographs with periapical lesions Dataset/
├── dataset preprocessed/
│   └── detection/
└── result/
```

The YOLO working dataset and model checkpoints are stored separately in `~/.cache/dental yolo/`.

## Usage

1. Clone or download the repository.
2. Install the required dependencies.
3. Launch Jupyter Notebook from the project directory.
4. Open the project notebook.
5. Execute the cells sequentially.
6. Review the generated predictions, evaluation metrics and visualisations.

## Storage Management

- Automatic device selection.
- Apple MPS memory management.
- Intermediate checkpoint management.
- Removal of unnecessary cached files.
- Exclusion of large datasets and model weights from Git tracking.

**Important:** The preprocessing pipeline deletes the raw datasets after successful conversion and validation. Retain a separate backup if the original datasets are required.

## Reproducibility

The dataset splitting process uses a fixed random seed. However, initial model training uses a time-dependent seed, meaning that training results may vary between executions.

## Limitations

The system is intended for research and educational purposes. Further external validation and clinical assessment are required before its application in clinical environments.

## Future Work

- External validation using independent dental radiograph datasets.
- Explainable artificial intelligence for dental abnormality detection.
- Model generalisability assessment.
- Clinical validation.
- Integration into computer-assisted dental diagnostic systems.

## Disclaimer

This project is an academic research prototype and is not intended to replace professional dental diagnosis or clinical judgement.
