# Dataflow: MJPEG / JSON Streaming

## Overview

Darknet includes a built-in HTTP server (`http_stream.cpp`) that can stream annotated video as MJPEG and detection results as JSON over TCP sockets. Used for real-time monitoring and integration with web browsers.

## Entry Points

```bash
# Demo with MJPEG stream on port 8090 and JSON on port 8070
./darknet detector demo cfg/coco.data cfg/yolov4.cfg yolov4.weights video.mp4 -mjpeg_port 8090 -json_port 8070

# Training with live mAP chart stream
./darknet detector train data.cfg model.cfg weights -map -mjpeg_port 8090
```

## Flow

```mermaid
sequenceDiagram
    participant Source as Video Source<br/>(file/camera/URL)
    participant Demo as demo.c
    participant Stream as http_stream.cpp
    participant Browser as Web Browser

    Demo->>Demo: Start fetch_in_thread (frame capture)
    Demo->>Demo: Start detect_in_thread (inference)

    loop Each frame
        Demo->>Demo: fetch frame → detect → draw boxes
        Demo->>Stream: send_mjpeg(image, mjpeg_port)
        Demo->>Stream: send_json_custom(detections, json_port)
    end

    par MJPEG Server
        Browser->>Stream: GET http://host:8090 (HTTP)
        Stream-->>Browser: multipart/x-mixed-replace JPEG stream
        Note over Stream: Continuous JPEG frames as HTTP multipart
    and JSON Server
        Browser->>Stream: TCP connect to port 8070
        Stream-->>Browser: JSON detection data per frame
    end
```

## HTTP Server Architecture

```mermaid
graph TB
    subgraph "http_stream.cpp"
        Listen[TCP Listen Socket]
        Select[select() — multi-client]
        Encode[JPEG Encode<br/>stb_image_write / OpenCV]
        MJPEG[MJPEG Response<br/>multipart/x-mixed-replace]
        JSON[JSON Response<br/>detection coordinates]
    end

    Listen --> Select
    Select --> MJPEG
    Select --> JSON
    Encode --> MJPEG
```

## Key Implementation Details

- **Single-threaded server**: Uses `select()` for non-blocking multi-client handling
- **MJPEG format**: HTTP multipart response with `Content-Type: multipart/x-mixed-replace`
- **JPEG encoding**: Uses OpenCV `imencode` (if available) or stb_image_write
- **JSON format**: Per-frame array of `{class, confidence, x, y, w, h}` objects
- **Platform support**: Winsock2 on Windows, POSIX sockets on Linux/macOS

## Key Files

| File | Function | Purpose |
|------|----------|---------|
| `src/http_stream.cpp` | `send_mjpeg()` | Stream JPEG frame to connected clients |
| `src/http_stream.cpp` | `send_json_custom()` | Send JSON detection data |
| `src/demo.c` | `demo()` | Real-time detection loop feeding the stream |
| `src/detector.c` | `train_detector()` | Training with optional mAP chart streaming |
