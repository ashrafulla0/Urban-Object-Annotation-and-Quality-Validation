# Urban Object Annotation and Quality Validation

## Project Overview

This project demonstrates a basic human-in-the-loop machine learning
data annotation workflow using CVAT, Python, OpenCV, and YOLO.

An urban street image was annotated manually in CVAT. The exported
YOLO-format annotations were then read and checked with Python, and the
bounding boxes were visualized on the original image.

## Objectives

-   Create image annotations for common urban objects.
-   Export annotations from CVAT in YOLO format.
-   Read and validate annotation data using Python.
-   Visualize human-created bounding boxes.
-   Explore pretrained YOLO object detection.

## Tools and Technologies

-   **CVAT** --- manual image annotation and dataset export.
-   **Python** --- annotation loading and validation.
-   **OpenCV** --- image reading and bounding-box drawing.
-   **Matplotlib** --- displaying the annotated image.
-   **PyYAML** --- reading the dataset configuration.
-   **YOLO** --- pretrained object-detection exploration.

## Annotated Object Categories

The image was annotated with four categories:

-   Robot
-   Car
-   Bus
-   Person

## Workflow

1.  Prepared an urban street image containing the target objects.
2.  Uploaded the image to CVAT.
3.  Created labels and manually drew bounding boxes around the objects.
4.  Exported the annotations in YOLO format.
5.  Loaded the exported labels and class configuration in Python.
6.  Checked class IDs, normalized coordinates, positive box dimensions,
    and image-boundary limits.
7.  Drew the validated bounding boxes on the original image.
8.  Ran a separate pretrained YOLO detection experiment.

## Annotation Quality Check

The Python validation script checks:

-   Whether each class ID exists in the dataset class list.
-   Whether normalized center coordinates are within the range 0 to 1.
-   Whether bounding-box width and height are positive and within the
    normalized range.
-   Whether each bounding box stays within the image boundaries.

### Results from this image

  Metric                        Result
  --------------------------- --------
  Total annotations checked          4
  Valid annotations                  4
  Invalid annotations                0

These results confirm that the four annotations passed the implemented
structural and coordinate checks. They do not measure whether each box
perfectly matches the object or establish model accuracy.

## YOLO Annotation Format

Each annotation line uses this format:

`class_id center_x center_y width height`

The bounding-box values are normalized relative to the image dimensions.

## Repository Contents

A suggested repository structure is:

``` text
urban-object-annotation-quality-check/
├── README.md
├── annotation_quality_check.py
├── requirements.txt
└── dataset/
    ├── data.yaml
    ├── train.txt
    ├── images/
    │   └── train/
    │       └── urban_scene.png
    └── labels/
        └── train/
            └── urban_scene.txt
```

Keep the actual exported filenames and folder structure from your CVAT
dataset when arranging the repository. Update the paths in the Python
script to match your folders.

## Installation

Install the required Python packages:

``` bash
pip install opencv-python matplotlib pyyaml
```

## Run the Project

1.  Clone or download this repository.
2.  Extract the dataset if it is stored as an archive.
3.  Update the dataset, annotation, and image paths in
    `annotation_quality_check.py`.
4.  Run the script:

``` bash
python annotation_quality_check.py
```

The script prints the annotation validation counts and displays the
original image with the validated bounding boxes.

## Key Learnings

-   Manual image annotation using CVAT.
-   Exporting and understanding YOLO-format datasets.
-   Reading annotation files using Python.
-   Validating class IDs and bounding-box coordinates.
-   Visualizing annotations using OpenCV and Matplotlib.
-   Understanding how human annotations can support machine-learning
    data workflows.

## Project Scope and Limitations

This is a small portfolio demonstration using one image and four
annotations. The quality checks validate annotation structure and
coordinate boundaries; they do not assess semantic correctness,
inter-annotator agreement, or model performance.

The pretrained YOLO experiment was separate from the CVAT annotation
validation. The project does not claim that a model was trained on this
dataset.
