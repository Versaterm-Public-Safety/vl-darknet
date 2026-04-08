# Product Specification

## Executive Summary

Visual Labs Darknet (vl-darknet) is a fork of AlexeyAB's Darknet framework providing real-time YOLO-based object detection optimized for Visual Labs' video processing pipeline. It serves as the detection engine feeding raw bounding-box predictions into the FastRedaction system for privacy-preserving video redaction.

## Problem Statement

Law enforcement and public safety agencies require real-time, automated redaction of personally identifiable information (faces, license plates, etc.) in body-camera and surveillance footage. The detection component must produce accurate bounding boxes at high throughput, with preprocessing (letterbox, ffmpeg decoding) that exactly matches the downstream FastRedaction pipeline to ensure prediction consistency.

## User Personas

### ML Engineer
- **Role**: Trains and evaluates YOLO models for detection accuracy
- **Goals**: Train custom models on domain-specific data, evaluate mAP, tune hyperparameters
- **Pain points**: Long training times, GPU memory limits, config complexity

### Integration Developer
- **Role**: Integrates Darknet detection into the FastRedaction pipeline
- **Goals**: Get consistent detection results via shared library or Python API, match preprocessing exactly
- **Pain points**: Preprocessing mismatches between standalone Darknet and pipeline, cross-platform build issues

### DevOps / Platform Engineer
- **Role**: Deploys and scales detection infrastructure
- **Goals**: Reproducible builds, CI/CD, GPU driver/CUDA compatibility
- **Pain points**: Build matrix complexity (CUDA versions, OpenCV versions, platforms), dependency management

## Features

### Must Have (MVP)

| ID | Feature | Description | Acceptance Criteria |
|----|---------|-------------|-------------------|
| F1 | Object detection inference | Run YOLOv4/v3 models on images and video | Produces bounding boxes with class + confidence |
| F2 | Model training | Train custom YOLO models from labeled datasets | Converges to expected mAP on validation set |
| F3 | Shared library (libdarknet) | Export detection API as .so/.dll | Python ctypes wrapper can load and call detect |
| F4 | VL video pipeline | letterbox + ffmpeg preprocessing matching FastRedaction | Output matches pipeline predictions exactly |

### Should Have (Near-term)

| ID | Feature | Description | Acceptance Criteria |
|----|---------|-------------|-------------------|
| F5 | Multi-GPU training | Distribute training across multiple GPUs | Linear speedup with GPU count |
| F6 | MJPEG/JSON streaming | Serve live detections over HTTP | Browser can view annotated stream |

### Could Have (Future)

| ID | Feature | Description |
|----|---------|-------------|
| F7 | TensorRT export | Export trained models for TensorRT inference acceleration |
| F8 | ONNX export | Convert .weights to ONNX format for cross-framework deployment |

## Non-Functional Requirements

| Category | Requirement | Target |
|----------|-------------|--------|
| Performance | YOLOv4 inference (608×608, GPU) | > 50 FPS on RTX 2080 Ti |
| Performance | YOLOv4-tiny inference (416×416, GPU) | > 400 FPS on RTX 2080 Ti |
| Compatibility | CUDA versions | 10.2 – 11.x |
| Compatibility | OpenCV versions | 2.x, 3.x, 4.x |
| Compatibility | Platforms | Linux (primary), Windows, macOS |
| Build | CI matrix | All platform × feature flag combinations pass |

## Success Metrics

- Detection mAP matches published YOLOv4 benchmarks on COCO dataset
- VL video pipeline output is byte-identical to FastRedaction preprocessing
- CI builds green across all platform/configuration combinations
