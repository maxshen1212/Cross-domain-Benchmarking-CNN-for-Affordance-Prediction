# Cross-domain Benchmarking of CNN Architectures for Visual Affordance Prediction
Semantic segmentation benchmark on the IIT-AFF dataset comparing U-Net, SegNet, and DeepLabV3+ for visual affordance prediction.

## Overview
This project evaluates multiple semantic segmentation architectures on the IIT-AFF affordance dataset.
We compare U-Net, SegNet, and DeepLabV3+ with a shared encoder backbone under a unified training and evaluation pipeline.

Main features:
- Common data loader and preprocessing for IIT-AFF
- Training and evaluation scripts (mIoU, mDice, and pixel accuracy, etc.)
- Configurable model, backbone, and hyperparameters via a single config class
- Reproducible experiments with fixed random seeds

## Setup Guide
In order to reproduce this experiment, I recommend you use Google Colab and choose the same runtime type as I list below.

- Platform: Google Colab (12/04/2025)
- Python: 3.12.12
- GPU:  NVIDIA A100

If you want to excute this project on you own device (not recommended), here is the following rules:
1. Check you have proper NIVIDA GPU to run.
2. Check your Python version is greater than 3.12.12.
3. Check the data has been downloaded to your device.
4. Make sure you have the model-saving folder following this path (./content/models).
5. And please download all the independencies by following the requirements.txt.

**If you want to download the dataset, feel free to follow the link below.**

Data set link: https://drive.google.com/file/d/1L6HWeaYGr_9uikYDIGpqEe2MRNXdZFDW/view?usp=drive_link.

Original dataset: https://sites.google.com/site/iitaffdataset/

**The whole project will be available to access in next 3 months untill 03/01/2026.**

Project link: https://drive.google.com/drive/folders/1EO93E-KMRnmo8uph2D7slcmLtcWVQtNU?usp=sharing

## Citation
Using this in your work? Please reference me using the provided citation:

```bibtex
@misc{CDBVA2025,
  title        = {Cross-domain Benchmarking of CNN Architectures for Visual Affordance Prediction},
  author       = {Max Shen},
  year         = {2025}
}