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
  AVI uses a single desktop RTX 5070 to locate engine-bay components, outline exterior parts, and flag visible damage. The engine-bay detector improved from 66.18% to 71.01% box mAP@0.5 and ran 5.4× faster with TensorRT than with PyTorch. Inspectors can also find unfamiliar parts by typing a name or marking three examples.
timezone: America/New_York
---

At Clemson University's AutoAI Research Laboratory, I helped build AVI for BMW-funded research into automotive inspection. Factory photos can be confidential, so we trained the inspection models and ran inference on one local desktop with an NVIDIA RTX 5070. Optional assistant features can use Clemson-hosted language model services.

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

**Exterior parts and damage.** RF-DETR-Seg-M outlined 23 exterior part classes and reached **72.87% mask mAP@0.5** on 269 test images. A separate model, RF-DETR-Seg-XL, flagged visible damage. Its OpenVINO export scored **52.93% mask mAP@0.5** on 84 general-damage test images. The poster shows it locating two simulated scratches in separate image crops.

**Finding unfamiliar parts.** Given three marked examples, DINOv2 located the engine cover in **15 of 20 photos**, compared with **4 of 20** when OWLv2 searched by name. A match required the first suggested box to reach an intersection over union of at least 0.50 with the reference box. Both methods met that threshold in 10 of 20 alternator photos.

[![Research poster showing the AVI inspection workflow, labeled vehicle parts, and final evaluation results](/images/avi/research-poster.webp)](/images/avi/research-poster.pdf)

[Read the full-resolution research poster (PDF)](/images/avi/research-poster.pdf)


## Ongoing research

Alongside the foundational prototype work, I co-authored a $100,000 NSF STRIDE proposal under Dr. Bing Li for research into adaptive automotive visual inspection.

