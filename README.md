# Driver Drowsiness Detection

A Python computer-vision prototype that monitors a driver's face through a webcam and raises visual and audio alerts when prolonged eye closure or a combined eye-closure/yawning condition is detected.

> **Status:** Prototype. Detection thresholds are heuristic and have not been validated for road-safety use. Do not rely on this project as a driver-safety device.

## What it does

- Captures video from the default webcam using OpenCV.
- Uses MediaPipe Face Mesh landmarks to locate the eyes and lips.
- Calculates Eye Aspect Ratio (EAR) to estimate eye closure.
- Measures the distance between upper and lower lip landmarks.
- Displays detection messages and plays configurable alert sounds.
- Shows the elapsed time since the last recorded drowsiness or yawning event.

## Technology

- Python
- OpenCV
- MediaPipe
- NumPy
- SciPy
- Pygame

## Requirements

Use a Python environment compatible with the installed MediaPipe release. Install the dependencies:

```bash
python -m pip install opencv-python mediapipe numpy scipy pygame
```

## Run locally

1. Clone this repository.
2. Install the dependencies above.
3. Connect a working webcam.
4. Keep `CODE`, `BEEP_SOUND.mp3`, and `YAWN_SOUND.mp3` in the same directory.
5. In `CODE`, update the `YAWN_SOUND` and `BEEP_SOUND` paths to point to those local files. The current source contains a machine-specific Windows path.
6. Run the script:

```bash
python CODE
```

Press `q` in the video window to exit.

## Detection logic

The prototype uses configurable constants in the source:

| Constant | Purpose |
| --- | --- |
| `EAR_THRESHOLD` | Eye Aspect Ratio threshold |
| `LIP_THRESHOLD` | Lip-opening distance threshold |
| `CONSECUTIVE_FRAMES` | Number of consecutive frames required |

These values are experimental and may need calibration for camera position, lighting, face geometry, and frame rate.

## Current limitations

- Uses the default webcam device (`0`).
- Uses fixed thresholds rather than a calibrated or trained driver-specific model.
- Sound playback and landmark detection are prototype-level implementations.
- No automated test suite or measured accuracy results are included.
- A webcam-based prototype cannot establish whether a driver is safe to drive.

## Repository contents

- `CODE` — Python application source.
- `BEEP_SOUND.mp3` — drowsiness alert sound.
- `YAWN_SOUND.mp3` — yawning alert sound.

## Potential next steps

- Move configuration and asset paths into command-line arguments or a config file.
- Add dependency pinning and automated tests for the EAR calculation.
- Separate landmark processing, detection logic, and UI/audio handling into modules.
- Evaluate detection performance on a documented, representative dataset.

## License

No license has been specified. All rights remain with the respective rights holders unless a license is added.
