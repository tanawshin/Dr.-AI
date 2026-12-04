# Dr. AI — Technical & User Documentation

Complete reference for the **Dr. AI** frontend application in [DoctorAI_Dashboard.html](DoctorAI_Dashboard.html).

---

## 1. Architecture Overview

The entire application lives in a single self-contained HTML file ([DoctorAI_Dashboard.html](DoctorAI_Dashboard.html)) with **no backend dependencies**.

```text
DoctorAI_Dashboard.html
├── <style>
│   ├── #landingRoot ...   (Intro, Home + ECG background, Explore Platform + Modal)
│   └── #simRoot ...       (Simulation Dashboard, Phone, AI Orb, SVG Map, Dialog)
├── <div id="landingRoot">
│   ├── <section id="intro">    Page 1: Stethoscope splash + ENTER
│   ├── <section id="home">     Page 2: Smarter Care. Faster Decisions. + #ecgBg
│   ├── <section id="explore">  Page 3: Explore Our Platform (4 feature cards)
│   └── <div id="featureModal"> Feature details + Nearby Hospital Number Tracker
├── <div id="simRoot">
│   ├── <header>                Back button, Dr. AI logo, Online/Offline, বাংলা/English, Play/Restart
│   ├── <section id="colCaller">Caller phone (5-digit dialer) + Call activity waveform
│   ├── <section id="colAI">    Live AI orb, confidence, pipeline, keypad menu, transcript
│   ├── <section id="colAgent"> Urgency, matched hospitals, interactive SVG map, actions, summary
│   └── <dialog id="dlg">       Action confirmation dialog
└── <script>                    State management, I18N, simulation engine, map & canvas renderers
```

### CSS & Runtime Isolation
- **Style Scoping**: Landing page styles are prefixed with `#landingRoot` and simulation dashboard styles are prefixed with `#simRoot` (plus `body.sim-mode` / `html.sim-html`) so shared class names (`.hero`, `.logo`, `.tag`, `button`) never conflict.
- **No Backend Requests**: All directory lookups, call transcripts, hospital lists, and actions run entirely in memory via static JavaScript objects (`I18N`, `HOSPITALS`, `SCRIPT`, `MENU_ITEMS`, `featureData`, `AREA_HOSPITALS`).
- **Accessibility**: Supports `prefers-reduced-motion: reduce`, keyboard navigation (`Tab`, `Enter`, `Space`, dialpad keys), `aria-live="polite"` regions, and modal/dialog semantics.

---

## 2. User Flow & Views

### View 1: Intro Splash (`#intro`)
- Displays an animated blue stethoscope SVG (`stethoscopeMove`, 2.5s) landing centered above `Dr. AI` (`INTELLIGENCE MEETS HEALTHCARE`).
- After the brand reveal (`2.3s` delay) and button fade-in (`3.3s` delay), clicking **`ENTER →`** calls `enterHome()`, fading out `#intro` and activating `#home`.

### View 2: Main Homepage (`#home`)
- **Background Animation (`#ecgBg`)**: Full-viewport `<canvas>` rendered by `drawEcg()` inside the `frame()` loop. Draws a subtle blue grid and two continuous sweeping P-QRS-T heartbeat waveforms (`ecgWave()`) with glowing `#8FF3FF` leading pulse heads.
- **Primary Actions**:
  - **`Request Demo →`** (`launchSimulation()`): Activates `sim-mode`, hides `#landingRoot`, switches `document.title` and `lang`, and renders `#simRoot`.
  - **`Explore Platform`** (`showExplore()`): Navigates to `#explore`.
- **Dashboard Preview (`.dashboard`)**: Illustrative static preview showing health score, animated heartbeat card, report count, and activity bars.

### View 3: Explore Our Platform (`#explore`)
Uses a distinct Royal Indigo / Sapphire-Periwinkle Blue palette (`#070b22`–`#232b72`, `#7c8eff` accents) separate from the sky/cobalt blue (`#45A8FF` / `#2b7fff`) of `#home`.

Four feature cards in `.features-container`:
1. **`Medical Report Analyzer`** (`openFeature('report')`)
2. **`Nearby Hospital Number Tracker`** (`openFeature('nearby')`) — opens `#featureModal` with `#modalExtra` enabled:
   - Text input (`#locInput`) and quick-select chips (`quickArea()` for `Dhanmondi`, `Uttara`, `Mirpur`, `Demopur`).
   - **`Scrape Numbers`** (`scrapeNearby()`): Searches `AREA_HOSPITALS` (or generates simulated local facilities for custom area names, HTML-escaped via `escHtml()`) and renders phone numbers with **`Copy`** (`copyPhone()`) buttons.
   - Does **not** request browser geolocation (`navigator.geolocation` is not used).
3. **`Personal Health Records`** (`openFeature('records')`)
4. **`Medicine & Health Reminders`** (`openFeature('reminders')`)

### View 4: Dr. AI Simulation Dashboard (`#simRoot`)

