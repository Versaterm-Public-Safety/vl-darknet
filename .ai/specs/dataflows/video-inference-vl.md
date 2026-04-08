# Dataflow: Video Inference (Visual Labs Pipeline)

## Overview

VL-modified video inference using ffmpeg (via imageio) for decoding and letterbox cropping to match the FastRedaction preprocessing pipeline. This is the primary Visual Labs customization in this fork.

## Entry Point

```bash
python darknet_video.py --input video.mp4 --config_file cfg/yolov4.cfg --data_file cfg/coco.data --weights yolov4.weights --thresh 0.25
```

## Flow

```mermaid
sequenceDiagram
    participant Video as Video File (MP4/etc.)
    participant Main as __main__
    participant Cap as video_capture thread
    participant Inf as inference thread
    participant Draw as drawing thread
    participant LibSO as libdarknet.so

    Main->>LibSO: load_network(cfg, data, weights)
    Main->>Main: cv2.VideoCapture(input) — get dimensions
    Main->>Main: imageio.get_reader(input, format='FFMPEG')
    Note over Main: VL change: uses ffmpeg backend instead of OpenCV decode

    par Three concurrent threads
        loop For each frame
            Cap->>Cap: reader → frame_rgb (ffmpeg decode)
            Cap->>Cap: cv2.cvtColor(RGB → BGR) for display
            Cap->>Cap: Letterbox resize:
            Note over Cap: 1. Scale to fit darknet_w × darknet_h preserving aspect
            Note over Cap: 2. Center on zero-padded canvas
            Cap->>Cap: darknet.make_image + copy_image_from_bytes
            Cap-->>Inf: frame_queue (BGR) + darknet_image_queue (letterboxed)
        end
    and
        loop While cap open
            Inf->>LibSO: darknet.detect_image(network, class_names, image, thresh)
            Note over LibSO: network_predict → get_network_boxes → do_nms_sort
            LibSO-->>Inf: [(label, confidence, bbox), ...]
            Inf-->>Draw: detections_queue + fps_queue
            Inf->>LibSO: darknet.free_image(darknet_image)
        end
    and
        loop While cap open
            Draw->>Draw: convert2original(bbox) — undo letterbox transform
            Note over Draw: Reverse: subtract padding, divide by scale factor
            Draw->>Draw: darknet.draw_boxes(detections, frame, colors)
            Draw->>Draw: cv2.imshow('Inference', image)
            Draw->>Draw: video.write(image) if out_filename set
        end
    end
```

## VL-Specific Modifications (vs upstream)

1. **FFmpeg decoding**: Uses `imageio.get_reader(input, format='FFMPEG')` instead of OpenCV's `cap.read()` — ensures frame-accurate decoding matching FastRedaction's pipeline
2. **Letterbox preprocessing**: Manual letterbox implementation in `video_capture()`:
   - Compute scaling factor: `min(darknet_w/video_w, darknet_h/video_h)`
   - Resize preserving aspect ratio
   - Center on zero-padded `darknet_w × darknet_h` canvas
3. **Reverse letterbox**: `convert2original()` maps detection coordinates back to original video dimensions

## Key Files

| File | Function | Purpose |
|------|----------|---------|
| `darknet_video.py` | `video_capture()` | FFmpeg decode + letterbox (VL-modified) |
| `darknet_video.py` | `inference()` | Detection thread |
| `darknet_video.py` | `drawing()` | Visualization + output thread |
| `darknet_video.py` | `convert2original()` | Reverse letterbox transform |
| `build/darknet/x64/darknet.py` | `detect_image()` | Ctypes wrapper to libdarknet |

## Dependencies

- `imageio` (with ffmpeg plugin) — frame-accurate video decoding
- `opencv-python` — display, color conversion, video writing
- `numpy` — letterbox canvas creation
- `darknet.py` (ctypes) — network loading and inference
