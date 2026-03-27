# 🎇 Gesture Controlled 3D Particles

A real-time interactive 3D particle system controlled entirely by **hand gestures** using your webcam. Built with **Three.js** + **MediaPipe Hands** — no installation required, runs in any modern browser.

![Preview](preview.png)

## ✨ Features

- 🎨 **6 unique particle templates** — switch between them with hand gestures
- 🤲 **Two-hand mode** — second hand orbits the scene and controls animation speed
- 🎙 **Audio reactive** — particles pulse to your voice or music (click the mic button)
- ⚡ **Velocity boost** — fast hand swipes cause a burst explosion
- 🌈 **Dynamic color** — hand X-position shifts the entire color palette
- 🤌 **Pinch to scale** — pinch thumb + index to expand or shrink the formation
- 💥 **Burst flash** — smooth flash effect every time you switch templates

## 🖐 Gesture Guide

| Gesture | Template |
|---------|----------|
| ✊ Fist (0 fingers) | Vortex / Tornado |
| ☝️ 1 finger | Fireworks explosion |
| ✌️ 2 fingers | Heart shape |
| 🤟 3 fingers | Saturn ring |
| 🖖 4 fingers | Flower / Petal sphere |
| 🖐 Open palm (5) | Galaxy spiral arms |

## 🚀 Run Locally

```bash
# Clone the repo
git clone https://github.com/kalidasan-2001/gesture-3d-particles.git
cd gesture-3d-particles

# Serve with Python (required — camera needs http://)
python -m http.server 8080

# Open in browser
# http://localhost:8080
```

> **Note:** Camera access requires a proper HTTP server — opening `index.html` directly as a `file://` URL will be blocked by the browser.

## 🛠 Tech Stack

- [Three.js r128](https://threejs.org/) — WebGL 3D rendering with custom GLSL shaders
- [MediaPipe Hands](https://developers.google.com/mediapipe/solutions/vision/hand_landmarker) — real-time hand landmark detection
- Web Audio API — microphone audio analysis
- Vanilla HTML/CSS/JavaScript — zero build step

## 📸 Controls

| Control | Action |
|---------|--------|
| Pinch (thumb + index) | Scale particles in/out |
| Hand X position | Shift color hue |
| Second hand Y | Control animation speed |
| Second hand X | Orbit / rotate scene |
| ⛶ button | Fullscreen |
| 📷 button | Save screenshot |
| 🎙 button | Enable audio reactivity |

## 📄 License

MIT
