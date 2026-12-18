# SecureEye

A camera-monitoring system with two jobs: notice when a camera is being tampered with, and notice when something in front of it has gone wrong. Every alert is checked twice, once by a model and once by a person, before anyone is dispatched.

Built as a hackathon project. The UI still carries its working name, AV26-001.

![SecureEye launcher](docs/launcher.jpg)

## What it does

### Tamper Resistance

Watches the feed itself for interference and tries to keep it usable.

| Check | Method |
| --- | --- |
| Blur | Laplacian variance, with an unsharp-mask repair pass |
| Shake | Dense optical flow (Farneback) |
| Camera repositioning | Frame-to-frame shift, smoothed with a moving average |
| Glare and low light | Saturation check, then CLAHE and multi-scale retinex rescue |
| Replay / liveness | An HMAC-derived RGB watermark is embedded per frame and validated on upload |
| Audio | Offline keyword spotting with PocketSphinx |

Incidents are written to a local SQLite database with the evidence frame attached.

### Crisis Response

Detects fire and falls in video, with two gates before an alert counts.

1. **Gate 1, model pre-screen.** A YOLOv8 model flags fire or a fallen person. Fire must persist across consecutive frames. A fall opens a short recovery window, and if the person gets back up the alert is dropped.
2. **Gate 2, human confirmation.** The server builds a 7-second clip from a rolling pre-event buffer plus post-event frames and emails it to the responsible authority with three one-click responses: dispatch, send the on-site team, or mark as a false alarm. Dispatch status only changes after a person responds.

The dashboard shows one active alert at a time, the live frame, and the response state.

## Architecture

```text
                      Vite + React (port 4173)
                 /            |              \
          launcher       tamper.html      crisis.html
                              |                |
                    Flask + Socket.IO     FastAPI
                      app.py :5000     crisis_server.py :8000
                              |                |
                 OpenCV checks, watermark,   YOLOv8 fire + fall,
                 SQLite incident log         Gate 1 -> Gate 2 email
```

The two modules share a launcher but run as separate backends, so either can be demoed alone.

## Setup

Prerequisites: Python 3.10+, Node.js 18+, and a webcam for the tamper module.

```bash
git clone https://github.com/ananyap1119/secure-eye.git
cd secure-eye

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt

npm install
```

`PyAudio` and `pocketsphinx` need system audio libraries on some platforms. They are only used by the audio check; the rest of the tamper module works without them.

## Run

Use three terminals.

```bash
npm run dev                # frontend, http://localhost:4173
python crisis_server.py    # crisis backend, port 8000
python app.py              # tamper backend, port 5000
```

Open `http://localhost:4173` and pick a module.

The crisis module ships with sample clips in `videos/` and weights in `models/` (`best.pt` for fire, `yolov8n.pt` for people and falls). Add your own clips to `videos/` and choose them from the dashboard.

### Gate 2 email (optional)

Without these, Gate 1 still runs and alerts appear on the dashboard. To send confirmation emails, create a `.env` in the repo root and install `python-dotenv`:

```ini
CRISIS_GMAIL_USER=
CRISIS_GMAIL_PASSWORD=
CRISIS_FIRE_AUTHORITY_EMAIL=
CRISIS_FALL_AUTHORITY_EMAIL=
CRISIS_CONFIRM_URL=http://localhost:8000
```

Use a Gmail app password, not your account password. Check the configuration at `http://localhost:8000/gate2/test`.

## Layout

```text
app.py                    tamper backend (Flask + Socket.IO)
crisis_server.py          crisis backend (FastAPI), Gate 1 logic
crisis_gate2.py           Gate 2 clip email and confirm links
backend/tamper_detector.py   blur, shake, glare, reposition checks
backend/watermark_*.py    embed, extract and validate the frame watermark
backend/glare_rescue.py   CLAHE and retinex enhancement
backend/database.py       SQLite incident log
src/pages/                launcher, tamper and crisis dashboards
scripts/                  standalone experiments for each sensor check
```

## Known limits

- This is a hackathon build. Thresholds were tuned by hand on a few clips and there is no measured accuracy on a labelled dataset.
- The watermark key is a constant in the source, which is fine for a demo and wrong for a deployment.
- A model alone will raise false alarms, which is why Gate 2 puts a person in the loop before dispatch.
- No automated tests.
