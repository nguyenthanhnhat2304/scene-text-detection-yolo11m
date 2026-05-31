# Scene Text Detection using YOLO11m

A computer vision project that fine-tunes a pretrained **YOLO11m** object detector to localize text regions in natural images using the **ICDAR 2003** dataset.

<p align="center">
  <img src="assets/pipeline_overview.svg" alt="Scene text detection pipeline using YOLO11m" width="100%">
</p>

## Overview

Scene text detection identifies the location of text in real-world images such as product packaging, signs, and printed objects. This project converts ICDAR 2003 XML bounding-box annotations into the YOLO format and trains a one-class detector for the class `text`.

This is a **text detection** project: it locates text regions but does not transcribe their contents as OCR.

## Example Prediction

<p align="center">
  <img src="assets/inference_example.png" alt="Text-region detection result" width="58%">
</p>

## Workflow

1. Download and extract the ICDAR 2003 dataset.
2. Parse XML annotations and filter text bounding boxes.
3. Convert bounding boxes into normalized YOLO format.
4. Split the prepared dataset into training, validation, and test subsets.
5. Fine-tune pretrained YOLO11m weights.
6. Evaluate detection performance and visualize inference results.

## Saved Validation Results

The executed notebook contains the following validation result:

| Metric | Value |
| --- | ---: |
| Validation images | 43 |
| Text instances | 200 |
| Precision | **0.913** |
| Recall | **0.943** |
| mAP@50 | **0.929** |
| mAP@50:95 | **0.725** |

> These values are reported on the validation split used in the executed notebook, not on a held-out test benchmark.

## Repository Structure

```text
scene-text-detection-yolo11m/
├── assets/
│   ├── inference_example.png
│   └── pipeline_overview.svg
├── notebooks/
│   └── scene_text_detection_yolo11m.ipynb
├── results/
│   └── validation_metrics.md
├── .gitignore
├── README.md
└── requirements.txt
```

## Dataset

The project uses **ICDAR 2003**. Dataset files are not included in this repository.

The notebook includes the dataset preparation pipeline and converts XML annotations into a YOLO-compatible structure:

```text
datasets/yolo_data/
├── train/
│   ├── images/
│   └── labels/
├── val/
│   ├── images/
│   └── labels/
└── test/
    ├── images/
    └── labels/
```

## Installation

```bash
git clone https://github.com/nguyenthanhnhat2304/scene-text-detection-yolo11m.git
cd scene-text-detection-yolo11m

python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate

pip install -r requirements.txt
jupyter notebook
```

Then open:

```text
notebooks/scene_text_detection_yolo11m.ipynb
```

## Model and Technologies

- Python
- PyTorch
- Ultralytics YOLO11m
- OpenCV
- Matplotlib
- scikit-learn
- ICDAR 2003 scene-text dataset

## Limitations and Future Work

- The experiment uses a small dataset split; a larger held-out test set would give a more reliable final evaluation.
- The current system detects text regions only; an OCR recognition stage could be added for end-to-end reading.
- Further experiments could compare smaller YOLO models for deployment efficiency.

## Author

**Nguyen Thanh Nhat**  
GitHub: [nguyenthanhnhat2304](https://github.com/nguyenthanhnhat2304)
