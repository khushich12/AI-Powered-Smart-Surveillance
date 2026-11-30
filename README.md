# AI Surveillance System

A single-file, menu-driven Python application that turns camera or video footage into actionable information. It combines motion detection, AI object detection and tracking, optical flow, face detection and text reading (OCR) in one live surveillance dashboard.

## Surveillance Capabilities

| Capability | How it helps | Technology |
|------------|--------------|------------|
| **Motion detection** | Spots anything that moves and boxes it in real time | MOG2 background subtraction |
| **Object detection** | Identifies people, vehicles, animals and other objects with confidence scores | YOLO11 |
| **Multi-object tracking** | Keeps a consistent ID on each object across frames | ByteTrack |
| **Movement analysis** | Shows direction and speed of motion across the whole scene | Farneback optical flow |
| **Face detection** | Finds where faces appear in the frame (detection only, not identification) | Haar cascade |
| **Text reading** | Reads signs, labels and text visible in the scene | Tesseract OCR |
| **Evidence recording** | Saves the processed multi-panel video and OCR logs for review | `outputs/` folder |

Works with video files, images, or a **live webcam** (enter `0` as the video source).

### Typical use cases

- Home, shop or office monitoring
- Parking-lot and entrance observation
- Traffic and crowd movement analysis
- Reading signs and plates visible in footage
- Learning and research projects in computer vision

### Possible upgrades

- Alerts (sound, email or Telegram) when motion or a chosen object appears
- Restricted-zone / line-crossing detection
- Object counting (people in, people out)
- Running on a Raspberry Pi or Jetson with an IP camera (RTSP stream)
- Saving short clips only when something is detected

> **Responsible use:** Only monitor spaces you own or have permission to record, and follow local laws on video surveillance, privacy and data retention. Post notices where recording takes place.

## Features

| # | Module | What it does |
|---|--------|--------------|
| 1 | **Image laboratory** | Resize, grayscale, histogram equalization, Canny edges, Otsu thresholding, connected-component segmentation, HOG and LBP descriptors, Haar-cascade face detection |
| 2 | **YOLO detection** | Object detection with YOLO11 (`yolo11n.pt`), prints class and confidence for each detection |
| 3 | **Video motion / tracking** | Background subtraction (MOG2), Farneback optical flow, optional YOLO + ByteTrack tracking, optional OCR on sampled frames, live 2x2 dashboard |
| 4 | **OCR** | Text extraction from an image using Tesseract |

## Project Structure

```
.
├── main.py
├── inputs/                 # sample files (you provide these)
│   ├── astronaut.jpg
│   ├── cat.jpg
│   ├── motion_demo.mp4
│   └── ocr_sign.png
└── outputs/                # created automatically
    ├── image_dashboard.png
    ├── objects.jpg
    ├── processed_video.mp4
    ├── video_ocr.txt
    └── ocr.txt
```

The `outputs/` folder is created on first run. The `inputs/` files are used when you press Enter at a prompt instead of typing a path.

## Requirements

- Python 3.9+
- [Tesseract OCR](https://github.com/tesseract-ocr/tesseract) installed on your system (needed for modules 3 with OCR and 4)
- A desktop environment (the app opens windows with OpenCV and Matplotlib)

Python packages:

```
opencv-python
numpy
matplotlib
scikit-image
pytesseract
ultralytics
```

## Installation

```bash
# 1. (Optional) create a virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 2. Install dependencies
pip install opencv-python numpy matplotlib scikit-image pytesseract ultralytics
```

### Installing Tesseract

- **Windows:** download the installer from the [UB Mannheim builds](https://github.com/UB-Mannheim/tesseract/wiki). The default path `C:\Program Files\Tesseract-OCR\tesseract.exe` is detected automatically.
- **macOS:** `brew install tesseract`
- **Ubuntu/Debian:** `sudo apt install tesseract-ocr`

The program locates Tesseract in this order:

1. The `TESSERACT_CMD` environment variable
2. Your system `PATH`
3. The default Windows install path

If it is installed somewhere else, set the variable:

```bash
export TESSERACT_CMD=/path/to/tesseract          # macOS / Linux
set TESSERACT_CMD=C:\path\to\tesseract.exe       # Windows (cmd)
```

## Usage

```bash
python main.py
```

You will see this menu:

```
1. Image laboratory  2. YOLO detection  3. Video motion/tracking  4. OCR  0. Exit
```

For every module you can type a file path or press **Enter** to use the sample from `inputs/`.

### 1. Image laboratory

Produces a 3x3 dashboard with these panels: Resized, Grayscale, Enhanced, Edges, Threshold, Segments, HOG, LBP, Faces.

- Console output: HOG feature count and the LBP histogram
- Saved to: `outputs/image_dashboard.png`

### 2. YOLO detection

Runs YOLO11 nano on a single image, draws boxes, and shows the result in a window (press any key to close).

- Console output: detected class names with confidence scores
- Saved to: `outputs/objects.jpg`
- The `yolo11n.pt` weights are downloaded automatically by Ultralytics on first use (internet required).

### 3. Video motion / tracking

Prompts:

- **Video path**: a file path, `0` for the webcam, or Enter for `inputs/motion_demo.mp4`
- **Enable YOLO tracking? (y/n)**: adds object tracking using ByteTrack
- **Enable video OCR? (y/n)**: runs OCR on every 30th frame

The dashboard shows four panels:

| Top-left | Top-right | Bottom-left | Bottom-right |
|----------|-----------|-------------|--------------|
| Original or YOLO tracking | Motion boxes | Foreground mask | Optical flow |

Press **Q** in the window to stop.

- Saved to: `outputs/processed_video.mp4` (1280x960) and, if OCR is on, `outputs/video_ocr.txt`

### 4. OCR

Converts the image to grayscale, applies Otsu thresholding, and runs Tesseract with page segmentation mode 11 (sparse text).

- Console output: the recognized text
- Saved to: `outputs/ocr.txt`

## How It Works

| Technique | Implementation |
|-----------|----------------|
| Contrast enhancement | `cv2.equalizeHist` |
| Edge detection | Canny, thresholds 70 / 150 |
| Binarization | Otsu's method |
| Segmentation | `cv2.connectedComponents` on the threshold mask |
| Shape descriptor | HOG (16x16 cells, 2x2 blocks) from scikit-image |
| Texture descriptor | Uniform LBP (8 points, radius 1) |
| Face detection | Haar cascade `haarcascade_frontalface_default.xml` |
| Object detection | Ultralytics YOLO11n |
| Motion detection | MOG2 background subtractor, contours with area > 500 px |
| Motion estimation | Farneback dense optical flow, shown in HSV color |
| Tracking | Ultralytics `model.track` with ByteTrack |
| Text recognition | Tesseract via `pytesseract` |

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `Tesseract OCR is required` | Install Tesseract and/or set `TESSERACT_CMD` |
| `Cannot open image` | Check the path; use quotes if it contains spaces |
| `Cannot open video` | Check the path, codec support, or webcam permissions |
| Windows do not open (headless or remote server) | Run on a machine with a display, or replace `cv2.imshow` / `plt.show` with file saving |
| Sample file not found | Add your own files to `inputs/` with the names above, or type a path |
| First YOLO run is slow | Weights are being downloaded; later runs are faster |
| Slow video processing | Disable YOLO tracking and OCR, or use a shorter clip |

## Notes

- All frames are resized to 640x480 before processing.
- Errors inside a module are caught and printed, so the menu keeps running.
- Face detection with Haar cascades works best on frontal, well-lit faces.

## License

Add your license here (for example, MIT).
