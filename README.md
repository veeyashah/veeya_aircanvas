Air Canvas – Draw Using Hand Gestures

Air Canvas is a **computer vision–based drawing application** that lets you draw in the air using **hand gestures captured through a webcam**.  
The project uses **MediaPipe** for real-time hand tracking and **OpenCV** for drawing and visualization.

---

## ✨ Features

- 🖐️ Real-time hand tracking using MediaPipe  
- ✍️ Draw in the air using your index finger  
- 🎨 On-screen color palette (Purple, Blue, Green, Yellow)  
- 🧽 Eraser mode to remove mistakes  
- 🤖 Gesture-based interaction  
  - ☝️ Index finger → Draw / Erase  
  - ✌️ Index + Middle finger → Select color  
- 🧹 Clear entire canvas with one keypress  
- 🔄 Live webcam feed with smooth canvas overlay  

---

## 🚀 How It Works

1. Show your hand to the webcam  
2. Raise **index finger only** to draw  
3. Raise **index + middle fingers** to select a color from the top palette  
4. Use **eraser mode** to clear parts of the drawing  
5. Press **C** to clear the canvas  
6. Press **Q** to quit the application  

---

## 📋 Requirements

- Python **3.10 / 3.11 / 3.12**
- Webcam
- Windows / macOS / Linux

### Libraries Used
- `opencv-python`
- `mediapipe`
- `numpy`

---

## 🔧 Installation

### 1️⃣ Clone the repository
```bash
git clone https://github.com/veeyashah/veeya_aircanvas.git
cd veeya_aircanvas
````

### 2️⃣ Create a virtual environment (recommended)

```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS / Linux
python3 -m venv venv
source venv/bin/activate
```

### 3️⃣ Install dependencies

```bash
pip install opencv-python mediapipe numpy
```

---

## 🎮 Usage

Run the program:

```bash
python veeya_aircanvas.py
```

> Ensure your webcam is connected and not in use by another application.

---

## 🕹️ Controls

| Gesture / Key               | Action           |
| --------------------------- | ---------------- |
| ☝️ Index finger up          | Draw             |
| ✌️ Index + Middle finger up | Select color     |
| 🖐️ All fingers down        | Stop drawing     |
| **C**                       | Clear canvas     |
| **Q**                       | Quit application |

---

## 🎨 Color Palette

* 🟣 Purple
* 🔵 Blue
* 🟢 Green
* 🟡 Yellow
* ⚫ Eraser (Black)

---

## 🛠️ Technical Overview

* **MediaPipe Hands** detects hand landmarks in real time
* Finger positions determine drawing or selection mode
* Drawings are stored on a virtual canvas
* Canvas is blended with the live camera feed
* Eraser works by drawing thick black strokes

---

## 📂 Project Structure

```
veeya_aircanvas/
│
├── veeya_aircanvas.py   # Main application file
├── README.md            # Project documentation
└── .gitignore
```


## 📝 License

This project is licensed under the **MIT License**.


# 👩‍💻 Author

**Veeya Shah**
GitHub: [https://github.com/veeyashah](https://github.com/veeyashah)



⭐ If you found this project helpful, consider giving it a star!


Just say the word 💖
```
