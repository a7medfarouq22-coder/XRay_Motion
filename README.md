# 3D X-Ray

**Created by Ahmed Farouk**

A real-time "X-ray" effect for your webcam or a video. It tracks your face, hands and body, then draws a 3D skull and arm bones inside scan windows that you create by pinching or dragging.

![Preview](preview.png)

## Features

- 3D skull that follows head rotation and jaw movement
- Arm and wrist bones that follow your pose
- Scan windows controlled by hand gestures or the mouse
- Works with a live camera or a video file

## Installation

```bash
pip install -r requirements.txt
```

## Usage

```bash
python xray.py            # default camera
python xray.py video.mp4  # video file
```

On Windows, you can double-click `Start.cmd`, or drag a video onto `Demo.cmd`.

## Controls

| Input | Action |
|---|---|
| Pinch or left drag | Create, move or resize a scan window |
| Fist | Stop the current hand drag |
| Right click | Remove the last window |
| `G` | Turn gestures on or off |
| `R` | Reset |
| `U` | Undo |
| `C` | Clear all windows |
| `F` | Fullscreen |
| `ESC` / `Q` | Exit |

Gestures are off by default when playing a video file. Press `G` to turn them on.

## Credits

- Skull model: BodyParts3D, © The Database Center for Life Science, licensed under CC BY 4.0 (adapted)
  https://creativecommons.org/licenses/by/4.0/
- Face, hand and pose tracking: [MediaPipe](https://github.com/google-ai-edge/mediapipe)

## License

Copyright (c) 2026 Ahmed Farouk. See [LICENSE](LICENSE) for details.
The license covers the project code. Third-party models keep their own licenses.
