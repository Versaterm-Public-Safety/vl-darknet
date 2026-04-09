# Dataflow: Image Inference

## Overview

Detect objects in a single image or batch of images. Core path through `detector.c:test_detector()` (CLI) or `darknet_images.py` (Python).

## Entry Points

```bash
# CLI
./darknet detect cfg/yolov4.cfg yolov4.weights data/dog.jpg

# Python
python darknet_images.py --input image.jpg --config_file cfg/yolov4.cfg --weights yolov4.weights
```

## Flow (CLI)

```mermaid
sequenceDiagram
    participant User
    participant CLI as darknet.c
    participant Det as detector.c:test_detector()
    participant Parser as parser.c
    participant Img as image.c
    participant Net as network.c
    participant Box as box.c

    User->>CLI: darknet detect model.cfg weights image.jpg
    CLI->>Det: test_detector(data, cfg, weights, filename, thresh)
    Det->>Parser: parse_network_cfg_custom(cfg, 1, 1)
    Det->>Parser: load_weights(&net, weights)
    Det->>Img: load_image_color(filename, 0, 0)
    Img-->>Det: original image (float CHW)
    Det->>Img: letterbox_image(img, net.w, net.h)
    Img-->>Det: resized image (letterboxed to network input size)
    Det->>Net: network_predict(net, resized.data)
    Note over Net: Forward pass through all layers
    Net-->>Det: layer outputs
    Det->>Box: get_network_boxes(net, img.w, img.h, thresh, 0.5, 0, 1, &nboxes, letterbox)
    Box-->>Det: detection[nboxes] with probabilities
    Det->>Box: do_nms_sort(dets, nboxes, classes, nms_thresh=0.45)
    Box-->>Det: filtered detections (NMS applied)
    Det->>Img: draw_detections_v3(img, dets, names, colors)
    Det->>Img: save_image(img, "predictions")
    Det-->>User: predictions.jpg + printed detections
```

## Flow (Python — darknet_images.py)

```mermaid
sequenceDiagram
    participant User
    participant Script as darknet_images.py
    participant DarkPy as darknet.py (ctypes)
    participant LibSO as libdarknet.so

    User->>Script: python darknet_images.py --input img.jpg
    Script->>DarkPy: load_network(cfg, data, weights)
    DarkPy->>LibSO: load_network_custom(cfg, weights, 0, batch)
    LibSO-->>DarkPy: network pointer
    Script->>Script: Load image via OpenCV
    Script->>Script: Resize to network dimensions
    Script->>DarkPy: copy_image_from_bytes(darknet_image, frame_resized)
    Script->>DarkPy: detect_image(network, class_names, image, thresh)
    DarkPy->>LibSO: network_predict_image(net, image)
    DarkPy->>LibSO: get_network_boxes(net, w, h, thresh, ...)
    DarkPy->>LibSO: do_nms_sort(dets, num, classes, nms)
    LibSO-->>DarkPy: filtered detections
    DarkPy-->>Script: [(label, confidence, (x,y,w,h)), ...]
    Script->>Script: draw_boxes() + cv2.imshow()
```

## Key Files

| File | Function | Purpose |
|------|----------|---------|
| `src/detector.c` | `test_detector()` | CLI image inference |
| `src/image.c` | `letterbox_image()` | Aspect-preserving resize with padding |
| `src/network.c` | `network_predict()` | Forward pass |
| `src/box.c` | `get_network_boxes()` | Extract detections from output layers |
| `src/box.c` | `do_nms_sort()` | Non-maximum suppression |
| `darknet_images.py` | `image_detection()` | Python batch image inference |
| `build/darknet/x64/darknet.py` | `detect_image()` | Python ctypes wrapper |
