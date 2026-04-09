# Data Flow Diagrams

## System Architecture

```mermaid
graph TB
    subgraph "Entry Points"
        CLI[darknet CLI]
        PyVid[darknet_video.py]
        PyImg[darknet_images.py]
        DLL[libdarknet.so / .dll]
    end

    subgraph "Core Engine"
        Parser[parser.c<br/>Parse .cfg → network]
        Network[network.c<br/>Forward/Backward pass]
        Layers[Layer implementations<br/>conv, yolo, route, etc.]
        CUDA[CUDA Kernels<br/>*_kernels.cu]
    end

    subgraph "Data Pipeline"
        DataLoader[data.c<br/>Load images + labels]
        Image[image.c<br/>Resize, letterbox, augment]
        OpenCV[image_opencv.cpp<br/>Capture, display, encode]
    end

    subgraph "Output"
        Detections[detection structs<br/>bbox, class, confidence]
        MJPEG[http_stream.cpp<br/>MJPEG + JSON server]
        Display[OpenCV imshow]
    end

    CLI --> Parser
    PyVid --> DLL
    PyImg --> DLL
    DLL --> Parser
    Parser --> Network
    Network --> Layers
    Layers --> CUDA
    DataLoader --> Image
    Image --> Network
    OpenCV --> Image
    Network --> Detections
    Detections --> MJPEG
    Detections --> Display
    Detections --> DLL
```

## Training Flow

```mermaid
sequenceDiagram
    participant User
    participant CLI as darknet CLI
    participant Parser as parser.c
    participant Data as data.c
    participant Network as network.c
    participant GPU as CUDA Kernels

    User->>CLI: darknet detector train data.cfg model.cfg weights
    CLI->>Parser: parse_network_cfg(model.cfg)
    Parser-->>CLI: network struct (layers initialized)
    CLI->>Parser: load_weights(network, weights)

    loop Each training iteration
        CLI->>Data: load_data_detection(paths, batch, w, h, ...)
        Data-->>CLI: training batch (images + labels, augmented)
        CLI->>Network: train_network(network, batch)
        Network->>GPU: forward pass (each layer)
        GPU-->>Network: output + loss
        Network->>GPU: backward pass (each layer)
        GPU-->>Network: gradients
        Network->>Network: update_network(learning_rate)
    end

    CLI->>Parser: save_weights(network, output_path)
    Note over CLI: Periodically saves checkpoints to backup/
```

## Inference Flow (Image)

```mermaid
sequenceDiagram
    participant User
    participant CLI as darknet CLI
    participant Parser as parser.c
    participant Image as image.c
    participant Network as network.c
    participant Box as box.c

    User->>CLI: darknet detect model.cfg weights image.jpg
    CLI->>Parser: parse_network_cfg(model.cfg)
    CLI->>Parser: load_weights(network, weights)
    CLI->>Image: load_image(image.jpg)
    CLI->>Image: letterbox_image(image, net.w, net.h)
    Image-->>CLI: resized image (float CHW)
    CLI->>Network: network_predict(network, image.data)
    Network-->>CLI: raw layer outputs
    CLI->>Box: get_network_boxes(network, thresh)
    Box-->>CLI: detection[] (raw)
    CLI->>Box: do_nms_sort(detections, nms_thresh)
    Box-->>CLI: detection[] (NMS filtered)
    CLI-->>User: Print/draw detections
```

## Video Inference Flow (VL Python Pipeline)

```mermaid
sequenceDiagram
    participant Video as Video File
    participant FFmpeg as imageio/FFmpeg
    participant Capture as video_capture thread
    participant Detect as inference thread
    participant Draw as drawing thread
    participant Display as OpenCV Display

    Note over Capture,Draw: Three concurrent threads with queues

    FFmpeg->>Capture: Read frame (RGB)
    Capture->>Capture: Letterbox resize to darknet_w × darknet_h
    Capture->>Detect: frame_queue + darknet_image_queue

    Detect->>Detect: darknet.detect_image(network, image)
    Detect->>Draw: detections_queue + fps_queue

    Draw->>Draw: convert2original(bbox) — undo letterbox
    Draw->>Display: cv2.imshow / cv2.VideoWriter
```

## Feature Dataflows

Individual dataflow diagrams for each feature are in `.ai/specs/dataflows/`:

| Feature | Dataflow File | Status |
|---------|--------------|--------|
| Training | [dataflows/training.md](dataflows/training.md) | Complete |
| Image inference | [dataflows/image-inference.md](dataflows/image-inference.md) | Complete |
| Video inference (VL) | [dataflows/video-inference-vl.md](dataflows/video-inference-vl.md) | Complete |
| Shared library API | [dataflows/shared-library-api.md](dataflows/shared-library-api.md) | Complete |
| MJPEG streaming | [dataflows/mjpeg-streaming.md](dataflows/mjpeg-streaming.md) | Complete |