#### Header Controls
| Control | ID | Behavior |
| :--- | :--- | :--- |
| Back button | `#backToHomeBtn` | Calls `backToHome()` — resets simulation state, exits `.sim-mode`, and returns to `#home` |
| Connection toggle | `#on`, `#off` | Switches between **Online** (AI voice triage) and **Offline** (`Fallback mode`, keypad-only triage) |
| Language toggle | `#bn`, `#en` | Switches `lang` between Bangla (`bn`, default) and English (`en`), calling `renderAll()` |
| Play / Pause | `#play` | Starts, pauses, or restarts the timed `SCRIPT` call progression via `toggle()` |
| Restart | `#restart` | Clears the 5-digit dial buffer and resets all panels via `reset()` |

#### Column 1: Caller Phone (`#colCaller`)
- **5-Digit Dialer (`#scr`, `#pad`)**:
  - Idle screen displays 5 `.dial-slots` boxes and a live digit counter (`0 / 5`).
  - Accepts up to 5 characters via on-screen keypad clicks (`0–9`, `*`, `#`) or physical keyboard typing.
  - Includes a **`⌫` backspace** button (`data-act="bksp"`) between Call (`✆`) and End (`✕`).
  - Pressing **`✆`** (or `Enter`) starts the demo call (`toggle()`), padding shorter entries with `0`s (`dial.padEnd(5, "0")`) or defaulting to `00000`.
- **Call Activity (`#wave`, `#dots`)**: Animated dual sine waveform and 64-dot matrix responding to active speech (`speak > 0 && run`).

#### Column 2: Live AI View (`#colAI`)
- **AI Orb (`#orb`)**: 3D-projected particle sphere (`620` points) inside rotating gauge ticks that pulses while AI or caller is speaking.
- **AI Confidence (`#cnum`, `#segbar`, `#cnote`)**: 28-segment bar and numeric percentage (`0%` → `94%`, or `—` in keypad fallback mode).
- **Pipeline (`#pipe`)**: Highlights active stage (`Voice` → `Speech to text` → `Intent and urgency` → `Match` → `Reply or human`).
- **Offline Keypad Menu (`#menu`)**: Visible when `.off` is active (`1` Chest pain, `2` Accident, `3` Pregnancy, `4` Other, `0` Human agent).
- **Chips & Live Transcript (`#chips`, `#log`)**: Displays extracted triage tags and bilingual message bubbles (primary language on top, secondary language italicized below).

#### Column 3: Support Agent Dashboard (`#colAgent`)
- **Urgency Card (`#urg`, `#ulv`, `#who`)**: Updates dynamically (`Waiting` → `High`) and transitions handler from `AI handling` to `Agent on call`.
- **Matched Hospitals (`#list`)**: Renders the 3 facilities from `HOSPITALS` with specialty, availability, verification tag, distance, ETA, and click/keyboard selection (`selHos`).
- **Detailed Interactive SVG Map (`#mapSvg`, `#mapDetail`)**:
  - `420×260` vector map featuring coordinate grid, topographic contours, green zones, Demopur Market blocks, Demopur River, Highway N-2, river bridges, `2 km`/`5 km` triangulation rings, pulsing caller radar, compass rose, legend, and scale bar.
  - Clicking any hospital pin (`[data-pin]`) or hospital card updates `selHos`, draws the animated dispatch route (`.route-flow`) along the road network, and updates `#mapDetail`.
- **Actions & Handoff Summary (`#actConnect`, `#actAmb`, `#actTake`, `#dlg`, `#sum`)**:
  - Action buttons open the confirmation modal (`#dlg`); confirming updates `#result` (and sets `Agent on call` on `Take over call`).
  - `#sum` aggregates extracted triage chips so details persist across handoff.

---

## 3. Localization (`I18N` & `N()`)

- All dashboard copy lives in `I18N.bn` and `I18N.en`.
- `N(str)` converts ASCII digits `0–9` to Bengali numerals (`০–৯`) whenever `lang === "bn"`.
- `renderAll()` refreshes every section (`renderStaticChrome`, `renderScreen`, `renderConf`, `renderStatus`, `renderTranscriptAndChips`, `renderHospitalsAndMap`) so toggling `বাংলা` / `English` mid-call updates all live state immediately.

---

## 4. Customization Guide

All configurable datasets are plain JavaScript constants inside [DoctorAI_Dashboard.html](DoctorAI_Dashboard.html):

| Constant | What It Controls |
| :--- | :--- |
| `SCRIPT` | Timed dialogue steps (`[timeMs, { a, ag, bn, en, p, c, chips, loc, u, hos, take, sms }]`) |
| `HOSPITALS` | Matched hospital entries, coordinates (`x`, `y`), SVG `route` paths, and `bn`/`en` metadata |
| `MENU_ITEMS` | Offline keypad fallback options (`0–4`) |
| `AREA_HOSPITALS` | Area presets and phone numbers used by the Nearby Hospital Number Tracker |
| `featureData` | Titles and descriptions for the 4 cards on the Explore Platform page |
| `I18N` | Complete Bangla (`bn`) and English (`en`) UI string dictionaries |
