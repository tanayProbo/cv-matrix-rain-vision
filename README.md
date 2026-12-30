# CV Matrix Rain Vision

![OpenCV](https://img.shields.io/badge/OpenCV-4.8%2B-5C3EE8?logo=opencv&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)
[![Live Demo](https://img.shields.io/badge/Live_Demo-GitHub_Pages-00C853?logo=github)](https://tanayprobo.github.io/cv-matrix-rain-vision/)

> **Transforms live silhouettes and edges into cascading Matrix digital rain.**

Category: **Optical Effects & AR**

## Features

- Real-time Canny + luminance masking modulated onto falling character columns
- Glowing white heads with decaying emerald trails
- Multiple tint themes (classic green, amber, cyan)
- Smooth real-time frame blending


## Live Web Deployment

Run directly in your browser (webcam, image upload, or built-in animated demo — zero install):

👉 **https://tanayprobo.github.io/cv-matrix-rain-vision/**

## Installation

```bash
git clone https://github.com/tanayProbo/cv-matrix-rain-vision.git
cd cv-matrix-rain-vision
pip install -r requirements.txt
```

## Usage

Run with live webcam:

```bash
python main.py
```

Run with an image or video file:

```bash
python main.py --input path/to/video_or_image
```

Run in built-in synthetic demo mode (no webcam required):

```bash
python main.py --demo --save-frame output.png --max-frames 30
```

## Controls

- `t`: Cycle color theme (green / cyan / amber)
- `q` or `Esc`: Quit
- `s`: Save a snapshot PNG

## Tech Stack

- Python 3
- OpenCV (`cv2`)
- NumPy

## License

MIT © 2026 [tanayProbo](https://github.com/tanayProbo)
