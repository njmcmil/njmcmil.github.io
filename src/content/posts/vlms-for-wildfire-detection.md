---
title: VLMs for Wildfire Detection
previewImage: /images/wildfire/segmentation-pipeline.webp
previewAlt: Wildfire camera images pass through a teacher model that generates smoke masks for PIDNet training.
author: Nathan McMillan
period: Spring 2026
pubDatetime: 2026-11-26T00:00:00-05:00
featured: true
projectOrder: 3
draft: false
tags:
  - project
  - Python
  - PyTorch
  - Qwen2.5-VL
  - SAM
  - PIDNet
description: >-
  This project identifies which pixels in an image contain wildfire smoke. I used a vision-language model to filter false alarms. On the evaluation set, the overlap score between predicted smoke regions and the reference labels improved by 72% relative to baseline.
timezone: America/New_York
---

A smoke segmentation model marks the pixels in an image that it predicts contain smoke. Before changing how those predictions were filtered, I reproduced a teacher-student pipeline that used SAM and PIDNet. My results for the small and medium PIDNet models were within 0.003 mean intersection over union (mIoU) of the published results. That gave me a baseline for evaluating changes.

PIDNet-S reached **0.591 mIoU** and PIDNet-M reached **0.605 mIoU** in that reproduction.

I integrated Qwen2.5-VL to filter false positives and adjusted the confidence thresholds so the pipeline could retain the teacher's labels on uncertain predictions. On the evaluation set, mIoU improved by **72% relative to baseline**. The metric measures how closely predicted regions overlap the reference labels.

## Smoke segmentation results

The panel shows the six highest-scoring examples by intersection over union. Each row pairs the original camera image with the reference smoke mask and the model’s prediction. In the first row, the model picks out a small plume along the horizon with an IoU of 0.801.

[![Six wildfire camera scenes with reference and predicted smoke regions shown side by side.](/images/wildfire/segmentation-results.webp)](/images/wildfire/segmentation-results.webp)

[View the wildfire detection project on GitHub](https://github.com/jhall27/VLM-Wildfire-Detection)
