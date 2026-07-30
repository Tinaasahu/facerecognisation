# ◉ FaceID Studio — Professional Real-Time Face Recognition GUI

A modern, high-performance desktop application for real-time face detection, identity recognition, face enrollment, and gallery management built with **CustomTkinter**, **InsightFace**, **OpenCV**, and **Pillow**.

---

## ✨ Features

- 📡 **Live Face Recognition**: Real-time facial feature extraction and identity matching with live bounding box, key landmarks, identity label, confidence score, and FPS counter.
- ➕ **Face Enrollment**: Easily register new identities via real-time camera snapshot capture or bulk image file uploads.
- 📂 **Gallery Manager**: Interactive identity manager to view enrolled persons, inspect face photos, and manage identity records.
- ⚙️ **Configurable Settings**: 
  - Switch between recognition models (`buffalo_l`, `buffalo_s`, `antelopev2`).
  - Adjustable recognition confidence threshold (0.20 to 0.70).
  - Custom camera index selection (internal vs. external webcams).
  - Custom gallery directory paths.
- ⚡ **Cached Embeddings Engine**: Automatic caching mechanism (`gallery_cache.pkl`) that verifies directory file counts and timestamps for fast startup times.
- 🧵 **Multi-Threaded Execution**: Non-blocking background threads for model loading, embedding generation, and video capture to keep the GUI smooth and responsive.

---

## 🛠️ Technology Stack

- **GUI Framework**: [CustomTkinter](https://github.com/TomSchimansky/CustomTkinter) (Dark Mode UI)
- **Face Analysis**: [InsightFace](https://github.com/deepinsight/insightface) (`FaceAnalysis` engine)
- **Computer Vision**: OpenCV (`cv2`)
- **Image Processing**: Pillow (PIL) & NumPy

---

## 🚀 Getting Started

### Prerequisites

Ensure you have Python 3.8 or higher installed on your system.

### 1. Clone the Repository

```bash
git clone https://github.com/Tinaasahu/facerecognisation.git
cd facerecognisation
```

### 2. Create and Activate Virtual Environment

```bash
# On macOS / Linux:
python3 -m venv venv
source venv/bin/activate

# On Windows:
python -m venv venv
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install customtkinter opencv-python insightface pillow numpy
```

---

## 💻 Usage

Run the main application:

```bash
python face_gui.py
```

### Quick Workflow

1. **Load Model**: Click `⚡ Load Model` in the left sidebar to initialize the InsightFace model engine.
2. **Enroll Faces**: Navigate to `➕ Enroll Faces`, enter a person's name, start capture, and snap multiple angles (or upload photos).
3. **Build Gallery**: Click `🔨 Build Gallery` to process and encode face embeddings into the gallery index.
4. **Start Camera**: Navigate to `📡 Live Recognition` and click `▶ Start Camera` for real-time recognition.

---

## 📁 Repository Structure

```
.
├── face_gui.py             # Main application GUI & FaceEngine backend
├── gallery/                # Enrolled person subfolders containing face images
│   ├── Divyanshi Sahu/
│   └── Tina/
├── .gitignore              # Ignored files (venv, cache, temporary files)
└── README.md               # Project documentation
```

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.
