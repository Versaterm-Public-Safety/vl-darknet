# Architecture

## System Overview

Darknet is a **monolithic C/CUDA framework** for training and running YOLO-family neural networks for real-time object detection. This Visual Labs fork adds Python-based video processing customizations for the FastRedaction pipeline.

```
┌─────────────────────────────────────────────────────────┐
│                    CLI / Entry Points                     │
│  darknet.c (C CLI)  │  darknet.py (Python ctypes)       │
├─────────────────────────────────────────────────────────┤
│                 C++ Detector API                         │
│  yolo_v2_class.cpp → Detector class (DLL/SO export)     │
├─────────────────────────────────────────────────────────┤
│                Network Engine                            │
│  parser.c (cfg→network)  │  network.c (fwd/bkwd pass)  │
├──────────────┬──────────────────────────┬───────────────┤
│  Layer Types │  Data Pipeline           │  Utilities    │
│  conv, yolo, │  data.c (load/augment)   │  box.c (NMS)  │
│  route, etc. │  image.c (resize/draw)   │  blas.c (math)│
├──────────────┴──────────────────────────┴───────────────┤
│                 GPU Acceleration (CUDA)                   │
│  *_kernels.cu (conv, blas, pooling, activation, etc.)   │
├─────────────────────────────────────────────────────────┤
│              External Dependencies                       │
│  CUDA/cuDNN  │  OpenCV  │  pthreads  │  stb_image      │
└─────────────────────────────────────────────────────────┘
```

## API Design Patterns

- **Framework**: Custom C framework with CUDA acceleration
- **CLI interface**: Command dispatch via `darknet <command> <subcommand> [args]`
- **Shared library**: `libdarknet.so` / `darknet.dll` exports C functions (`load_network`, `detect_image`, `free_network`, etc.)
- **C++ wrapper**: `Detector` class in `yolo_v2_class.hpp` — OOP interface over the C core
- **Python binding**: `darknet.py` uses ctypes to call the shared library
- **HTTP streaming**: `http_stream.cpp` serves MJPEG video and JSON detection results over HTTP
- **Data access pattern**: Config-driven — `.cfg` files define network architecture, `.data` files define paths to training/validation data

## Data Model (Core Entities)

| Entity | Purpose | Key Fields |
|--------|---------|------------|
| `network` | Complete neural network | `n` (layer count), `layers[]`, `w/h/c`, `batch`, `learning_rate`, `seen` |
| `layer` | Single network layer | `type`, `w/h/c`, `out_w/out_h/out_c`, `weights`, `biases`, `output`, `delta` |
| `image` | Image data | `w`, `h`, `c`, `data` (float array, CHW planar format) |
| `detection` | Single detection result | `bbox` (x,y,w,h), `classes`, `prob[]`, `objectness`, `track_id` |
| `bbox_t` | C++ detection result | `x, y, w, h`, `prob`, `obj_id`, `track_id`, `frames_counter` |
| `data` | Training data batch | `X` (input matrices), `y` (label matrices), `w/h` |
| `load_args` | Data loading config | `paths[]`, `n`, `w/h`, `type`, `augmentation params` |

## Frontend Patterns

- **No web frontend** — Darknet is a CLI/library tool
- **GUI output**: OpenCV `imshow` for real-time detection display (optional, via `OPENCV` flag)
- **MJPEG stream**: `http_stream.cpp` provides browser-viewable video stream on configurable port
- **Python scripts**: `darknet_video.py` and `darknet_images.py` provide higher-level Python interfaces with OpenCV display

## Infrastructure

- **Hosting**: AWS/Azure (Visual Labs deployment), local GPU workstations
- **CI/CD**: GitHub Actions (multi-platform matrix: Linux, macOS, Windows × Make/CMake/vcpkg), CircleCI (Docker CUDA builds)
- **Containerization**: Docker (CI uses `datamachines/cudnn_tensorflow_opencv` image)
- **Build systems**: Makefile (Linux), CMake 3.18+ (cross-platform), MSBuild (Windows), PowerShell `build.ps1`
- **Package management**: vcpkg (optional, for OpenCV/CUDA deps on Windows/Linux)

## Key Architecture Decisions

- **Decision**: Config-driven network architecture (`.cfg` text files)
  - **Rationale**: Allows experimentation with network designs without recompilation
  - **Trade-off**: Limited expressiveness vs. programmatic network builders

- **Decision**: C with optional CUDA, not pure C++
  - **Rationale**: Maximum portability, minimal dependencies, direct GPU kernel control
  - **Trade-off**: Manual memory management, no RAII, harder to extend

- **Decision**: Shared library + ctypes Python binding (not pybind11/SWIG)
  - **Rationale**: Zero additional build dependencies, works with any Python version
  - **Trade-off**: Manual struct definitions in Python, no type safety

- **Decision**: Visual Labs fork uses ffmpeg (imageio) + letterbox in Python video pipeline
  - **Rationale**: Matches the FastRedaction preprocessing pipeline exactly, enabling direct comparison of raw Darknet output with smoothed tracks
  - **Trade-off**: Diverges from upstream darknet_video.py
