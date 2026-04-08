# Dataflow: Shared Library API

## Overview

Darknet builds as a shared library (`libdarknet.so` / `darknet.dll`) exposing C and C++ APIs for integration into external applications. The Python ctypes wrapper and C# wrapper both use this interface.

## Build

```bash
# Linux
make LIBSO=1 GPU=1 CUDNN=1 OPENCV=1 -j 8
# → produces: libdarknet.so + darknet (CLI linked against it)

# Windows (CMake)
cmake .. -DBUILD_SHARED_LIBS=ON
# → produces: darknet.dll
```

## C API (`include/darknet.h`)

```mermaid
graph LR
    subgraph "Client Application"
        App[Application Code]
    end

    subgraph "libdarknet.so / darknet.dll"
        Load[load_network_custom<br/>parse cfg + load weights]
        Predict[network_predict_image<br/>forward pass]
        GetBoxes[get_network_boxes<br/>extract detections]
        NMS[do_nms_sort<br/>non-max suppression]
        Free[free_detections<br/>free_network]
        Meta[network_width/height<br/>get_metadata]
    end

    App -->|1. Init| Load
    App -->|2. Detect| Predict
    Predict -->|3. Extract| GetBoxes
    GetBoxes -->|4. Filter| NMS
    App -->|5. Cleanup| Free
    App -->|Query| Meta
```

## C++ API (`include/yolo_v2_class.hpp`)

```mermaid
sequenceDiagram
    participant App as C++ Application
    participant Det as Detector class
    participant Core as Darknet Core (C)

    App->>Det: Detector(cfg, weights, gpu_id, batch_size)
    Det->>Core: parse_network_cfg + load_weights
    Core-->>Det: network initialized

    App->>Det: detect(image_path, thresh)
    Det->>Core: network_predict_image
    Det->>Core: get_network_boxes + do_nms_sort
    Core-->>Det: raw detections
    Det-->>App: vector<bbox_t>

    App->>Det: detect(cv::Mat, thresh)
    Note over Det: OpenCV Mat → darknet image conversion
    Det-->>App: vector<bbox_t>

    App->>Det: tracking_id(detections)
    Note over Det: Simple tracking via IoU overlap across frames
    Det-->>App: vector<bbox_t> with track_id filled
```

## Python Binding (`darknet.py`)

```mermaid
sequenceDiagram
    participant Py as Python Script
    participant DarkPy as darknet.py
    participant CTypes as ctypes
    participant LibSO as libdarknet.so

    Py->>DarkPy: load_network(cfg, data, weights)
    DarkPy->>CTypes: CDLL("libdarknet.so")
    DarkPy->>CTypes: lib.load_network_custom(cfg, weights, 0, batch)
    CTypes->>LibSO: FFI call
    LibSO-->>CTypes: network* pointer
    CTypes-->>DarkPy: c_void_p
    DarkPy-->>Py: (network, class_names, class_colors)

    Py->>DarkPy: detect_image(net, names, image, thresh)
    DarkPy->>LibSO: network_predict_image(net, image)
    DarkPy->>LibSO: get_network_boxes(net, w, h, thresh, ...)
    DarkPy->>LibSO: do_nms_sort(dets, num, classes, nms)
    Note over DarkPy: Iterate DETECTION structs, extract class probs
    DarkPy->>LibSO: free_detections(dets, num)
    DarkPy-->>Py: [(label, confidence, (x,y,w,h)), ...]
```

## Exported Functions

| Function | Header | Purpose |
|----------|--------|---------|
| `load_network_custom` | darknet.h | Load network from cfg + weights |
| `network_predict_image` | darknet.h | Run inference on an image |
| `get_network_boxes` | darknet.h | Extract detection results |
| `do_nms_sort` | darknet.h | Non-maximum suppression |
| `free_detections` | darknet.h | Free detection array |
| `network_width/height` | darknet.h | Get network input dimensions |
| `make_image` / `free_image` | darknet.h | Allocate/free image struct |
| `Detector::detect()` | yolo_v2_class.hpp | C++ OOP detection |
| `Detector::tracking_id()` | yolo_v2_class.hpp | Simple frame-to-frame tracking |
| `init` / `detect_image` / `detect_mat` | yolo_v2_class.hpp | C# interop functions |
