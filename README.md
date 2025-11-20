# DeepFake Detector App 🎭

A demo web application for detecting potential deepfake videos using machine learning–based analysis and visual/audio consistency checks.

> ⚠️ Disclaimer: This project is for **research and educational purposes only**.  
> It does **not** guarantee 100% accurate detection and should not be used as a sole source of truth in critical situations.

---

## 🔍 Overview

The goal of this app is to provide a simple interface where a user can:

1. Upload a short video or image.
2. Run it through a deepfake detection pipeline.
3. See a **risk score** (e.g. 0–100) + explanation of which factors contributed to the decision.

Typical use cases:

- Educational demo on deepfakes
- Internal tools for content moderation experiments
- Showcasing machine learning + MLOps skills in a portfolio

---

## 🧠 Key Ideas Behind Detection

This project focuses on combining **several signals** rather than relying on a single model:

- Face and landmark extraction
- Frame-level artifact analysis
- Temporal consistency checks between frames
- Simple audio–video consistency features (optional in later version)
- Pre-trained deepfake detection model (e.g. on FaceForensics++ or similar datasets)

> In this repo we focus on the **pipeline structure and app integration**, not on training a SOTA model from scratch.

---

## 🛠 Tech Stack

**Backend & Detection**
- Python
- PyTorch / TensorFlow (choose one)
- OpenCV
- face-recognition / mediapipe (for face & landmarks)
- NumPy, Pandas

**Frontend / API**
- FastAPI or Flask (REST API)
- Streamlit or simple React/HTML frontend

**Other**
- Docker (optional)
- GitHub Actions (optional CI)
- Jupyter Notebooks for experiments (`/notebooks` folder)

---

## 📂 Project Structure

```text
deepfake-detector-app/
│
├── app/
│   ├── main.py              # FastAPI / Flask backend
│   ├── model_loader.py      # Loading pre-trained model
│   ├── inference.py         # Detection pipeline logic
│   ├── utils_video.py       # Frame extraction, preprocessing
│   └── config.py            # Config (thresholds, paths)
│
├── frontend/
│   ├── streamlit_app.py     # Simple UI OR
│   └── (React app)          # Optional separate frontend
│
├── models/
│   └── detector.pth         # Pre-trained detection weights (not included in repo)
│
├── notebooks/
│   ├── 01_explore_dataset.ipynb
│   ├── 02_train_baseline.ipynb
│   └── 03_evaluate_model.ipynb
│
├── tests/
│   └── test_inference.py
│
├── requirements.txt
└── README.md
