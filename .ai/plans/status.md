# Project Status

## Working Features

- YOLO v2/v3/v4 training and inference (CPU and GPU)
- Shared library build (`libdarknet.so` / `darknet.dll`)
- Python ctypes bindings (`darknet.py`)
- VL-modified video pipeline (`darknet_video.py`) with ffmpeg + letterbox
- Batch image inference (`darknet_images.py`)
- MJPEG + JSON HTTP streaming (`http_stream.cpp`)
- C++ Detector API (`yolo_v2_class.hpp`)
- Multi-GPU training support
- CI/CD pipeline (GitHub Actions + CircleCI)

## Known Issues

- Makefile GPU architecture (`ARCH`) is hardcoded to compute_75 (RTX 2080 Ti) — must be manually updated for different GPUs
- CI uses Ubuntu 20.04 and CUDA 11.4 — may need updates for newer environments
- `darknet_video.py` diverges from upstream — letterbox/ffmpeg changes are VL-specific

## In Progress

- AI-native development structure initialization (`.ai/`, `.claude/`, `CLAUDE.md`)

## Recently Completed

- 2026-04-08: AI-native development structure scaffolded
