# CEC616 – Deep Learning & Computer Vision Exercises

Coursework and lab exercises for CEC616 (Deep Learning), covering classic computer vision and neural network fundamentals in Python.

## What's in here

- **Computer Vision with OpenCV & YOLO** — object detection, motion detection, face/eye detection, face blurring, document scanning, and a document shape detector built from scratch.
- **CNNs** — image classification on CIFAR-10, with callbacks for early stopping and learning-rate scheduling.
- **MediaPipe** — eye-blink detection and other landmark-based CV tasks.
- **Fundamentals** — data visualisation (Iris dataset) and other foundational notebooks.
- `PastQuestions/` — past exam questions for the course.
- `ctchito/` — a second pass of several of the above exercises.

## Tech stack

Python, Jupyter notebooks, OpenCV, TensorFlow/Keras, MediaPipe. See `requirements.txt` for exact dependencies.

## Running it

```bash
pip install -r requirements.txt
jupyter notebook
```

Then open any notebook under `scripts/` or `ctchito/` and run the cells. A few scripts (`shape_detector.py`, `object_counter.py`, `motion_detector.py`, `face_blur.py`, `doc_scanner.py`) are standalone Python files that can be run directly with `python <script>.py` — most expect a webcam or a sample image/video as input.

---

Developed by Nfor Nde Nyambi — https://nde.ndetek.com
