# Visual Labs Darknet (vl-darknet)

> **Primary context:** Read `.ai/memory.md` for full project context, architecture, and conventions.

## Quick Reference

- **Build (Linux, GPU):** `make GPU=1 CUDNN=1 OPENCV=1 LIBSO=1 -j 8`
- **Build (CMake):** `cmake .. -DENABLE_CUDA=ON -DENABLE_CUDNN=ON -DENABLE_OPENCV=ON && cmake --build . --config Release`
- **Build (Windows):** `./build.ps1 -EnableCUDA -EnableCUDNN -EnableOPENCV`
- **Train detector:** `./darknet detector train <data.cfg> <model.cfg> <weights> -map`
- **Detect (image):** `./darknet detect <model.cfg> <weights> <image.jpg>`
- **Detect (video, VL):** `python darknet_video.py --input <video> --config_file <cfg> --data_file <data> --weights <weights>`

## AI Agent Structure

```
.ai/
├── memory.md              # Read FIRST — full project context
├── agents/                # Role-specific agent instructions
│   ├── agent-planner.md   # Feature breakdown and planning
│   ├── agent-test-eng.md  # TDD enforcement
│   ├── agent-frontend.md  # UI development
│   ├── agent-backend.md   # API/service development
│   └── agent-security.md  # Security review
├── specs/                 # Project specifications
│   ├── 01-architecture.md # System architecture
│   ├── product-spec.md    # Product requirements
│   ├── dataflow.md        # Data flow diagrams
│   └── dataflows/         # Per-feature dataflow details
│       ├── training.md
│       ├── image-inference.md
│       ├── video-inference-vl.md
│       ├── shared-library-api.md
│       └── mjpeg-streaming.md
├── standards/             # Engineering standards (org-wide)
│   ├── 01-ux-responsive.md
│   ├── 02-tdd-core.md
│   └── 03-observability.md
└── plans/
    └── status.md          # Current status and known issues
```

## Key Specs

- `.ai/specs/01-architecture.md` — System architecture
- `.ai/specs/product-spec.md` — Product requirements
- `.ai/specs/dataflow.md` — Data flow overview + per-feature diagrams

## Conventions

- **Commits**: Conventional commits (`feat:`, `fix:`, `chore:`)
- **Plans**: Save to `.ai/plans/YYYY-MM-DD-<feature-name>.md`
- **C style**: C99, snake_case, one layer type per file (`make_*_layer`, `forward_*_layer`, `backward_*_layer`)
- **Compile flags**: Feature toggles via preprocessor: `GPU`, `CUDNN`, `OPENCV`, `CUDNN_HALF`, `LIBSO`
- **Python**: ctypes bindings in `darknet.py`, application scripts at repo root
