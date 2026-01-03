# 🎨 Air Canvas - Draw in the Air with Hand Gestures
An interactive computer vision project that lets you draw in the air using hand gestures detected by your webcam. Built with Python, OpenCV, and MediaPipe.

![Python](https://img.shields.io/badge/Python-3.12-blue)
![OpenCV](https://img.shields.io/badge/OpenCV-4.12-green)
![MediaPipe](https://img.shields.io/badge/MediaPipe-0.10-orange)

## ✨ Features
- **Real-time hand tracking** using MediaPipe
- **Draw in the air** with your index finger
- **Color palette** with multiple colors (Purple, Blue, Green, Yellow)
- **Eraser mode** to clear mistakes
- **Two gesture modes:**
  - ☝️ Index finger only: Draw
  - ✌️ Index + Middle finger: Select color
- **Clear canvas** with a single keypress

## 🚀 Demo
Simply raise your index finger and start drawing! Use two fingers to select different colors from the palette at the top.

## 📋 Requirements
- Python 3.10, 3.11, or 3.12
- Webcam
- Windows/Mac/Linux

## 🔧 Installation

### 1. Clone the repository
```bash
git clone https://github.com/veeyashah/veeya_aircanvas.git
cd veeya_aircanvas
```

### 2. Create a virtual environment
```bash
# Windows
python -m venv venv
venv\Scripts\activate

# Mac/Linux
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies
```bash
pip install -r requirements.txt
```

Or install manually:
```bash
pip install mediapipe opencv-python numpy
```

## 🎮 Usage
Run the application:
```bash
python veeya_aircanvas.py
```

### Controls
| Gesture | Action |
|---------|--------|
| ☝️ **Index finger up** | Draw on canvas |
| ✌️ **Index + Middle finger up** | Select color from palette |
| 🖐️ **All fingers down** | Stop drawing |
| **C key** | Clear canvas |
| **Q key** | Quit application |

### Color Palette
- 🟣 Purple
- 🔵 Blue
- 🟢 Green
- 🟡 Yellow
- ⚫ Eraser (Black)

## 🛠️ How It Works
1. **Hand Detection**: MediaPipe detects hand landmarks in real-time
2. **Finger Tracking**: Tracks index and middle finger positions
3. **Gesture Recognition**: Identifies drawing vs selection mode
4. **Canvas Drawing**: Draws lines on a virtual canvas
5. **Color Selection**: Touch the color palette at the top to change colors

## 📂 Project Structure
```
veeya_aircanvas/
│
├── veeya_aircanvas.py    # Main application file
├── requirements.txt       # Python dependencies
├── README.md             # Project documentation
└── .gitignore            # Git ignore file
```

## 🐛 Troubleshooting

### Camera not opening
- Make sure no other application is using your webcam
- Try changing `cap = cv2.VideoCapture(0)` to `cap = cv2.VideoCapture(1)`

### MediaPipe errors
- Make sure you're using Python 3.10-3.12 (not 3.13+)
- Reinstall mediapipe: `pip uninstall mediapipe && pip install mediapipe`

### Slow performance
- Reduce camera resolution in the code
- Close other resource-intensive applications

## 🤝 Contributing
Contributions are welcome! Feel free to:

1. Fork the project
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License
This project is open source and available under the [MIT License](LICENSE).

## 👨‍💻 Author
**Veeya Shah**
- GitHub: [@veeyashah](https://github.com/veeyashah)

## 🙏 Acknowledgments
- [MediaPipe](https://google.github.io/mediapipe/) - Hand tracking solution
- [OpenCV](https://opencv.org/) - Computer vision library
- Inspired by virtual drawing applications


⭐ If you found this project helpful, please give it a star!
