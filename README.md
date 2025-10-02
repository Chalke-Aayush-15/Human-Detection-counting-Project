# Human Detection & Counting using OpenCV (HOG + SVM)

This project detects and counts humans in **images**, **videos**, and **real-time webcam feeds** using the *Histogram of Oriented Gradients (HOG)* + *Support Vector Machine (SVM)* algorithm from OpenCV. It draws bounding boxes around detected humans and displays the **total count live on screen**.

---

## 🚀 Features

| Feature | Description |
|---------|------------|
| ✅ Image Processing | Detect people in static image files |
| ✅ Video Processing | Detect people from saved video files |
| ✅ Real-time Detection | Use your webcam (or external camera) for live detection |
| ✅ Output Recording | Optionally save annotated output as a video file |
| ✅ Keyboard Control | Press **Q** to terminate anytime |

---

## 🧠 Tech Stack

| Technology | Usage |
|------------|-------|
| Python 3.x | Main programming language |
| OpenCV | Human Detection (HOG + SVM) |
| Imutils | Smooth resizing & frame handling |
| Numpy | Array and image manipulation |

---

## 📂 Project Structure

```
Human-Detection-Project/
│── main.py              # Main script for detection
│── requirements.txt     # Libraries for installation
│── README.md            # Documentation (you are reading this!)
│── input/               # (Optional) Place input images/videos here
│── output/              # (Optional) Auto-save processed files here
```

---

## 🔧 Installation & Setup

1️⃣ **Clone or Download the Project**

```bash
git clone <repository-link>
cd Human-Detection-Project
```

2️⃣ **Install Dependencies**

```bash
pip install -r requirements.txt
```

✅ Done! You are ready to detect humans!

---

## ▶️ Execution Guide

### 1️⃣ Detect Humans from an Image

```bash
python main.py --image "image.jpg"
```

### 2️⃣ Detect Humans from a Video File

```bash
python main.py --video "input.mp4"
```

### 3️⃣ Real-Time Detection from Webcam

```bash
python main.py --camera true
```

### 4️⃣ Save Output to a Video

```bash
python main.py --video "input.mp4" --output "output.avi"
```

---

## ⚙️ Command Line Arguments Explained

| Argument | Description | Example |
|----------|-------------|---------|
| `--image`  | Input image path | `--image person.jpg` |
| `--video`  | Input video path | `--video street.mp4` |
| `--camera` | Use webcam input | `--camera true` |
| `--output` | Save result video | `--output result.avi` |

---

## 🛑 Exit Controls

Press **Q** anytime to close the window and stop execution.

---

## 📈 Future Improvements (Optional)

- 🔷 Add **YOLO / SSD / MobileNet** for higher accuracy
- 🔷 Integrate **people tracking (Sort / DeepSort)**
- 🔷 Create **Flask or Streamlit Web App Interface**

---

## 🤝 Contributing

Pull requests are welcome! Feel free to **fork and improve** this project.

---

## 📬 Contact

For help or suggestions, reach out!

> **Made with ❤️ using OpenCV**

