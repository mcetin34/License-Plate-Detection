# License Plate Detection with OpenCV

## Overview

A computer vision project demonstrating license plate localization and cropping using a pretrained OpenCV Haar Cascade classifier. No model training or OCR is performed.

## Workflow

1. Load a vehicle image using Matplotlib.
2. Convert the RGB image to grayscale.
3. Load `haarcascade_russian_plate_number.xml` from OpenCV.
4. Detect candidate regions using `detectMultiScale()`.
5. Draw bounding boxes and crop the detected regions using NumPy slicing.
6. Display and evaluate the results.

## Results

| Test | scaleFactor | minNeighbors | Result |
|---|---:|---:|---|
| Russian plate | 1.10 | 5 | One partially localized plate |
| Turkish plate (separate experiment) | 1.10 | 5 | No detection |
| Turkish plate (separate experiment) | 1.05 | 3 | False positive on text below the plate |

The Russian plate bounding box was `(101, 66, 465, 155)` in `(x, y, width, height)` format. Its left edge was not fully captured. The Turkish experiment is discussed in the notebook conclusion, but its code and outputs are not included in the submitted notebook.

## Getting started

```bash
pip install -r requirements.txt
```

Open `License_Plate_Detection_EN.ipynb` in Jupyter or Colab. Place your own authorized RGB JPEG test image named `car_russia.jpg` in the notebook working directory before executing. The original source photo is not distributed separately; saved notebook outputs illustrate the recorded test. A different image may produce different results. The crop-display cell assumes at least one detection; if no regions are found, skip that cell.

The pretrained XML classifier is supplied with OpenCV; no separate model download is needed.

## Limitations

- The cascade targets Russian-style license plates and may fail on other formats.
- Image quality, scale, lighting and angle affect detection.
- False positives and incomplete bounding boxes are possible.
- No benchmark dataset or overall accuracy measurement was used.
- OCR, tracking and production validation are outside the scope.

## Technologies

Python, OpenCV, NumPy, Matplotlib, Jupyter Notebook.

## Reference

[Number Plate Detection with Python](https://amanxai.com/2020/12/24/number-plate-detection-with-python/) — project inspiration; this implementation uses a different method.

## Author

Murat Çetin
