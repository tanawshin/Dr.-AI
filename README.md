# Dr. AI — Healthcare Intelligence & Emergency Triage Simulation

A **100% frontend-only**, single-file interactive web experience and emergency care triage simulation for **Dr. AI** (*"Intelligence Meets Healthcare"*).

> [!NOTE]
> **Simulation & Frontend-Only Notice:** This project contains **no backend, server, database, or network API calls**. All call transcripts, hospital availability records, maps, and directory phone numbers are simulated client-side inside [DoctorAI_Dashboard.html](DoctorAI_Dashboard.html). Dr. AI guides and connects—it does not diagnose.

---

## Project Files

| File | Purpose |
| :--- | :--- |
| [DoctorAI_Dashboard.html](DoctorAI_Dashboard.html) | Complete standalone frontend application (HTML, CSS, SVG, Canvas, and vanilla JavaScript) |
| [README.md](README.md) | Project overview and quick-start guide |
| [DOCUMENTATION.md](DOCUMENTATION.md) | Full technical reference, UI walkthrough, state model, and customization guide |

---

## Quick Start

No build tools, package managers, or local servers are required:

1. Open [DoctorAI_Dashboard.html](DoctorAI_Dashboard.html) directly in any modern web browser (Chrome, Edge, Firefox, or Safari).
2. Click **`ENTER →`** after the stethoscope intro animation completes.
3. From the **`Smarter Care. Faster Decisions.`** homepage:
   - Click **`Request Demo →`** to launch the interactive **Dr. AI Simulation Dashboard**.
   - Click **`Explore Platform`** to browse platform capabilities and test the **Nearby Hospital Number Tracker**.
4. Inside the simulation, click **`← ফিরে যান` / `← Back`** in the header at any time to return to the homepage.

*(Optional internet access only loads Google Fonts `Urbanist` and `Hind Siliguri`; the app falls back to system fonts offline.)*

---

## Key Features

### 1. Multi-Stage Landing Experience (`#landingRoot`)
- **Animated Intro (`#intro`)**: Blue stethoscope SVG motion entrance, `Dr. AI` reveal, and `ENTER →` transition.
- **Main Homepage (`#home`)**: Features a live, high-visibility blue **ECG heartbeat rate `<canvas>` animation** (`#ecgBg`) behind the hero (`Smarter Care. Faster Decisions.`), mini feature highlights, and a `Dr. AI Health Dashboard` preview.
- **Explore Our Platform (`#explore`)**: Styled in a distinct Royal Indigo / Sapphire-Periwinkle Blue palette with 4 interactive cards:
  - **Medical Report Analyzer**
  - **Nearby Hospital Number Tracker** (area search + quick-select chips for `Dhanmondi`, `Uttara`, `Mirpur`, `Demopur` + one-click `Copy` buttons—no browser geolocation prompt)
  - **Personal Health Records**
  - **Medicine & Health Reminders**

### 2. Interactive Emergency Triage Simulation (`#simRoot`)
- **Full Bangla (`বাংলা`) & English (`English`) Toggle**: Dynamically switches every UI label, status, hospital record, map annotation, transcript bubble, confirmation dialog, and digit (`০–৯` vs `0–9`).
- **5-Digit Short-Code Caller Phone**: Interactive keypad and physical keyboard input (`0–9`, `*`, `#`, `Backspace`, `Enter`) with 5 digit slots (`.dial-slots`), call timer, and simulated SMS confirmation.
- **Live AI View & Fallback Mode**:
  - 3D animated particle orb (`#orb`) and dual voice-signal wave (`#wave`).
  - Real-time AI confidence gauge (`#segbar`), 5-step processing pipeline (`#pipe`), symptom chips (`#chips`), and bilingual live transcript (`#log`).
  - **Online / Offline Toggle**: Simulates connection loss (`Fallback mode`), enabling keypad-only triage (`1–4`, `0`) without mobile data.
- **Support Agent Dashboard & Detailed Interactive Map**:
  - Live urgency indicator (`#urg`), matched hospital list (`#list`), and handoff summary (`#sum`).
  - Detailed tactical SVG map (`#mapSvg`) with Demopur River, Highway N-2, bridges, triangulation rings, pulsing caller radar, clickable hospital pins (`1–3`), animated dispatch route, compass rose, legend, and scale bar.
  - Simulated dispatch actions (`Connect to hospital`, `Request ambulance`, `Take over call`) with confirmation modal (`#dlg`).

---

## Tech Stack

- **HTML5 & CSS3** (scoped under `#landingRoot` and `#simRoot`, glassmorphism UI, responsive mobile tabs)
- **Vanilla JavaScript (ES6+)** (zero external JS dependencies)
- **HTML5 Canvas 2D & Inline SVG** (ECG background monitor, 3D AI orb, voice waveform, animated stethoscope, interactive dispatch map)
