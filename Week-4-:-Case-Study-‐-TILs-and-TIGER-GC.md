## Reading Material and Context
This module focuses on applying computer vision to a real-world clinical problem: automating the assessment of Tumor-Infiltrating Lymphocytes (TILs) in breast cancer histology.

[TIGER Grand Challenge](https://tiger.grand-challenge.org/) – The official competition platform outlining the goal of developing computer algorithms to detect TILs in whole-slide images.

[TILs in Breast Cancer](https://www.tilsinbreastcancer.org/) – A resource by the International Immuno-Oncology Biomarker Working Group explaining the clinical significance of TILs as a prognostic factor.

[AI for Pathology (Radboudumc)](https://www.diagnijmegen.nl/projects/airat/) – Background on how Computational Pathology is transforming diagnostic workflows.

## Key Concepts Learned
**Clinical Bottlenecks:** Manual scoring of TILs by pathologists is subjective, time-consuming, and prone to inter-observer variability. AI offers a reproducible, scalable alternative.

**Semantic Segmentation:** Unlike simple classification (identifying if a cancer exists), this task requires segmentation (pixel-wise classification) to delineate the exact boundaries of immune cells within the stroma.

**U-Net Architecture:** The industry standard for biomedical segmentation. It uses an Encoder (to capture context) and a Decoder (to enable precise localization) connected by skip connections to preserve spatial details of small objects.

**Handling Class Imbalance: ** Lymphocytes occupy a tiny fraction of the total image pixels (the "Small Object Dilemma"). Standard loss functions fail here; we utilize Focal Loss (focuses on hard examples) combined with Dice Loss (optimizes overlap) to solve this.

**Stain Invariance:** Histopathology slides vary significantly in color due to lab protocols. Heavy data augmentation (RGB Shift, Color Jitter) is essential to force the model to learn morphology rather than color intensity.

## Assignment
### 1: Technical Report Generation
A comprehensive 3-5 page technical report covering:

_The Problem:_ Limitations of manual pathology and the need for precision medicine in Triple-Negative Breast Cancer.

_The Approach:_ Utilizing a U-Net with an EfficientNet-B0 backbone.

_**Dataset Analysis:**_ Exploration of the Roboflow WSI ROI dataset, noting challenges like confluent clusters and stain heterogeneity.

_**Results:**_ Achieving a Validation IoU of ~0.48, demonstrating effective localization of lymphocyte clusters.

### 2: Deep Learning Pipeline (Python/PyTorch)
Implemented an end-to-end training and inference pipeline in a Jupyter Notebook:

**Custom Dataset Class:** Built a SegmentationDataset to load images and binary masks.

**Augmentation Pipeline:** Implemented Albumentations for geometric (flips/rotations) and chromatic (stain variation) resilience.

**Model Training:** Trained a U-Net model using PyTorch with a composite loss function (DiceLoss + FocalLoss) and Cosine Annealing scheduler.

**_TIGER Score Logic:_** Developed a post-processing function to calculate the "TIL Density" score (ratio of lymphocyte area to tissue area) and visualize predictions with green mask overlays.