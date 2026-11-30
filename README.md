# HomeVoice AI — Voice-first real-estate discovery prototype

A mobile-first prototype that lets people discover demo listings through voice in eight language settings: English (India), Hindi, Telugu, Tamil, Kannada, Malayalam, Bengali and Marathi.

## Prototype capabilities
- Voice-first UI (no typing field or form-based search)
- Browser Speech Recognition + Speech Synthesis (browser/device availability varies)
- Language selector for 8 locales
- Demo property dataset and filter API
- Voice intents: search, compare, next, first/second property, book visit, repeat, help, stop and restart
- Docker Compose, frontend + Express API

**Important:** This is a hackathon prototype. The current conversation/intent layer uses rule-based parsing and is not a connected LLM. The eight language welcome prompts and TTS locale are localized; command understanding is still partial and multilingual speech recognition depends on your browser's recognition service. Booking is simulated and does not contact real property agents.

## Run locally (recommended first)
Install Node.js 22 LTS and Git. In this project folder:

```bash
npm install
npm install --prefix backend
npm install --prefix frontend
npm run dev
```

Open frontend: http://localhost:5173 (API at http://localhost:4000/api/health)
Use Chrome or Edge and grant microphone permission. Press **Start voice experience**, allow microphone, and speak. The app should resume listening after the AI speaks.

## Run Docker
Install Docker Desktop. In project folder:

```bash
docker compose up --build
```
Open http://localhost:3000. To stop: `docker compose down`.

## Voice-only test phrases (English demo)
- "Find a 2 BHK in Guntur under 50 lakhs"
- "Gated community, near schools"
- "Compare the first and second"
- "Show the next property"
- "Book a visit Sunday 10 AM"
- "Start again"

## GitHub
Create a new **public** repository named `homevoice-ai`. In project root:

```bash
git init
git add .
git commit -m "Build HomeVoice AI voice-first real estate prototype"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/homevoice-ai.git
git push -u origin main
```

## Hackathon checklist
- [ ] Test voice on Android Chrome (including all eight language choices)
- [ ] Verify `docker compose up --build` and port 3000
- [ ] Public GitHub repo
- [ ] Record demo (3 minutes max)
- [ ] Be honest in demo: listings and bookings are mock data; voice recognition/TTS depend on browser/device

## Production upgrades
Add a multilingual LLM with structured property-search tool calls, reliable speech-to-text and TTS services, persistent database, real inventory integration, verified appointment workflows, privacy/consent and rate limits. Store API secrets server-side only.
