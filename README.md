# EduMind+ — Emotional-AI Learning Assistant

**Tagline:** Adaptive learning that understands how you *feel* and teaches the way you need.

---

## Project Summary

EduMind+ is a web application that uses on-device webcam emotion recognition and optional voice-tone analysis to adapt study content in real time. It personalizes difficulty, pace, motivational messaging, and micro-lessons based on the learner's detected emotional state (e.g., confused, bored, frustrated, focused). The project highlights AI + 5G-ready architecture and is ideal for hackathons, portfolios, or startup prototypes.

---

## Why this stands out

* Combines real-time affective computing with adaptive learning.
* Strong demo potential: webcam emotion detection + instant content adjustment.
* Practical benefits: improved student engagement and personalized pacing.
* Great hackathon fit for themes like Quality Education + AI + 5G.

---

## Features

* Real-time webcam emotion detection (happy, neutral, sad, angry, surprised, disgusted, fearful, tired) using **face-api.js** (runs in browser — no server upload).
* Voice-tone (optional) sentiment detector using browser microphone and a simple server-side ML endpoint (optional).
* Adaptive content engine: chooses easier/harder questions, breaks content into micro-lessons, or serves motivational messages.
* Session analytics: stores emotion timeline, progress, and recommendations in SQLite (Flask backend).
* PDF export of study session and recommendations.
* Privacy-first: all webcam emotion detection runs locally in-browser by default; user opt-in for uploading any data.

---

## Tech stack

* Frontend: HTML5, CSS (Tailwind-like utility or simple CSS included), JavaScript (ES6), face-api.js
* Backend (optional): Flask (Python) + SQLite for persistence
* Model libraries: face-api.js (browser), optional simple python sentiment model for voice (example uses `librosa` + `sklearn` — placeholder)
* Hosting: Any static host for frontend; Heroku/Render/Vercel for backend (if used)

---

## GitHub repo structure (recommended)

```
edumind-plus/
├─ README.md
├─ LICENSE
├─ frontend/
│  ├─ index.html
│  ├─ styles.css
│  ├─ app.js
│  └─ models/ (face-api.js models - note: not committed; fetch at runtime)
├─ backend/ (optional)
│  ├─ app.py
│  ├─ requirements.txt
│  └─ db.sqlite3
├─ slides/ (pptx or pdf export)
└─ demo/ (demo script, video storyboard)
```

---

## Frontend (Single-page) — `frontend/index.html`

This file includes:

* Webcam preview
* Emotion detection using face-api.js
* A simple content panel that adapts when emotion changes

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>EduMind+ — Emotional AI Learning</title>
  <link rel="stylesheet" href="styles.css">
  <script defer src="https://unpkg.com/face-api.js"></script>
  <script defer src="app.js"></script>
</head>
<body>
  <div class="container">
    <header>
      <h1>EduMind+</h1>
      <p class="tag">Adaptive learning that responds to how you feel</p>
    </header>

    <main>
      <section class="left">
        <div class="video-wrap">
          <video id="video" autoplay muted playsinline></video>
          <canvas id="overlay"></canvas>
        </div>
        <div class="emotion-box">
          <strong>Detected:</strong> <span id="emotion">—</span>
        </div>
      </section>

      <section class="right">
        <div id="content-card" class="card">
          <h2 id="lesson-title">Micro-lesson: Simple Algebra</h2>
          <p id="lesson-body">Solve this: 2x + 5 = 15. What is x?</p>
          <div id="actions">
            <button id="show-hint">Show Hint</button>
            <button id="next-q">Next Question</button>
          </div>
          <div id="adaptive-note" class="note">Waiting for emotion detection...</div>
        </div>

        <div class="analytics card">
          <h3>Session timeline</h3>
          <ul id="timeline"></ul>
        </div>
      </section>
    </main>

    <footer>
      <small>EduMind+ • Privacy-first prototype • MIT License</small>
    </footer>
  </div>
