# PlacementComm AI

**A communication assessment simulator built for Cognizant campus placement preparation.**

🔗 **Live demo:** `https://YOUR-USERNAME.github.io/placementcomm-ai/`
*(replace `YOUR-USERNAME` after deploying — see Deployment below)*

---

## About

Campus placement communication rounds test speaking, listening and grammar under time pressure.
PlacementComm AI recreates that format as a daily practice tool: timed speaking exercises with
live speech-to-text scoring, a large randomised grammar bank, listening dictation, and progress
tracking that builds over time.

Built as a single self-contained page — no build step, no backend, no database.

---

## Modules

| Module | What it does |
|---|---|
| **Read Aloud** | Timed passage reading with live transcription, word-accuracy, WPM and filler-word scoring |
| **Repeat Sentence** | Sentence shown briefly, then hidden — repeat from memory, scored on match accuracy |
| **Grammar Practice** | 3,078 generated questions across 8 categories, with mastery mode and mistake tracking |
| **Listening Practice** | Audio dictation via speech synthesis; type what you hear and get accuracy scored |
| **Picture Description** | 30s preparation → 45s speaking, against original SVG scenes |
| **Open Response** | 16 placement interview questions with timed spoken answers |
| **Mock Assessment** | Full 6-stage run combining every module into one composite score |
| **Progress & Analytics** | Score trend chart, per-module averages, grammar breakdown by category |
| **Profile** | Streaks, total practice time, and 8 achievements unlocked by real activity |

### Grammar question bank

Questions are generated from templates combined with word banks, so every session is different:

| Category | Questions |
|---|---|
| Articles | 186 |
| Tenses | 360 |
| Prepositions | 180 |
| Subject–Verb Agreement | 432 |
| Fill in the Blanks | 480 |
| Sentence Correction | 480 |
| Error Detection | 480 |
| Sentence Rearrangement | 480 |
| **Total** | **3,078** |

Features: 10/20/30/unlimited session lengths, *practice until mastered* mode, wrong-answer
review, per-question bookmarking, and topic-wise accuracy tracking.

---

## Tech

- **React 18** (via CDN, JSX compiled in-browser with Babel Standalone)
- **Web Speech API** — `SpeechRecognition` for speech-to-text, `SpeechSynthesis` for listening audio
- **MediaRecorder API** — audio capture for playback
- **localStorage** — progress, streaks and bookmarks persist between sessions
- **Hand-built SVG** — score rings, trend charts, picture-description scenes and all icons; no icon or charting library

Everything lives in one `index.html`. No npm install, no bundler, no server.

---

## Running it

**Online:** open the live demo link above.

**Locally:** clone and serve over HTTP (not `file://` — browsers restrict speech recognition on local files):

```bash
git clone https://github.com/YOUR-USERNAME/placementcomm-ai.git
cd placementcomm-ai
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

> **Microphone note:** speech recognition needs a secure context (`https://` or `localhost`) and a
> top-level page. It will not work inside an embedded iframe, because browsers only delegate
> microphone permission to frames that are explicitly granted it.

---

## Optional: AI coaching

Speaking exercises can return written feedback on relevance, structure and fluency. This calls the
Anthropic API and needs your own API key, which you can paste on the **Profile** page. The key is
stored only in your browser.

Everything else — all scoring, every module, streaks and analytics — works fully without a key.

> Since this is a client-side app, the key is visible to anyone using that browser profile.
> Use it only on your own machine.

---

## How scoring works

- **Read Aloud / Repeat Sentence / Listening** — word-level match accuracy against the reference text
- **Picture Description / Open Response** — a fluency heuristic based on response length and filler-word density
- **Grammar** — straightforward correct/total per category

These are practice signals, not a certified assessment. The AI coaching feedback is where the
qualitative evaluation happens.

---

## Deployment

Deployed with **GitHub Pages** — see `DEPLOY-GITHUB.md` for step-by-step instructions.

---

## License

MIT — free to use and adapt.
