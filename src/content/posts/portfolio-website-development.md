---
title: Adaptive Visual Inspection (AVI)
previewImage: /images/avi/research-poster.webp
previewAlt: Adaptive Visual Inspection research poster showing detected vehicle parts and final evaluation results
projectOrder: 1
author: Nathan McMillan
period: Fall 2026
pubDatetime: 2026-11-26T00:00:00-05:00
featured: true
draft: false
tags:
  - project
  - Python
  - Rust
  - TensorRT
  - YOLO
description: >-
  AVI detects engine-bay components and outlines exterior parts. On 58 test photos, engine-bay detection improved from 66.18% to 71.01% box mAP@0.5. Exterior segmentation reached 72.87% mask mAP@0.5 on 269 images. TensorRT ran the engine-bay detector 5.4 times faster than PyTorch in local tests.
timezone: America/New_York
---

As an undergraduate researcher in Clemson University's AutoAI Research Laboratory, I work on a BMW-funded project exploring how computer vision can support automotive inspection. 

I built AVI with a Rust/Python coordinator, a JavaScript inspection interface, and a C++ DeepStream parser. DeepSeek recommends an inspection workflow and answers questions about saved results. For unfamiliar parts, an inspector can search by name with OWLv2 or mark three examples for DINOv2 to find on another vehicle.

## Inspection demo

<video controls playsinline preload="none" poster="/images/avi/web-interface.png" aria-label="Adaptive Visual Inspection project demo" style="width: 100%; height: auto;">
  <source src="/images/avi/inspection-demo.mp4" type="video/mp4">
  <a href="/images/avi/inspection-demo.mp4">Open the AVI demo video</a>
</video>

The inspection interface pairs each detected part with a bounding box and confidence score. A reviewer can correct the boxes and send the annotations to Intel Geti.

![Agentic AI rust code](/images/avi/rust-code-agent.png)

## Training on engine-bay images

I curated more than 500 engine-bay images. The final YOLO26-S detector used a 704-image dataset curated in Intel Geti and covered eight component classes, up from three in the pilot. 

![AVI inspection interface showing labeled engine-bay components and detection scores](/images/avi/custom-dataset.png)


## Final results

On the same 58 engine-bay test photos, the final YOLO26-S detector improved from **66.18% to 71.01% mAP@0.5** across eight component classes. This score summarizes how accurately the detector identifies and locates parts. Running inference locally with TensorRT took **2.56 milliseconds per image**, compared with **13.77 milliseconds** with PyTorch.

For exterior parts, RF-DETR-Seg-M reached **72.87% mask mAP@0.5** on 269 test images across 23 part classes.

[![Research poster showing the AVI inspection workflow, labeled vehicle parts, and final evaluation results](/images/avi/research-poster.webp)](/images/avi/research-poster.pdf)

[Read the full-resolution research poster (PDF)](/images/avi/research-poster.pdf)


## Ongoing research

Alongside the foundational prototype work, I co-authored a $100,000 NSF STRIDE proposal under Dr. Bing Li for research into adaptive automotive visual inspection.

