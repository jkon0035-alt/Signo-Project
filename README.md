# ✋ Signo

> Real-time ASL sign language detection over peer-to-peer video calls.

Signo bridges communication between sign language users and those who don't know ASL. As one person signs ASL letters, detected letters build into sentences transmitted live to the other person during a video call — no server processing, no latency.

**[Live Demo](https://asl-frontend-ochre.vercel.app)**

---

## Demo

Two people open the same link. One signs ASL letters — the other sees the detected sentence in real time alongside the video feed.

---

## How It Works

Webcam feed
↓
MediaPipe Hand Landmarker
extracts 21 hand landmarks
↓
TensorFlow.js neural network
classifies gesture → ASL letter
↓
Letter held for 1 second → confirmed
Letters accumulate into a sentence
↓
Sentence transmitted via WebRTC
data channel to remote peer
↓
Remote person sees sentence
overlaid on video call

Everything runs **client-side in the browser**. No video or landmark data ever leaves the user's device.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React, Vite |
| Hand Tracking | MediaPipe Hand Landmarker (JS) |
| ML Inference | TensorFlow.js |
| Video Calling | WebRTC (peer-to-peer) |
| Signalling | Socket.io |
| Backend | Node.js, Express |
| Deployment | Vercel (frontend), Railway (backend) |

---

## The Machine Learning Pipeline

The gesture classifier was built from scratch:

1. **Dataset** — 63,000+ ASL hand images across 29 classes (A–Z, space, del, nothing)
2. **Feature Extraction** — MediaPipe was run on every image to extract 21 hand landmark coordinates (x, y, z), producing a 63-feature vector per sample
3. **Model** — A 3-layer dense neural network trained on the extracted coordinates
   - Input: 63 landmark coordinates
   - Hidden layers: 128 → 64 neurons (ReLU activation)
   - Output: 29 classes (Softmax)
4. **Training** — Achieved **98% validation accuracy** after 20 epochs
5. **Deployment** — Model converted to TensorFlow.js format and served as a static asset — runs entirely in the browser

---

## Features

- 📹 Peer-to-peer video calling via WebRTC
- 🤚 Real-time ASL letter detection (A–Z)
- ⏱ 1-second hold confirmation to prevent false positives
- 📝 Sentence builder — detected letters accumulate into words
- 📡 Live sentence transmission to remote peer
- 👋 Swipe gesture to clear sentence
- 🌙 Dark / light mode
- 🔇 Mute and camera toggle controls
- ❓ Built-in help guide for new users

---

## Project Structure
signo/
├── frontend/          # React app
│   ├── src/
│   │   ├── App.jsx    # Main component — camera, detection, WebRTC
│   │   └── App.css    # Styles
│   └── public/
│       ├── asl_model_web/   # TensorFlow.js model
│       └── labels.json      # Class labels
└── backend/           # Signalling server
    └── index.js       # Socket.io signalling server

---

## Running Locally

**Backend**
```bash
cd backend
npm install
node index.js
```

**Frontend**
```bash
cd frontend
npm install
npm run dev
```

Update the socket URL in `App.jsx` to `http://localhost:3001` for local development.

---

## Known Limitations

- Letters with similar hand configurations (M, N, S) have lower accuracy due to overlapping landmark positions — a known challenge in static gesture recognition
- Dynamic signs involving movement (e.g. HELLO, THANK YOU) are not supported — the model classifies single frames, not sequences
- Detection accuracy varies with lighting conditions and hand size

---

## Future Improvements

- Word-level dynamic gesture recognition using LSTM/RNN for movement-based signs
- Dedicated confirmation gesture instead of timer-based confirmation
- Audio text-to-speech output for detected sentences
- Mobile optimisation

---

## Author

Built by **Jared Kong** as a 6-week intensive portfolio project demonstrating computer vision, machine learning, and real-time web communication.

- GitHub: [jkon0035-alt](https://github.com/jkon0035-alt)

---
