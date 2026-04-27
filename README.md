# Hair-Segmentation-Pytorch-Unet-Resnet

## Overview
- This project implements a **deep learning model for hair segmentation**.
- The goal is to classify each pixel in an image as **hair or background**.
- Applications include:
  - Virtual hairstyling
  - Augmented reality filters
  - Image editing and analysis


## Dataset
- Consists of:
  - Input images: 2000
  - Corresponding binary segmentation masks: 2000
- Preprocessing steps:
  - Image resizing (256x256)
  - Normalization
  - Mask binarization (hair vs background)


## Data Augmentation
- Apply **data augmentation**:
  - Flipping horizontally
  - Angled at 20 degrees
  - Brightness and contrast adjustments


## Model
- Uses a **convolutional neural network (CNN)** for segmentation
- Architecture: **U-Net and Resnet34**
- Key components:
  - Encoder for feature extraction
  - Decoder for pixel-wise prediction

### Training Setup
- Loss Function:
  - Binary Cross Entropy (BCE) / Dice Loss / Combination
- Optimizer:
  - Adam
- Evaluation Metric:
  - Dice Score


## Training Details
- Number of epochs: 33
- Model trained on GPU


## Results

### Validation Dice Score
- Improves rapidly in early epochs
- Stabilizes around **0.79 – 0.80**

**Observations:**
- Fast initial learning
- Gradual convergence
- Small fluctuations (normal behavior)


### Loss Curves

#### Training Loss
- Decreases steadily:
  - From ~0.40 → ~0.13
- Indicates strong learning capability

#### Validation Loss
- Drops initially:
  - From ~0.31 → ~0.17
- Then stabilizes with slight oscillations

**Insight:**
- Small gap between training and validation loss
- Suggests **mild overfitting**, but overall good generalization


## Performance Summary

- **Final Dice Score:** 0.80128  
- **Training Loss:** ~0.13  
- **Validation Loss:** ~0.17–0.18
- **Testing Score on Leaderboard:** 0.81363


## Interpretation
- Model achieves **good segmentation performance**
- Predictions are consistent and reliable
- Slight overfitting is present but not significant


## Future Work
- Improve boundary precision of segmentation
