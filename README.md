# 🎭 Digital Mimic

Real-time facial expression detection in the browser that overlays matching emojis and bounding boxes over live webcam video.

Built for **PIXELPOETS** using [face-api.js](https://github.com/justadudewhohacks/face-api.js) with local pre-trained neural network weights.

## ✨ Features

- **Real-time face & expression detection** using `tinyFaceDetector` and `faceExpressionNet`
- **Multi-face tracking** across frames by nearest bounding-box center
- **Temporal expression smoothing** (`SMOOTHING_FRAMES = 3`) and confidence thresholding (`MIN_CONFIDENCE = 0.4`) to reduce flickering
- **Mirrored selfie video feed** with live bounding box and confidence readout
- **Client-side processing** — webcam frames and inference stay completely in your browser

## 😊 Supported Expressions

| Expression | Emoji |
| --- | :---: |
| Happy | 😊 |
| Sad | 😢 |
| Angry | 😠 |
| Fearful | 😱 |
| Disgusted | 🤢 |
| Surprised | 😮 |
| Neutral | 😐 |

## 📁 Project Structure

```text
.
├── models/
│   ├── face_expression_model-shard1
│   ├── face_expression_model-weights_manifest.json
│   ├── tiny_face_detector_model-shard1
│   └── tiny_face_detector_model-weights_manifest.json
├── README.md
└── web_face_emoji_project.html
```

## 🚀 Getting Started

Because the browser loads the model files from `./models` using `fetch`, you need to serve the project over HTTP rather than opening the HTML file directly via `file://`. (Browsers also require `localhost` or `https://` for `navigator.mediaDevices.getUserMedia` webcam access.)

1. Clone the repository:
   ```bash
   git clone https://github.com/GaneshkumarBenjarapu/Digital-Mimic---PIXELPOETS.git
   cd Digital-Mimic---PIXELPOETS
   ```

2. Start a local static server from the project root:
   ```bash
   # Using Python 3
   python3 -m http.server 8000
   ```
   *(Or with Node.js: `npx serve .`)*

3. Open the app in your browser:
   ```text
   http://localhost:8000/web_face_emoji_project.html
   ```

4. Click **▶ Start Webcam**, grant camera permission, and make an expression!

## ⚙️ Configuration

Inside `web_face_emoji_project.html`, you can tune the detection behavior via the constants at the top of the `<script>` block:

- `EMOJI_MAP` — Customize the emoji shown for each detected expression
- `MODEL_PATH` — Path to the `face-api.js` model directory (default: `'./models'`)
- `MIN_CONFIDENCE` — Minimum expression probability before falling back to `neutral` (default: `0.4`)
- `SMOOTHING_FRAMES` — Number of recent frames used for majority-vote smoothing (default: `3`)

## 🛠️ Tech Stack

- HTML5 `<video>` & `<canvas>` + CSS3 animations
- Vanilla JavaScript (ES6+)
- [face-api.js](https://github.com/justadudewhohacks/face-api.js) (loaded via jsDelivr CDN) with local quantized TensorFlow.js model weights

## 🔒 Privacy

All webcam video capture and facial expression inference happen locally inside your browser. No video frames or biometric data are uploaded to any server.
