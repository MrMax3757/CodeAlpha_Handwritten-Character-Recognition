# Handwritten Character Recognition

This folder contains **Task 3** for the CodeAlpha ML internship: recognizing handwritten digits/characters from image data.

## Task Goal

- Build an image classification pipeline for handwritten symbols.
- Use deep learning (CNN-based model) for feature learning and prediction.
- Evaluate classification performance with standard metrics.

## What This Notebook Covers

`CodeAlpha_HandwrittenRecognition.ipynb` includes:

- loading and preparing handwritten image datasets,
- visualization and normalization of input images,
- CNN model definition and training with TensorFlow/Keras,
- evaluation using accuracy, classification report, and confusion matrix,
- result plotting for performance inspection.

## Dataset Source

- EMNIST-style handwritten character data is loaded through TensorFlow datasets in the notebook workflow.
- The pipeline is designed for handwritten symbol classification and can be extended to broader OCR tasks.

## Requirements

Install dependencies from this folder:

```bash
pip install -r requirements.txt
```

## Run Instructions

1. Open a terminal in `CodeAlpha_Handwritten-Character-Recognition`.
2. (Recommended) create and activate a virtual environment.
3. Install dependencies using `pip install -r requirements.txt`.
4. Launch Jupyter with `jupyter notebook`.
5. Open `CodeAlpha_HandwrittenRecognition.ipynb` and run all cells in order.

## Expected Outputs

- Trained CNN model metrics and plots.
- Confusion matrix and per-class performance report.
- Notebook outputs for predicted classes on sample images.
