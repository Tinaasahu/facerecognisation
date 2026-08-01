# ◉ FaceID Studio — Real-Time Face Recognition Desktop Application

![Python Version](https://img.shields.io/badge/Python-3.8%2B-blue?style=for-the-badge&logo=python&logoColor=white)
![UI Framework](https://img.shields.io/badge/UI-CustomTkinter-007ACC?style=for-the-badge)
![Engine](https://img.shields.io/badge/Engine-InsightFace-FF6F00?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

A modern, high-performance desktop application for real-time facial detection, identity recognition, face enrollment, and gallery management. Built with **CustomTkinter** for a sleek dark UI, **InsightFace** (`FaceAnalysis`) for deep learning feature extraction, **OpenCV** for camera feeds, and **Pillow** for dynamic image processing.

---

## 📸 Overview & Key Features

**FaceID Studio** provides a complete end-to-end workflow for managing biometric identity recognition directly from your desktop with low latency and real-time visualization.

### ✨ Highlights

- 📡 **Real-Time Live Recognition**: High-FPS video stream analyzing camera feeds with bounding boxes, facial landmark keypoints visualization, identity matching labels, confidence scores (%), and live performance metrics (FPS counter, detected face count, identity totals).
- ➕ **Flexible Face Enrollment**: Register new identities through multi-angle live camera snapshot streams or bulk local photo imports (`.jpg`, `.png`, `.bmp`). Includes a real-time thumbnail gallery preview.
- 📂 **Interactive Gallery Manager**: View enrolled identity profiles, inspect full image grids, and delete identity records with automated filesystem synchronization.
- ⚡ **Cached Embedding Engine**: Signature-based cache (`gallery_cache.pkl`) tracking file counts and modification timestamps (`latest_mtime`) for instant app startup without re-calculating identity vectors.
- ⚙️ **Configurable Recognition Parameters**:
  - Choice of recognition models (`buffalo_l`, `buffalo_s`, `antelopev2`).
  - Adjustable similarity confidence threshold slider (0.20 to 0.70, default `0.40`).
  - Customizable camera index selection (internal webcams vs. external USB cameras).
  - Custom gallery directory selection.
- 🧵 **Multi-Threaded Execution**: Asynchronous background workers for model loading, embedding generation, and live camera loops to ensure a smooth, non-blocking UI.

---

## 🛠️ Technology Stack

| Component | Technology / Library | Description |
| :--- | :--- | :--- |
| **GUI Framework** | [CustomTkinter](https://github.com/TomSchimansky/CustomTkinter) | Modern dark-mode UI with custom navigation, stat cards, and controls |
| **Face Analysis Engine** | [InsightFace](https://github.com/deepinsight/insightface) | State-of-the-art face detection & embedding generation (`FaceAnalysis`) |
| **Computer Vision** | OpenCV (`cv2`) | Video stream capture, bounding box rendering, and image processing |
| **Image Handling** | Pillow (PIL) & NumPy | Image format transformations, array math, and UI thumbnail generation |
| **Persistence** | Pickle & Pathlib | Embedded feature storage and automated gallery cache invalidation |

---

## 📂 Repository Structure

```
.
├── face_gui.py             # Main application GUI & FaceEngine backend
├── gallery/                # Enrolled identity directory containing face photos
│   ├── Divyanshi Sahu/     # Sample enrolled person folder
│   ├── Tina/               # Sample enrolled person folder
│   └── gallery_cache.pkl   # Generated embedding cache & metadata signature
├── .gitignore              # Ignored files (venv, caches, OS files)
└── README.md               # Project documentation
```

---

## 🚀 Getting Started

### Prerequisites

- **Python**: Version 3.8 or higher.
- **Webcam**: Built-in camera or external USB camera.

### 1. Clone the Repository

```bash
git clone https://github.com/Tinaasahu/facerecognisation.git
cd facerecognisation
```

### 2. Set Up Virtual Environment

```bash
# On macOS / Linux:
python3 -m venv venv
source venv/bin/activate

# On Windows:
python -m venv venv
venv\Scripts\activate
```

### 3. Install Required Dependencies

```bash
pip install customtkinter opencv-python insightface pillow numpy
```

> **Note for ONNX Runtime**: InsightFace relies on `onnxruntime`. If running on CPU, `onnxruntime` will be automatically installed. For GPU acceleration (CUDA), install `onnxruntime-gpu`.

---

## 💻 Operating Workflow

Run the application:

```bash
python face_gui.py
```

### Step-by-Step Usage Guide

```mermaid
flowchart LR
    A[⚡ Load Model] --> B[➕ Enroll Faces / Upload Photos]
    B --> C[🔨 Build Gallery]
    C --> D[▶ Start Live Camera]
```

1. **⚡ Load Model**: Click **Load Model** in the sidebar to initialize the InsightFace detection engine (`buffalo_l` default). *First-time run downloads pre-trained weights (~300 MB).*
2. **➕ Enroll Persons**:
   - Navigate to the **Enroll Faces** tab.
   - Enter the target person's name (e.g., `John Smith`).
   - Click **📷 Start Capture** and take multiple snapshots with **📸 Snap**, or click **📁 Upload Photos** to select existing files.
3. **🔨 Build Gallery**: Click **Build Gallery** in the sidebar to process all enrolled face images, compute L2-normalized embeddings, and write `gallery_cache.pkl`.
4. **📡 Live Recognition**: Go to **Live Recognition** and click **▶ Start Camera** to begin real-time recognition.
5. **📂 Gallery Management**: Visit **Gallery** to review identity cards, view sample photos, or delete records.

---

## ⚙️ Configuration & Performance Tuning

### Recognition Models

| Model | Accuracy | Average Speed (FPS) | Recommended Use Case |
| :--- | :--- | :--- | :--- |
| `buffalo_l` *(Default)* | High | ~3 - 10 FPS | High-accuracy verification & desktop setups |
| `buffalo_s` | Moderate | ~6 - 15 FPS | Faster processing on lower-spec hardware |
| `antelopev2` | High | ~3 - 8 FPS | Alternative high-precision recognition model |

### Confidence Threshold Guidelines

| Threshold | Mode | Sensitivity | Description |
| :---: | :---: | :---: | :--- |
| `0.30` | Lenient | High Recall | Useful in low-light or varying angles, higher chance of false positives. |
| `0.40` | Balanced | Standard | **Recommended default** balancing accuracy and distance sensitivity. |
| `0.55+` | Strict | Low False Positives | Best for high-security environments requiring exact matching. |

---

## 🔧 Architecture & Engine Details

### Embedding & Vector Normalization (`FaceEngine`)
1. **L2 Normalization**: Raw 512-dimensional embeddings extracted by InsightFace are normalized using $L2$ vector norm:
   $$\hat{v} = \frac{v}{\|v\|_2 + \epsilon}$$
2. **Mean Representation**: For each person in the gallery, embeddings from all captured face photos are aggregated via mean pooling and re-normalized to form a single representative vector:
   $$E_{\text{person}} = \text{L2Normalize}\left(\frac{1}{N} \sum_{i=1}^{N} \hat{v}_i\right)$$
3. **Cosine Matching**: Live frame face embeddings are matrix-multiplied against the gallery embedding matrix $G$ to determine maximum similarity:
   $$\text{Sim}(e, G) = G^T e$$

---

## 🐛 Troubleshooting

- **Model Download Failures**: Ensure an active internet connection when running `Load Model` for the first time.
- **Camera Access Issues**: Check camera index in **Settings** (change `0` to `1` or `2` for external webcams). On macOS, verify camera permissions under System Preferences > Privacy & Security.
- **Embedding Cache Reset**: Click **Build Gallery** at any time to force recalculation of embeddings if images were added or modified directly on disk.

---

## 📄 License

Distributed under the **MIT License**. See `LICENSE` for details.

