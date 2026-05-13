# DriveSafe — Driver Fatigue Detection System

A real-time, browser-based fatigue detection system for drivers. DriveSafe uses your device camera and Google MediaPipe Face Mesh to continuously monitor eye closure, blink rate, head tilt, and PERCLOS, then automatically sends SMS or WhatsApp alerts via Twilio when dangerous fatigue levels are detected.

No server. No installation. One HTML file.

---

## How It Works

DriveSafe runs entirely in the browser. When monitoring starts, it:

1. Accesses the device camera via the browser's MediaStream API
2. Loads MediaPipe Face Mesh (via CDN) to track 468 facial landmarks at up to 30 FPS
3. Computes four real-time signals every frame:
   - **EAR (Eye Aspect Ratio)** — geometric ratio of eye openness; drops sharply when eyes close
   - **Blink Rate** — blinks counted per minute using an EAR threshold crossing
   - **PERCLOS** — percentage of eye closure over a rolling 60-second window; the industry standard fatigue metric
   - **Head Tilt** — forward head-nod angle derived from facial landmark geometry
4. Combines the four signals into a composite **Fatigue Index** (0–100%)
5. Triggers audible alerts and visual overlays at configurable warning/danger thresholds
6. Sends SMS and/or WhatsApp messages through the Twilio API when the danger threshold is sustained

---

## Features

- Real-time face mesh overlay with landmark rendering on a canvas
- Animated arc gauge showing the live Fatigue Index
- Four independent signal bars (EYE CLOSE, HEAD NOD, BLINK SLOW, PERCLOS)
- Per-metric displays: EAR score, blink rate per minute, PERCLOS %, head tilt in degrees
- Microsleep detection (eye closure sustained beyond a threshold duration)
- Alert channel selector: SMS, WhatsApp, or both simultaneously
- Twilio credentials panel built into the UI — no config files needed
- Trip timer and session log with timestamped entries
- Safety score that degrades with each alert
- PERCLOS sparkline graph (60-second history)
- Exportable plain-text trip report
- Toast notifications for system events and message delivery confirmations
- Responsive layout for mobile and tablet

---

## Getting Started

### Prerequisites

- A modern browser with camera access (Chrome or Edge recommended for best MediaPipe performance)
- A [Twilio](https://www.twilio.com) account with:
  - Account SID
  - Auth Token
  - A Twilio phone number capable of sending SMS
  - For WhatsApp: the Twilio WhatsApp Sandbox or an approved WhatsApp Business number

### Running Locally

No build step required.

```bash
git clone https://github.com/your-username/drivesafe.git
cd drivesafe
```

Then open `index.html` directly in your browser, or serve it with any static file server:

```bash
# Python
python3 -m http.server 8080

# Node.js (npx)
npx serve .
```

Navigate to `http://localhost:8080`.

### Usage

1. Open the app in your browser
2. Enter your Twilio credentials in the panel on the right:
   - Account SID
   - Auth Token
   - From number (your Twilio number, e.g. `+14155550000`)
   - To number (the recipient, e.g. `+919876543210`)
3. Select your alert channel: SMS, WhatsApp, or Both
4. If using WhatsApp, complete the sandbox join step first (see note below)
5. Press **START MONITORING**
6. Grant camera permission when prompted
7. Keep the tab visible and device plugged in during a trip

### WhatsApp Sandbox Setup

For testing with the Twilio WhatsApp Sandbox:

1. From the recipient's phone, send the message `join <your-keyword>` to `+14155238886`
2. Use `whatsapp:+14155238886` as the From address in the app
3. Use `whatsapp:+<recipient>` as the To address

For production use, apply for a Twilio WhatsApp Business number and use that instead.

---

## Detection Thresholds

| Signal | Warning | Danger |
|---|---|---|
| EAR (eye closure) | < 0.25 | < 0.20 |
| PERCLOS | > 10% | > 15% |
| Head tilt | > 15 degrees | > 25 degrees |
| Fatigue Index | > 40% | > 70% |

Thresholds are defined as constants in the JavaScript section of `index.html` and can be adjusted to suit your use case.

---

## Project Structure

```
drivesafe/
├── index.html        # The entire application — HTML, CSS, and JavaScript
├── README.md
├── LICENSE
└── docs/
    └── SETUP.md      # Detailed Twilio setup guide
```

Everything is in `index.html`. There are no external JavaScript files, no package dependencies, and no build process. External resources loaded at runtime:

- [MediaPipe Face Mesh](https://google.github.io/mediapipe/solutions/face_mesh) — via CDN
- [Three.js r128](https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js) — via cdnjs
- Google Fonts (Rajdhani, Share Tech Mono, Exo 2) — via fonts.googleapis.com

---

## Browser Compatibility

| Browser | Status |
|---|---|
| Chrome 90+ | Fully supported |
| Edge 90+ | Fully supported |
| Firefox | Supported (lower FPS on Face Mesh) |
| Safari | Limited (camera permissions differ on iOS) |
| Mobile Chrome | Supported |

A stable internet connection is required on first load for MediaPipe and font assets to load from CDN.

---

## Privacy

All processing happens locally in your browser. The camera feed is never uploaded anywhere. The only outbound network requests are:

- CDN asset loads (MediaPipe, Three.js, fonts) on startup
- Twilio API calls when an alert fires (initiated by your browser, using your own credentials)

---

## Limitations

- Twilio credentials are entered directly in the browser and used client-side. Do not use this on a shared or public device.
- Accuracy depends on lighting conditions. Good frontal lighting significantly improves detection quality.
- The system requires the browser tab to remain active and visible. Background tabs may be throttled by the browser.
- This is a detection aid, not a certified safety device. It should not replace rest or other safe driving practices.

---

## License

MIT License. See [LICENSE](LICENSE) for details.
