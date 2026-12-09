# SkyPoint

![Python](https://img.shields.io/badge/Python-3.10-blue)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-green)
![MediaPipe](https://img.shields.io/badge/MediaPipe-Hand%20Tracking-orange)
![License](https://img.shields.io/badge/License-MIT-blue)

SkyPoint is a gesture-controlled virtual mouse built with Python, OpenCV, and MediaPipe. It uses a webcam to track an index finger and hand gestures, converting them into cursor movement, clicks, dragging, and right-click actions.

> **Platform note:** Camera permissions and PyAutoGUI support vary by operating system.

## Features

- Real-time tracking of 21 MediaPipe hand landmarks
- Cursor control with the index fingertip
- Adaptive cursor smoothing with fast-movement response
- Thumb-index pinch detection for left clicks
- Pinch-and-hold support for dragging
- Pinky-up plus closed-finger gesture for right-clicking
- On-screen hand landmarks, cursor marker, instructions, and pinch distance
- Automatic screen-edge clamping

## Controls

| Gesture | Action |
|---|---|
| Move the index finger | Move the mouse cursor |
| Bring thumb and index fingertip together | Perform a left click |
| Hold the pinch for more than 0.5 seconds | Start dragging |
| Release the pinch | Stop dragging |
| Raise the pinky while closing the index, middle, and ring fingers | Perform a right click |

## Requirements

- Python 3.10 or 3.11 recommended
- A webcam
- A desktop environment supported by PyAutoGUI
- `pip` and virtual-environment support

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/CharanBantumilli/SkyPoint.git
cd SkyPoint
```

### 2. Create and activate a virtual environment

**Windows:**

```powershell
python -m venv .venv
.venv\Scripts\activate
```

**macOS/Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

> The `mediapipe-silicon` package is platform-specific and may not install on every Python or operating-system combination. If installation fails, install the standard packages:

```bash
python -m pip install "opencv-python>=4.8" "mediapipe>=0.10" "pyautogui>=0.9"
```

## Usage

```bash
python SkyPoint.py
```

1. Allow webcam access if prompted.
2. Position one hand clearly in front of the camera.
3. Move your index fingertip to control the cursor.
4. Pinch your thumb and index finger to click.
5. Hold the pinch for longer than 0.5 seconds to drag.
6. Close the webcam window or press `Ctrl+C` in the terminal to exit.

## How It Works

1. OpenCV captures and flips the webcam feed.
2. MediaPipe Hands detects one hand and identifies 21 landmarks.
3. The index fingertip is mapped to desktop screen coordinates.
4. Exponential moving-average smoothing reduces cursor jitter.
5. The normalized thumb-index distance detects left-click gestures.
6. PyAutoGUI translates detected gestures into desktop mouse actions.

The pinch distance is calculated from normalized MediaPipe landmark coordinates:

```python
pinch_dist = get_normalized_distance(hand, 4, 8)
```

- Landmark `4` is the thumb tip.
- Landmark `8` is the index-finger tip.

## Configuration

Adjust these values near the top of `SkyPoint.py`:

| Parameter | Default | Description |
|---|---:|---|
| `SMOOTHING_FACTOR` | `0.15` | Lower values move more smoothly but lag more; higher values respond faster. |
| `PINCH_THRESHOLD` | `0.045` | Maximum normalized thumb-index distance considered a pinch. |
| `DRAG_THRESHOLD` | `0.06` | Drag threshold value defined in the configuration. |
| `CLICK_COOLDOWN` | `0.4` | Minimum seconds between left-click actions. |

The webcam requests 1280×720 resolution and 30 FPS when supported by the camera driver.

## Project Structure

```text
SkyPoint/
├── SkyPoint.py       # Webcam capture, gesture recognition, and mouse control
├── requirements.txt  # Python dependencies
├── README.md         # Project documentation
├── LICENSE           # MIT license
└── .gitignore
```

## Troubleshooting

### Webcam cannot open

- Confirm another application is not already using the camera.
- Grant camera permissions to your terminal or Python environment.
- Try changing `cv2.VideoCapture(0)` in `SkyPoint.py` to another camera index, such as `1`.

### Hand is not detected

- Improve lighting and remove strong backlight behind the hand.
- Keep one hand fully visible and avoid overly fast movement.
- Adjust `min_detection_confidence` or `min_tracking_confidence` in `SkyPoint.py` if detection is unreliable.

### Cursor movement is unstable

- Reduce `SMOOTHING_FACTOR` for smoother but slightly slower movement.
- Increase `PINCH_THRESHOLD` if pinch gestures are difficult to trigger.

### PyAutoGUI fails on macOS or Linux

- macOS: enable Accessibility and Input Monitoring permissions for the terminal or IDE running Python.
- Linux: ensure a graphical desktop session is running; headless environments may not support mouse control.

## Limitations

- The current implementation tracks at most one hand.
- Gesture recognition depends on camera quality, lighting, and hand orientation.
- It does not include scrolling or middle-button actions.
- Right-click detection can be sensitive to hand pose and tracking confidence.

## Contributing

1. Fork the repository.
2. Create a focused feature branch.
3. Test changes with a webcam.
4. Open a pull request describing the gesture or behavior that changed.

## License

This project is licensed under the MIT License. See [LICENSE](./LICENSE) for details.

## Author

**Charan Bantumilli**  
GitHub: [@CharanBantumilli](https://github.com/CharanBantumilli)
