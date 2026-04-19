# AI-Based Construction Helmet Monitoring (End-to-End)

This project builds a complete AI safety monitoring pipeline for construction sites:

- Detect workers in real time using YOLO.
- Verify helmet compliance.
- Trigger instant alert (PC beep + optional Arduino buzzer/light) when violation is found.
- Prepare custom dataset and train your own YOLO model.

## 1) Project Structure

```
Minor Project/
├── start.py
├── requirements.txt
├── README.md
├── configs/
│   └── dataset.yaml
├── safety_monitor/
│   ├── __init__.py
│   ├── app.py
│   ├── alerts.py
│   └── detector.py
├── scripts/
│   ├── prepare_yolo_dataset.py
│   └── train_yolo.py
└── arduino/
    └── helmet_alert/
        └── helmet_alert.ino
```

## 2) Installation

From project root:

```bash
pip install -r requirements.txt
```

## 2.1) One-Click Run (No Command Typing)

For classroom/project viva demo, just double-click launcher files:

- `run_demo.bat` → quick demo mode using laptop camera and YOLO test model
- `run_real_model.bat` → real helmet compliance mode using `models/helmet.pt`

This avoids typing commands in terminal. Press `q` in video window to stop.
If your default camera is not correct, run `run_real_model.bat 1` or `run_demo.bat 1` to use camera index `1`.

## 3) Dataset Preparation (Custom Training)

If you already have YOLO label files (`.txt`) and images:

```bash
python scripts/prepare_yolo_dataset.py --images-dir raw/images --labels-dir raw/labels --output-dir dataset
```

This creates:

- `dataset/images/train`, `dataset/images/val`, `dataset/images/test`
- `dataset/labels/train`, `dataset/labels/val`, `dataset/labels/test`

Edit `configs/dataset.yaml` if your class names or paths are different.

## 4) Train Helmet Model

```bash
python scripts/train_yolo.py --data configs/dataset.yaml --model yolov8n.pt --epochs 50 --imgsz 640
```

After training, best weights will be available in:

- `runs/helmet/<experiment>/weights/best.pt`

Copy or rename best weights to `models/helmet.pt` (or pass explicit model path at runtime).

## 5) Real-Time Monitoring

### Polished UI + Performance (New)

The monitor now includes a production-style HUD with:

- live FPS and inference latency
- source and mode information
- warning banner when no-helmet violation is detected
- smoother performance via resized inference and frame-skipping

Useful runtime flags:

- `--infer-size 512` (faster inference on CPU)
- `--process-every-nth 2` (run model every 2nd frame)
- `--status-interval 1.5` (terminal status print interval)
- `--show-all-detections` (draw all detected classes)

Launchers (`run_demo.bat`, `run_real_model.bat`) are preconfigured with these defaults.

### Webcam input

```bash
python start.py --model models/helmet.pt --source 0
```

### Video file input

```bash
python start.py --model models/helmet.pt --source demo_video.mp4
```

### Save evidence images for violations

```bash
python start.py --model models/helmet.pt --source 0 --save-violations --evidence-dir evidence
```

Press `q` to exit.

## 6) External Buzzer/Light (Arduino)

1. Upload `arduino/helmet_alert/helmet_alert.ino` to Arduino.
2. Connect buzzer to pin `8`, LED to pin `13` (or adjust sketch).
3. Run monitor with serial port:

```bash
python start.py --model models/helmet.pt --source 0 --serial-port COM3 --baud-rate 9600
```

When violation occurs, Python sends `ALERT` over serial and Arduino triggers buzzer/light.

## 7) Model Class Logic Supported

This app supports two model styles:

1. **Direct no-helmet class model**
   - Classes include: `no_helmet`
2. **Person + helmet class model**
   - Classes include: `person`, `helmet`
   - Violation inferred when helmet is not present in person head region

Default class names can be changed with:

- `--person-class`
- `--helmet-class`
- `--no-helmet-class`

## 8) Logs and Output

- Alert log file: `logs/alerts.log`
- Optional evidence images: `evidence/`

## 9) Common Issues

- `No module named cv2` → install dependencies from `requirements.txt`
- Camera not opening → check `--source` value and camera permissions
- Wrong class mapping → set correct class names via CLI arguments

## 10) Camera Health Check

If the camera window opens but the frame is black/dark, run:

```bash
camera_test.bat
```

This prints whether the webcam is opened, whether frames are being received, and whether the feed is dark. If it reports `dark_feed`, check:

- laptop privacy shutter / camera cover
- room lighting
- another app using the camera (Zoom, Teams, browser tabs)
- Windows camera permissions
# real-time-helmet-detection-system
# real-time-helmet-detection-system
# real-time-helmet-detection-system
# real-time-helmet-detection-system
# real-time-helmet-detection-system-
# real-time-helmet-detection-system-
# real-time-helmet-detection-system-
# real-time-helmet-detection-system-
# real-time-helmet-detection-system-
# real-time-helmet-detection-system-
# AI-Based-Construction-Safety-Monitoring-System
# AI-Based-Construction-Safety-Monitoring-System
# AI-Based-Construction-Safety-Monitoring-System
# AI-Based-Construction-Safety-Monitoring-System
