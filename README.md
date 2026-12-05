# Dental Radiograph Detection Using YOLO26

## Overview

This project develops a deep learning-based object detection system for identifying and localising dental abnormalities in panoramic radiographs using YOLO26 [3]. The pipeline integrates multiple dental imaging datasets into a unified detection framework, covering data preprocessing, annotation conversion, dataset splitting, augmentation, model training, fine-tuning and performance evaluation.

## Target Dental Conditions

| Class ID | Dental condition |
|---|---|
| 0 | Periapical Lesions |
| 1 | Dental Caries |
| 2 | Impacted Teeth |
| 3 | Periodontitis |

## Datasets

-## Datasets

- [Panoramic Radiographs with Periapical Lesions — Mendeley Data](https://data.mendeley.com/datasets/kx52tk2ddj/3) [1]
- [Multi-centre Dental Panoramic Radiography Dataset — GitHub](https://github.com/qinxin99/qinxini) [2]

For easier downloading, the specific dataset files used in this project are available through [Google Drive](https://drive.google.com/drive/folders/1MKqrtlLMaf2ypBaK3cZnQxGXtW422zRs).

This supplementary download source is provided for convenience and reproducibility. All credit remains with the original dataset authors [1, 2].

The datasets are automatically downloaded, extracted and organised within the project directory.


## Methodology

### 1. Data Preprocessing

- Image and annotation matching.
- Image format standardisation [4].
- Pascal VOC XML annotation conversion into YOLO bounding boxes [5, 6].
- Segmentation mask conversion into bounding boxes using connected component analysis [7, 8].
- Class label standardisation.
- Duplicate image removal.
- Annotation validation.
- Integration of the four dental conditions.

### 2. Dataset Splitting

- Initial training and testing split of approximately 80:20 using scikit-learn [9, 10].
- Separate validation subset derived from the training data.
- Grouping original images and their augmented versions to minimise data leakage.
- Training-time data augmentation.
- Evaluation on a held-out test dataset.

### 3. Model Architecture

The project employs YOLO26s, a deep learning-based object detection model, to simultaneously identify and localise dental abnormalities [3, 11].

### 4. Training Configuration

The training configuration follows the Ultralytics training interface [14].

| Parameter | Configuration |
|---|---|
| Model | YOLO26s |
| Pretrained weights | `yolo26s.pt` |
| Image size | 800 × 800 |
| Batch size | 4 |
| Training epochs | 100 |
| Fine-tuning epochs | 50 |
| Optimiser | AdamW [12] |
| Initial learning rate | 0.001 |
| Fine-tuning learning rate | 0.0002 |
| Weight decay | 0.001 |
| Learning rate scheduling | Cosine annealing |
| Early stopping | Disabled |
| Dataset splitting seed | 42 |
| Hardware acceleration | CUDA, Apple MPS or CPU |

### 5. Performance Evaluation

Evaluation follows the object-detection metrics described in the Ultralytics documentation [13].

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
├── senior project code.ipynb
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

1. Clone or download the [Dental-Radiograph-AI repository](https://github.com/ma-alghamdi/Dental-Radiograph-AI).
2. Install the required dependencies.
3. Launch Jupyter Notebook from the project directory.
4. Open the [project notebook](https://github.com/ma-alghamdi/Dental-Radiograph-AI/blob/main/senior%20project%20code.ipynb).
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

## Citation

If you use this project or its implementation in your research, please cite the project and the original datasets [1, 2]. The project citation below refers to an academic software repository and does not imply that the associated conference paper has been published.

```bibtex
@misc{alghamdi2026dental,
  author = {Alghamdi, Maryam and Othman, Sarah and Alsowelih, Fatimah and Alturki, Sadeem and Alshammari, Fajer},
  title  = {AI-Based Explainable Dental X-Ray System for Patient-Friendly Diagnosis},
  year   = {2026},
  howpublished = {GitHub repository},
  url    = {https://github.com/ma-alghamdi/Dental-Radiograph-AI}
}
```

## References

[1] V. Do, “Panoramic radiographs with periapical lesions Dataset,” *Mendeley Data*, version 3, 2024. [DOI: 10.17632/kx52tk2ddj.3](https://doi.org/10.17632/kx52tk2ddj.3).

[2] X. Li et al., “A Multi-center Dental Panoramic Radiography Image Dataset for Impacted Teeth, Periodontitis, and Dental Caries: Benchmarking Segmentation and Classification Tasks,” *Journal of Imaging Informatics in Medicine*, 2024. [DOI: 10.1007/s10278-024-00972-8](https://doi.org/10.1007/s10278-024-00972-8). [Dataset repository](https://github.com/qinxin99/qinxini).

[3] Ultralytics, “Ultralytics YOLO26,” *Ultralytics YOLO Documentation*. [Model documentation](https://docs.ultralytics.com/models/yolo26/).

[4] Pillow, “Image file formats: JPEG,” *Pillow Documentation*. [Documentation](https://pillow.readthedocs.io/en/stable/handbook/image-file-formats.html#jpeg).

[5] M. Everingham, L. Van Gool, C. K. I. Williams, J. Winn and A. Zisserman, “The Pascal Visual Object Classes (VOC) Challenge,” *International Journal of Computer Vision*, vol. 88, pp. 303–338, 2010. [DOI: 10.1007/s11263-009-0275-4](https://doi.org/10.1007/s11263-009-0275-4).

[6] Ultralytics, “Object Detection Datasets Overview,” *Ultralytics YOLO Documentation*. [Dataset format](https://docs.ultralytics.com/datasets/detect/).

[7] P. Virtanen et al., “SciPy 1.0: Fundamental algorithms for scientific computing in Python,” *Nature Methods*, vol. 17, pp. 261–272, 2020. [DOI: 10.1038/s41592-019-0686-2](https://doi.org/10.1038/s41592-019-0686-2).

[8] SciPy, “scipy.ndimage.label,” *SciPy Reference Guide*. [Documentation](https://docs.scipy.org/doc/scipy/reference/generated/scipy.ndimage.label.html).

[9] F. Pedregosa et al., “Scikit-learn: Machine learning in Python,” *Journal of Machine Learning Research*, vol. 12, pp. 2825–2830, 2011. [Article](https://jmlr.org/papers/v12/pedregosa11a.html).

[10] scikit-learn, “train_test_split,” *scikit-learn Documentation*. [Documentation](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.train_test_split.html).

[11] Ultralytics, *Ultralytics YOLO* [software]. [Source repository](https://github.com/ultralytics/ultralytics).

[12] I. Loshchilov and F. Hutter, “Decoupled Weight Decay Regularization,” *International Conference on Learning Representations (ICLR)*, 2019. [Paper](https://arxiv.org/abs/1711.05101).

[13] Ultralytics, “YOLO Performance Metrics,” *Ultralytics YOLO Documentation*. [Evaluation metrics](https://docs.ultralytics.com/guides/yolo-performance-metrics/).

[14] Ultralytics, “Model Training with Ultralytics YOLO,” *Ultralytics YOLO Documentation*. [Training documentation](https://docs.ultralytics.com/modes/train/).

## Disclaimer

This project is an academic research prototype and is not intended to replace professional dental diagnosis or clinical judgement.
