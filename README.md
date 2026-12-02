# Mariner Task

A collection of small Python task projects: a `pygame` game (Task 1) and a
computer-vision toolkit built with OpenCV, YOLOv8 and DeepFace (Task 2).

> This repository is **not** the DeepFace project. An earlier version of this
> README was DeepFace's own README by mistake; it has been replaced with
> documentation for what is actually in this repo. DeepFace is used here only
> as a library, in `Task2/age_gender.py` — see [Credits](#credits).

## Repository contents

```
Task1/
  mian.py               Floppy Ball game (pygame)
Task2/
  main.py               CV Toolkit Launcher (PySide6) — starts the tools below
  face_recogniton.py    Face detection on a video (YOLOv8 face model)
  face_tracking.py      Face detection over a second sample video
  age_gender.py         Age & gender estimation on video frames (DeepFace)
  counting.py           Object counting with YOLOv8 tracking
  toolkit.py            Image Toolkit GUI (PySide6 + OpenCV)
model/
  yolov8m-face.pt       YOLOv8 face-detection weights
  yolov8n.pt            YOLOv8n weights (used by counting.py)
data/
  test.mp4, test2.mp4, test3.mp4   Sample videos used by the Task 2 scripts
requirements.txt        Dependency list (the DeepFace stack — see Setup)
```

## Task 1 — Floppy Ball

`Task1/mian.py` is a Flappy Bird–style game written with `pygame`:

- Press **SPACE** to start and to flap.
- Fly through the gaps in the green pipes; each pipe passed adds 1 to the score.
- Hitting a pipe, the ceiling or the floor ends the game; press **SPACE** on
  the game-over screen to restart.

```bash
python Task1/mian.py
```

## Task 2 — CV Toolkit

`Task2/main.py` opens a small PySide6 window ("CV Toolkit Launcher") with one
button per tool. Each button launches the corresponding script as a separate
process. The tools can also be run directly.

| Tool | Script | What it does |
| --- | --- | --- |
| Face Recognition | `face_recogniton.py` | Runs the YOLOv8 face model (`model/yolov8m-face.pt`) over `data/test.mp4` and shows the annotated frames. Despite the file name, it performs face *detection*. |
| Face Tracking | `face_tracking.py` | Runs the same YOLOv8 face model over `data/test2.mp4` and displays the detections in a "Face Tracking" window. |
| Age & Gender | `age_gender.py` | Runs `DeepFace.analyze` (age, gender) on frames of `data/test2.mp4` and draws the estimated age and dominant gender over each detected face. |
| Counting | `counting.py` | Runs YOLOv8n (`model/yolov8n.pt`) with tracking on `data/test3.mp4`, counts unique track IDs seen, displays the running count, and prints the total when the video ends. |
| Toolkit | `toolkit.py` | "Image Toolkit" GUI: load an image (PNG/JPG/BMP) and convert it to grayscale, resize it to 30%, rotate it 90° clockwise, or apply a Gaussian blur. |

The video windows close when the video ends or when you press **x**.

```bash
python Task2/main.py
```

## Setup

You need Python and the dependencies. `requirements.txt` contains the
DeepFace dependency stack (TensorFlow, Keras, OpenCV, mtcnn, retina-face,
etc.) needed by `age_gender.py`:

```bash
pip install -r requirements.txt
```

Note: the other scripts also import packages that are **not** listed in
`requirements.txt`. Install them as well:

```bash
pip install ultralytics PySide6 pygame
```

The Task 2 scripts reference the sample videos and weights with paths
relative to the repository root (`data/...`, `model/...`), so run them from
the root of this repo.

## Credits

- [DeepFace](https://github.com/serengil/deepface) by Sefik Ilkin Serengil —
  used as a library for age and gender estimation in `Task2/age_gender.py`.
- YOLOv8 models via [Ultralytics](https://github.com/ultralytics/ultralytics);
  the face-detection weights are in `model/yolov8m-face.pt`.
