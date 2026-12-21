# YOLO Bottle Counting

A computer vision practice project for detecting, tracking and counting **green, red and yellow bottles in video** using YOLO11, ByteTrack, OpenCV and a Tkinter desktop interface.

**Repository:** `vision-bottle-counter-yolo`  
**Technology:** Python, YOLO11, ByteTrack, OpenCV, Tkinter  
**Visibility:** Public  

[Tiếng Việt — Hướng dẫn đầy đủ](README.vi.md) · [Practice plan](HUONG_DAN_LUYEN_THI.md)

## Features

- Video playback and object detection with an included trained checkpoint.
- Persistent ByteTrack IDs and class confirmation across frames.
- Counting-line logic to count tracked bottles by color.
- Desktop interface with start, stop, reset and CSV export.
- Scripts for extracting frames, preparing YOLO data and training a new model.

## Quick start (Windows)

Use the GitHub **Code** menu to copy the current clone URL, clone the repository, and open its root folder. Follow the environment and project-specific instructions below.

From a clone of the repository:

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe main.py
```

Use the local demo login described in the [Vietnamese guide](README.vi.md). This is a practice-only login implemented in the application, not an authentication system suitable for production.

Load the included sample [video](Video_Wine_Bottle/yellow_1.mp4). The application expects its model at `Train_hoten/wine_colors/weights/best.pt`.

## Pipeline

```mermaid
flowchart LR
    A[Video frame] --> B[YOLO11 detector]
    B --> C[ByteTrack]
    C --> D[Class confirmation]
    D --> E[Counting line]
    E --> F[Counts and CSV]
```

## Training workflow

1. Configure the source and frame step in [extract_frames.py](extract_frames.py).
2. Extract frames and annotate the three classes in YOLO format.
3. Prepare training/validation files and train the detector:

```bash
python extract_frames.py
python prepare_yolo_dataset.py
python train_model.py
```

The training script defaults to CPU and can download the YOLO11n base model. See `python train_model.py --help` for training options. The current data split uses the earlier 80% and later 20% of frames within each class. For generalization claims, use additional independent capture sessions or videos for testing.

## Repository structure

| Path | Purpose |
| --- | --- |
| [main.py](main.py) | Tkinter entry point |
| [app_ui.py](app_ui.py) | Interface layout and display |
| [app_actions.py](app_actions.py) | Video, inference, tracking, counting and export |
| [dataset_raw/](dataset_raw/) | Labeled training source |
| [Train_hoten/](Train_hoten/) | Selected training artifacts |
| [prepare_yolo_dataset.py](prepare_yolo_dataset.py) | Train/validation dataset creation |
| [train_model.py](train_model.py) | YOLO training command |

## Limitations

This is a learning/demo application, not a validated factory counting system. The included checkpoint and sample video do not establish real-world accuracy; independent tests must cover occlusion, lighting, speed and class confusion. SQL Server integration is not implemented; the application marks an integration point in `save_record()`.

Do not commit additional restricted video, confidential imagery or production credentials.

## Verification checklist

Check one bottle crossing once, temporary occlusion, reversed motion and multiple colors; compare per-color counts with manual annotations on independent video.

These are recommended verification steps, not a claim that this README update executed builds, tests or device integration. Record the environment, inputs and observed results before relying on the project.

## License and attribution

No root-level license file was found during this review. Do not assume permission to redistribute; retain original credits and check licenses in nested projects, external libraries and assets.
