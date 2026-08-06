# 📷 EUREKON

A Flask-based AI-powered image search web app that allows users to upload images and search them using natural language, colors, visual cues, and OCR.

---

## ✨ Features

* **⚡ Fast Multi-Image Upload:** Uploading dozens of images remains fast, and uploads return instantly.
* **🎨 Dominant Color Extraction:** Extracts base colors only.
* **🖼️ Vision-Based Classification:** Categorizes images (e.g., photo, screenshot, document).
* **🔍 Object & Visual Keyword Detection:** Detects visual keywords and objects.
* **🧠 Background OCR (EasyOCR):** Runs asynchronously; OCR is skipped for non-text images to save resources.
* **📊 OCR Progress Tracking:** Tracks status (`pending`, `running`, `done`, `skipped`, `failed`).
* **🔎 Natural Language Search:** Search via OCR text, colors, image type, and visual/OCR-derived keywords.

---

## 🧠 Background OCR Design (Important)

* OCR does **not** block uploads.
* A single background worker processes OCR jobs sequentially.
* OCR triggers only when image keywords indicate text (e.g., `document`, `screenshot`, `text-heavy`).
* Large images are downscaled before OCR to:
  * Reduce RAM usage
  * Improve OCR speed
  * Prevent memory crashes

### 📌 OCR Status Values
Each image tracks its OCR state:
* `pending` – Queued for OCR
* `running` – OCR in progress
* `done` – OCR completed successfully
* `skipped` – OCR skipped (not text-heavy)
* `failed` – OCR error

---

## 🚀 How It Works

1. **Upload:** Images are saved immediately. Vision, color, and object detection run in the foreground.
2. **Queue:** OCR runs in the background (only if keywords indicate text) and status updates in metadata.
3. **Search:** Search anytime; OCR results appear automatically once finished.

---

## 🛠️ Tech Stack

* **Backend:** Flask (Python)
* **OCR:** EasyOCR
* **Image Processing:** Pillow, NumPy
* **Frontend:** HTML, CSS, Vanilla JS
* **Storage:** JSON-based metadata (lightweight & fast)

---

## 📂 Project Structure

```text
eurekon/
├── app.py              # Flask server and background worker
├── metadata.json       # Lightweight storage system
├── requirements.txt    # Python dependencies
├── static/
│   ├── css/
│   │   └── style.css   # Frontend styling
│   └── js/
│       └── app.js      # Vanilla JS for uploads and search
└── templates/
    └── index.html      # Main application interface
```

---

## 💻 Quick Start

### 1. Clone the repository & navigate to the project
```bash
git clone https://github.com
cd eurekon
```

### 2. Set up virtual environment & install dependencies
```bash
python -bin/python3 -m venv venv
source venv/bin/activate  # On Windows use: venv\Scripts\activate
pip install -r requirements.txt
```

### 3. Run the application
```bash
python app.py
```
Open your browser and navigate to `http://127.0.0.1:5000`

---

## 🧪 Performance Notes

* Uploading dozens of images remains fast.
* OCR pipeline is memory-safe and non-blocking.
* Designed to scale cleanly without race conditions.

---

## 💤 Project Status

Background OCR pipeline implemented and stable. Further optimizations and UI enhancements coming next.
