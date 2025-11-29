# Crop-Weed-Segmentation-using-U-Net-on-the-CWFID-Precision-Agriculture-Dataset

This repository contains a full implementation of a **U-Net–based segmentation model** for plant and vegetation analysis using the **Crop/Weed Field Image Dataset (CWFID)**. The work is based on and inspired by the paper:

**“A Crop/Weed Field Image Dataset for the Evaluation of Computer Vision Based Precision Agriculture Tasks”**  
*Haug & Ostermann, 2014.*

The project focuses on **leaf/plant segmentation**, **vegetation extraction**, and **pixel-level analysis**—key challenges in precision agriculture and phenotyping.  
Using the CWFID dataset images (RGB + NIR) and ground-truth vegetation masks, the U-Net model is trained to distinguish vegetation from background soil, enabling downstream tasks such as:

- vegetation segmentation  
- plant/crop structure extraction  
- preprocessing for crop/weed classification  
- dataset exploration and visualization  

The repository includes:

- preprocessing scripts  
- U-Net model implementation  
- training pipeline  
- evaluation metrics  
- sample predictions  

This project was developed as the final course project for a university course.