</body>
</html>
```

---

## Frontend CSS — `frontend/styles.css`

```css
:root{--bg:#f7fbff;--card:#ffffff;--accent:#3b82f6;--muted:#6b7280}
*{box-sizing:border-box}
body{font-family:Inter,system-ui,Segoe UI,Roboto,Helvetica,Arial; background:var(--bg); color:#111; margin:0}
.container{max-width:1100px;margin:24px auto;padding:20px}
header h1{margin:0;font-size:28px}
main{display:flex;gap:20px;margin-top:18px}
.left{flex:1}
.right{flex:1}
.video-wrap{position:relative;width:100%;height:360px;background:#000;border-radius:8px;overflow:hidden}
video{width:100%;height:100%;object-fit:cover}
canvas{position:absolute;left:0;top:0}
.card{background:var(--card);padding:16px;border-radius:10px;box-shadow:0 6px 18px rgba(20,20,50,0.05)}
.emotion-box{margin-top:8px}
.note{margin-top:10px;color:var(--muted)}
.analytics{margin-top:14px}
button{padding:8px 12px;border-radius:8px;border:1px solid #ddd;background:#fff;cursor:pointer}
button:hover{box-shadow:0 6px 12px rgba(0,0,0,0.04)}
footer{margin-top:18px;color:var(--muted)}

@media(max-width:900px){main{flex-direction:column}}
```

---

## Frontend JS — `frontend/app.js`

This script loads the face-api.js models from a CDN (or local `models/` folder), uses the webcam to detect face expressions, and updates UI and adaptive engine.

```javascript
const video = document.getElementById('video');
const overlay = document.getElementById('overlay');
const emotionLabel = document.getElementById('emotion');
const timelineEl = document.getElementById('timeline');
const adaptiveNote = document.getElementById('adaptive-note');

async function setupCamera(){
  try{
    const stream = await navigator.mediaDevices.getUserMedia({video:{width:640}, audio:false});
    video.srcObject = stream;
    return new Promise(resolve=> video.onloadedmetadata = resolve);
  }catch(e){
    alert('Failed to access camera. Please allow camera permission.');
    console.error(e);
  }
}

async function loadModels(){
  await faceapi.nets.tinyFaceDetector.loadFromUri('/models');
  
}

function pickDominantExpression(expressions){
  // expressions object e.g. {happy:0.8, neutral:0.1, ...}
  let max = 0; let label = 'neutral';
  for(const e in expressions){ if(expressions[e] > max){ max = expressions[e]; label = e; } }
  return {label, score: max};
}

const sessionTimeline = [];

async function start(){
  await loadModels();
  const canvas = faceapi.createCanvasFromMedia(video);
  overlay.width = video.videoWidth;
  overlay.height = video.videoHeight;
  document.querySelector('.video-wrap').appendChild(canvas);
  const displaySize = { width: video.videoWidth, height: video.videoHeight };
 

  setInterval(async ()=>{
    const detections = await faceapi.detectSingleFace(video, new faceapi.TinyFaceDetectorOptions()).withFaceExpressions();
    const ctx = canvas.getContext('2d');
    ctx.clearRect(0,0,canvas.width,canvas.height);
    if(detections){
      const resized = faceapi.resizeResults(detections, displaySize);
      faceapi.draw.drawDetections(canvas, resized);
      const dom = pickDominantExpression(detections.expressions);
      emotionLabel.textContent = `${dom.label} (${(dom.score*100).toFixed(0)}%)`;
      sessionTimeline.push({time: Date.now(), emotion: dom.label});
      updateTimelineUI(dom.label);
      adaptContent(dom.label);
    }
  }, 900);
}

function updateTimelineUI(label){
  const li = document.createElement('li');
  const t = new Date();
  li.textContent = `${t.toLocaleTimeString()} — ${label}`;
  timelineEl.prepend(li);
  if(timelineEl.children.length>10) timelineEl.removeChild(timelineEl.lastChild);
}

function adaptContent(emotion){
  if(emotion === 'sad' || emotion === 'angry' || emotion === 'fearful'){
    note.textContent = 'You seem discouraged — switching to a quick 2-min revision and a positive hint.';
    // change lesson to micro-revision
    document.getElementById('lesson-body').textContent = 'Quick recap: What is the distributive property? Give an example.';
  } else if(emotion === 'happy' || emotion === 'surprised'){
    note.textContent = 'Nice! You look confident — next challenge unlocked.';
    document.getElementById('lesson-body').textContent = 'Challenge: Solve 3x - 4 = 11. Find x.';
  } else if(emotion === 'neutral' || emotion === 'disgusted' || emotion === 'tired'){
    note.textContent = 'Let\'s take it steady — short hint added.';
    document.getElementById('lesson-body').textContent = 'Hint: isolate x by moving constants to the other side.';
  }
}

start();
```

**Notes:**

* `models/` should contain face-api.js model files; in production you can host them on the same server or fetch via CDN.
* This example keeps everything local — no image data leaves the browser.

---

## Optional Backend — Flask (for persistence & voice analysis)

### `backend/app.py`

```python
from flask import Flask, request, jsonify, send_from_directory
import sqlite3
from datetime import datetime

app = Flask(__name__, static_folder='../frontend', static_url_path='/')

DB = 'db.sqlite3'

def init_db():
    conn = sqlite3.connect(DB)
    c = conn.cursor()
    c.execute('''CREATE TABLE IF NOT EXISTS sessions (id INTEGER PRIMARY KEY, start_time TEXT)''')
    c.execute('''CREATE TABLE IF NOT EXISTS emotions (id INTEGER PRIMARY KEY, session_id INTEGER, timestamp INTEGER, emotion TEXT)''')
    conn.commit(); conn.close()

@app.route('/')
def index():
    return send_from_directory(app.static_folder, 'index.html')

@app.route('/api/save_emotion', methods=['POST'])
def save_emotion():
    data = request.get_json()
    session_id = data.get('session_id', 1)
    timestamp = data.get('timestamp')
    emotion = data.get('emotion')
    conn = sqlite3.connect(DB)
    c = conn.cursor()
    c.execute('INSERT INTO emotions (session_id, timestamp, emotion) VALUES (?,?,?)', (session_id, timestamp, emotion))
    conn.commit(); conn.close()
    return jsonify({'status':'ok'})

if __name__=='__main__':
    init_db()
    app.run(debug=True, port=5000)
```

### `backend/requirements.txt`

```
Flask==2.2.5
```

**Voice-analysis note:** For voice-tone analysis you'd collect short audio from the browser (MediaRecorder) and send to an endpoint that extracts features (MFCCs) and predicts using a small classifier. For a prototype you can stub the classifier and instead run a simple energy/pitch heuristic.

---

## Privacy & Ethics

* By default, all face expression detection happens **locally** in the user's browser. No webcam frames are sent to the server.
* If you enable voice analysis or analytics upload, require explicit user consent and provide a way to delete the data.
* Include an accessible privacy policy and a toggle to opt-in/out of any data collection.

---


t steps, contact

---

## README.md (starter)

A short README to include in the repo. Use the content in this document to populate `README.md` in the root.

---

## Licensing, Copyright & Disclaimer

**License:** MIT License (recommended for maximum openness). Include `LICENSE` file with MIT text.

**Copyright:** © 2025 Aditya (RDX Bomber) All rights reserved.

**Disclaimer:** This is a prototype for educational and research purposes. Emotion recognition models are imperfect and may be biased. Do not use this system for high-stakes decisions. Always obtain informed consent from users before collecting or storing biometric or audio data.

---

