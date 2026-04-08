# Dataflow: Model Training

## Overview

Train a YOLO object detection model from a labeled dataset. Orchestrated by `detector.c:train_detector()`.

## Entry Point

```bash
./darknet detector train <data.cfg> <model.cfg> [pretrained.weights] [-map] [-gpus 0,1,2]
```

## Flow

```mermaid
sequenceDiagram
    participant CLI as darknet.c:main()
    participant Det as detector.c:train_detector()
    participant Parser as parser.c
    participant Data as data.c
    participant Net as network.c
    participant CUDA as CUDA Kernels
    participant FS as Filesystem

    CLI->>Det: run_detector(argc, argv)
    Det->>Parser: read_data_cfg(data.cfg)
    Note over Parser: Reads train/valid paths, names, backup dir
    Det->>Parser: parse_network_cfg(model.cfg)
    Note over Parser: Constructs layer array from [convolutional], [yolo], etc.
    Det->>Parser: load_weights(net, pretrained.weights)

    loop Every iteration (batch_size × subdivisions images)
        Det->>Data: load_threads(args) — parallel data loading
        Note over Data: Random crop, flip, HSV jitter, mosaic augmentation
        Data->>Data: load_data_detection() per thread
        Data-->>Det: training batch (float images + label matrices)

        Det->>Net: train_network(net, batch)
        Net->>CUDA: forward_network(net) — each layer
        Note over CUDA: conv → batch_norm → activation → route → yolo
        CUDA-->>Net: loss computed at YOLO layers
        Net->>CUDA: backward_network(net) — each layer (reverse)
        CUDA-->>Net: gradients accumulated
        Net->>Net: update_network(learning_rate, momentum, decay)
    end

    loop Every 1000 iterations
        Det->>FS: save_weights(net, backup/model_N.weights)
    end

    opt If -map flag
        loop Every 4 epochs
            Det->>Det: validate_detector(net, valid_images)
            Note over Det: Compute mAP on validation set
            Det->>Det: Log mAP to chart
        end
    end
```

## Key Files

| File | Function | Purpose |
|------|----------|---------|
| `src/detector.c` | `train_detector()` | Training loop orchestration |
| `src/parser.c` | `parse_network_cfg()` | .cfg → network construction |
| `src/parser.c` | `load_weights()` / `save_weights()` | Weight I/O |
| `src/data.c` | `load_data_detection()` | Image + label loading with augmentation |
| `src/network.c` | `train_network()` | Single training step |
| `src/network_kernels.cu` | `forward/backward_network_gpu()` | GPU forward/backward |
| `src/image.c` | `load_image()`, `resize_image()` | Image preprocessing |

## Data Format

- **Input images**: JPEG/PNG files listed in train.txt (one path per line)
- **Labels**: `.txt` files alongside images, YOLO format: `class_id cx cy w h` (normalized 0-1)
- **Config (.data)**: Paths to train/valid lists, names file, backup directory, class count
- **Config (.cfg)**: Network architecture definition — layer types, sizes, hyperparameters
- **Output**: `.weights` binary files (layer weights in order)
