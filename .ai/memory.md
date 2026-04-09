# Visual Labs Darknet (vl-darknet)

> Fork of AlexeyAB/darknet (YOLOv4/v3/v2) with Visual Labs modifications for video-based object detection in the FastRedaction pipeline.

## Tech Stack

**Core** (`src/`):
- C (primary), C++ (OpenCV/DLL interfaces), CUDA (GPU kernels)
- Build systems: Makefile (Linux), CMake (cross-platform), MSBuild/vcxproj (Windows), PowerShell `build.ps1`
- Dependencies: CUDA, cuDNN, OpenCV (2/3/4), pthreads, stb_image

**Python bindings** (root):
- `darknet.py` (ctypes wrapper for `libdarknet.so` / `darknet.dll`)
- `darknet_video.py` (VL-modified: ffmpeg via imageio, letterbox cropping)
- `darknet_images.py` (batch image inference)

**Infrastructure**:
- CI: GitHub Actions (`.github/workflows/ccpp.yml`) — Linux/macOS/Windows matrix with Make, CMake, vcpkg
- CI: CircleCI (`.circleci/config.yml`) — Docker-based CUDA builds
- Platforms: Linux (primary), Windows (MSVC/MinGW), macOS

## Commands

```bash
# Build (Linux, GPU + cuDNN + OpenCV)
make GPU=1 CUDNN=1 OPENCV=1 LIBSO=1 -j 8

# Build (CPU only, no OpenCV)
make GPU=0 CUDNN=0 OPENCV=0 -j 8

# Build (CMake, cross-platform)
mkdir build_release && cd build_release
cmake .. -DENABLE_CUDA=ON -DENABLE_CUDNN=ON -DENABLE_OPENCV=ON
cmake --build . --config Release

# Build (Windows PowerShell)
./build.ps1 -EnableCUDA -EnableCUDNN -EnableOPENCV

# Train a detector
./darknet detector train <data.cfg> <model.cfg> <pretrained.weights> -map

# Detect on image
./darknet detect <model.cfg> <weights> <image>

# Detect on video (Python, VL-modified)
python darknet_video.py --input <video> --config_file <cfg> --data_file <data> --weights <weights>

# Detect on images (Python)
python darknet_images.py --input <path> --config_file <cfg> --data_file <data> --weights <weights>
```

## Directory Structure

```
vl-darknet/
├── src/                    # C/C++/CUDA source files (~130 files)
│   ├── darknet.c           # Main CLI entry point (command dispatch)
│   ├── detector.c          # Train/test/validate detector workflows
│   ├── demo.c              # Real-time video demo (OpenCV capture + threaded inference)
│   ├── network.c/h         # Network struct, forward/backward pass
│   ├── parser.c/h          # .cfg file parser → network construction
│   ├── data.c/h            # Training data loading (images + labels)
│   ├── image.c/h           # Image manipulation (resize, letterbox, draw)
│   ├── image_opencv.cpp    # OpenCV integration (capture, display, encode)
│   ├── http_stream.cpp     # MJPEG streaming server + JSON result server
│   ├── yolo_v2_class.cpp   # C++ Detector class (DLL/SO API)
│   ├── yolo_layer.c/h      # YOLO detection layer (v3/v4)
│   ├── region_layer.c/h    # Region detection layer (v2)
│   ├── convolutional_layer.c/h  # Convolutional layer
│   ├── *_kernels.cu        # CUDA GPU kernel implementations
│   └── box.c/h             # Bounding box math (IoU, NMS, GIoU)
├── include/
│   ├── darknet.h           # Public C API header
│   └── yolo_v2_class.hpp   # Public C++ API header (Detector class)
├── cfg/                    # Network architecture configs (symlink: build/darknet/x64/cfg/)
├── data/                   # Labels, names files, sample images
├── 3rdparty/               # Bundled dependencies (pthreads, stb_image)
├── build/
│   └── darknet/            # MSVC project files, Windows configs
├── scripts/                # Setup/deploy scripts (CUDA install, etc.)
├── darknet_video.py        # VL-modified video inference (ffmpeg + letterbox)
├── darknet_images.py       # Batch image inference
├── Makefile                # Linux/macOS build
├── CMakeLists.txt          # Cross-platform CMake build
├── build.ps1               # Windows PowerShell build script
└── .github/workflows/      # CI pipelines
```

## Architecture Patterns

- **CLI command dispatch**: `darknet.c:main()` → subcommand functions (`run_detector`, `run_classifier`, etc.)
- **Config-driven networks**: `.cfg` text files parsed by `parser.c` to construct `network` struct with `layer` array
- **Layer abstraction**: Each layer type (convolutional, YOLO, route, shortcut, etc.) has `make_*_layer`, `forward_*_layer`, `backward_*_layer` functions
- **GPU acceleration**: CPU functions have CUDA kernel counterparts (`*_kernels.cu`), toggled by `GPU` compile flag
- **Shared library API**: `libdarknet.so` / `darknet.dll` exports C functions; `yolo_v2_class.cpp` wraps them in a C++ `Detector` class
- **Python binding**: `darknet.py` uses ctypes to load the shared library and expose `load_network`, `detect_image`, etc.
- **Visual Labs customization**: `darknet_video.py` modified to use ffmpeg (via imageio) and letterbox cropping to match FastRedaction pipeline

## Conventions

- **Commits**: Conventional commits (`feat:`, `fix:`, `chore:`)
- **Plans**: Save to `.ai/plans/YYYY-MM-DD-<feature-name>.md`
- **C style**: C99, snake_case functions/variables, layer-per-file pattern
- **Naming**: `make_<type>_layer()`, `forward_<type>_layer()`, `backward_<type>_layer()`
- **Compile flags**: Feature toggles via preprocessor (`GPU`, `CUDNN`, `OPENCV`, `CUDNN_HALF`)

## Key Specs

- `.ai/specs/01-architecture.md` — System architecture
- `.ai/specs/product-spec.md` — Product requirements
- `.ai/specs/dataflow.md` — Data flow diagrams

## Agent Instructions

Role-specific instructions in `.ai/agents/`:
- `agent-planner.md` — Feature breakdown, spec writing, plan creation
- `agent-test-eng.md` — TDD enforcement, test design
- `agent-frontend.md` — UI development, responsive design
- `agent-backend.md` — API/service development
- `agent-security.md` — Security review, vulnerability assessment

## Engineering Standards

Shared standards in `.ai/standards/`:
- `01-ux-responsive.md` — UX and responsive design
- `02-tdd-core.md` — Test-driven development
- `03-observability.md` — Logging, monitoring, metrics

## Project Status

See `.ai/plans/status.md` for current status, known issues, and in-progress work.

## Implementation Plans

Plans live in `.ai/plans/`. New plans follow the format: `.ai/plans/YYYY-MM-DD-<feature-name>.md`
