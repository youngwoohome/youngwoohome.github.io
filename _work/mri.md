---
title: Image Quality Transfer
project: mri
description: A UCL final-year project comparing 3D diffusion-GAN and baseline MRI reconstructions.
---

## Research question

Low-field MRI images often have a lower signal-to-noise ratio than high-field scans. For my UCL final-year project, I tested whether a 3D diffusion-GAN could recover more useful detail from low-field images.

## How I compared the models

I compared the proposed model alongside a residual U-Net and a GAN baseline. The figure shows representative reconstruction slices next to the corresponding low-field inputs and high-field reference images. The repository also includes segmentation examples for comparing how the reconstruction affects the structures visible in the scans.
