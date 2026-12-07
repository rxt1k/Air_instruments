# 🎵 Air Instruments

**Play musical instruments in the air using nothing but your hands and a webcam.**

Air Instruments is a browser-based virtual music experience that uses real-time hand tracking to let you play a Piano, Guitar, and Tabla/Drums without touching a physical instrument.

Move your fingers in front of your camera, select an instrument, and start making music!

## ✨ Features

- 🎹 **Virtual Piano** – Play 13 musical notes ranging from C4 to C5 using finger movements.
- 🎸 **Virtual Guitar** – Play six virtual strings with up to 12 fret positions.
- 🥁 **Virtual Tabla / Drums** – Play two virtual drums: Bayan and Dayan.
- ✋ **Hand Gesture Recognition** – Track hand and finger movements using your webcam.
- 👆 **Gesture-Based Selection** – Select or deselect instruments by hovering your index finger over the instrument selector.
- 🎧 **Synthesized Audio** – Sounds are generated in real time using the Web Audio API.
- 🖐️ **Two-Hand Tracking Support** – Detects up to two hands simultaneously.
- 🖥️ **Fullscreen Mode** – Enjoy an immersive, full-screen experience.
- 📱 **Responsive Interface** – Designed to adapt to desktop and mobile screen sizes.
- 🌑 **Minimal Dark UI** – A clean, futuristic interface with a terminal-inspired aesthetic.

## 🎮 How to Use

1. Open the application in a supported browser.
2. Click **START**.
3. Allow camera access when prompted.
4. Hold your index finger over an instrument card for approximately 850 milliseconds.
5. Once selected, move your fingers over the virtual instrument to play.
6. To deselect an instrument, hover over its card again.

### Gesture Controls

| Instrument | Hand Movement | Result |
|---|---|---|
| Piano | Move a fingertip downward over the keyboard | Play a musical note |
| Guitar | Move a fingertip downward over a string | Play a guitar note |
| Tabla | Move a fingertip downward over a drum | Play a drum sound |
| Instrument Selector | Hover index finger over a card | Select or deselect |

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Styling and responsive interface |
| JavaScript | Application logic and gesture interactions |
| MediaPipe Hands | Real-time hand landmark detection |
| Web Audio API | Real-time synthesized instrument sounds |
| HTML5 Canvas | Drawing virtual instruments and hand landmarks |
| WebRTC Camera API | Webcam access and video streaming |

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/air-instruments.git
```

### 2. Open the project

Navigate to the project folder.

```bash
cd air-instruments
```

### 3. Run the application

You can use the VS Code Live Server extension or Python's local HTTP server.

```bash
python -m http.server 8000
```

Open this address in your browser:

```text
http://localhost:8000
```

**Important:** Camera access requires HTTPS or localhost. Opening the HTML file directly may prevent webcam access.

## 📷 Camera Permissions

Air Instruments requires webcam access to detect hand movements.

- Use Google Chrome or another compatible modern browser.
- Allow camera permission when prompted.
- Make sure your webcam is connected and working.
- Keep your hands visible inside the camera frame.
- Use a well-lit environment for better tracking.

## 🔊 How Sound Works

The application generates instrument sounds directly in the browser using the **Web Audio API**.

- Piano uses layered oscillator tones.
- Guitar uses harmonic oscillator combinations.
- Tabla uses synthesized tones and filtered noise.

No external audio samples or physical instruments are required.

## 📌 Current Project Scope

The current version includes three playable instruments:

- Piano
- Guitar
- Tabla / Drums

Instrument selection, gesture recognition, virtual instrument rendering, and sound generation work directly in the browser.

There is no backend server or database required.

## 🔮 Future Improvements

- Real-time audio visualizations and particle effects.
- Music recording and playback.
- Two-hand gesture customization.
- Reverb, echo, and other audio effects.
- More virtual instruments such as flute, violin, and xylophone.
- Practice mode with guided songs.
- Adjustable gesture sensitivity and calibration.
- Customizable instrument sounds.

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome!

1. Fork the repository.
2. Create a new branch.
3. Make your changes.
4. Submit a pull request.

## 📄 License

This project is open for learning, experimentation, and further development. Add a license file to the repository if you want to specify formal reuse permissions.

---

**Made with ❤️ using JavaScript, MediaPipe, and Web Audio API.**

*No strings attached. Literally.* 🎶
