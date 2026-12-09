# SkyPoint

![Python](https://img.shields.io/badge/Python-3.10-blue)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-green)
![MediaPipe](https://img.shields.io/badge/MediaPipe-Hand%20Tracking-orange)
![License](https://img.shields.io/badge/License-MIT-blue)

**SkyPoint** is a Python-based gesture-controlled virtual mouse. It uses a webcam and MediaPipe hand tracking to convert index-finger and hand gestures into cursor movement, left-clicks, drags, and right-clicks.

> [!NOTE]
> Camera access and automation permissions vary by operating system. SkyPoint requires a graphical desktop session supported by PyAutoGUI.

## Features

- Real-time tracking of MediaPipe's 21 hand landmarks
- Cursor movement using the index-finger tip
- Adaptive cursor smoothing with faster response for large movements
- Thumb-index pinch detection for left-clicking
- Pinch-and-hold gesture for dragging
- Pinky-up gesture for right-clicking
- On-screen hand visualization and gesture status
- Automatic cursor clamping to screen boundaries
- Support for a single-hand input mode

## Controls

| Gesture | Action |
|---|---|
| Move your index fingertip | Move the mouse cursor |
| Bring your thumb and index fingertip together | Perform a left-click |
| Hold the pinch for more than 0.5 seconds | Start dragging |
| Release the pinch | Stop dragging |
| Raise the pinky while closing the index, middle, and ring fingers | Perform a right-click |

## Requirements

- Python 3.10 or 3.11
- A webcam
- A desktop environment supported by PyAutoGUI
- Camera and input-control permissions

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/CharanBantumilli/SkyPoint.git
cd SkyPoint
```

### 2. Create a virtual environment

**Windows**

```powershell
python -m venv .venv
.venv\Scripts\activate
```

**macOS/Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

> [!IMPORTANT]
> `requirements.txt` contains `mediapipe-silicon`, which is intended for specific Apple silicon environments. It may not install on Windows or Linux. If installation fails, install the standard cross-platform dependencies instead:
>
> ```bash
> python -m pip install "opencv-python>=4.8" "mediapipe>=0.10" "pyautogui>=0.9"
> ```

## Usage

```bash
python SkyPoint.py
```

1. Allow webcam access if prompted.
2. Position one hand clearly in front of the webcam.
3. Move your index fingertip to control the cursor.
4. Pinch your thumb and index fingertip together to left-click.
5. Hold the pinch for more than 0.5 seconds to begin dragging.
6. Raise the pinky with the remaining fingers closed to right-click.
7. Close the OpenCV window or press `Ctrl+C` to exit.

## How It Works

1. OpenCV captures frames from the webcam and mirrors the image horizontally.
2. MediaPipe detects one hand and returns 21 normalized landmarks.
3. Landmark 8, the index-finger tip, is mapped from the webcam frame to desktop coordinates.
4. Exponential moving-average smoothing reduces cursor jitter.
5. The distance between landmarks 4 and 8 detects thumb-index pinches.
6. PyAutoGUI translates gestures into desktop mouse actions.

The pinch distance is calculated with normalized MediaPipe coordinates:

```python
pinch_dist = get_normalized_distance(hand, 4, 8)
```

- `4` — thumb tip
- `8` — index-finger tip

A pinch below `PINCH_THRESHOLD` triggers left-click handling. Holding that pinch for more than 0.5 seconds activates drag mode.

## Configuration

Adjust the constants near the top of `SkyPoint.py`:

| Parameter | Default | Description |
|---|---:|---|
| `SMOOTHING_FACTOR` | `0.15` | Lower values produce smoother movement with more lag; higher values respond faster |
| `PINCH_THRESHOLD` | `0.045` | Maximum normalized thumb-index distance considered a pinch |
| `CLICK_COOLDOWN` | `0.4` | Minimum seconds between left-click actions |

The webcam requests 1280×720 resolution at 30 FPS when supported by the camera driver.

> [!NOTE]
> `DRAG_THRESHOLD` is currently declared but is not used by the drag state machine. The active pinch duration for drag mode is fixed at 0.5 seconds in `SkyPoint.py`.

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

- Confirm that another application is not already using the camera.
- Grant camera permissions to the terminal or IDE running Python.
- If the default camera index is unavailable, change `cv2.VideoCapture(0)` to `cv2.VideoCapture(1)` or another installed camera index.

### Hand is not detected

- Improve lighting and remove strong backlighting behind the hand.
- Keep one hand fully visible and avoid rapid movement.
- Adjust `min_detection_confidence` or `min_tracking_confidence` in `SkyPoint.py` if detection is unreliable.

### Cursor movement is unstable

- Lower `SMOOTHING_FACTOR` for smoother movement.
- Increase `PINCH_THRESHOLD` if pinch gestures are difficult to trigger.
- Keep the camera and hand at a consistent distance.

### PyAutoGUI fails on macOS

- Grant your terminal or IDE Accessibility and Input Monitoring permissions.
- Restart the terminal or IDE after changing permissions.

### PyAutoGUI fails on Linux

- Run SkyPoint from a graphical desktop session.
- Headless environments and remote shells do not provide a desktop mouse target.
- Install required system dependencies if PyAutoGUI reports display or screenshot errors.

## Known Limitations

- Tracks at most one hand
- Requires stable lighting and a clear camera view
- Right-click detection depends on hand orientation and pose
- No scrolling or middle-button support
- The OpenCV preview window and webcam must remain available
- Gesture behavior may vary depending on screen size and camera resolution

## Contributing

1. Fork the repository.
2. Create a focused feature branch.
3. Test the changes with a webcam.
4. Open a pull request describing the changed gesture or behavior.

## License

This project is licensed under the MIT License. See [LICENSE](./LICENSE) for details.

## Author

**Charan Bantumilli**  
GitHub: [@CharanBantumilli](https://github.com/CharanBantumilli)
