# Start here (beginner-friendly)

## What to install
1. **Node.js 22 LTS** from https://nodejs.org (choose LTS)
2. **Visual Studio Code** from https://code.visualstudio.com
3. **Git** from https://git-scm.com/downloads
4. Optional for container testing: **Docker Desktop** from https://www.docker.com/products/docker-desktop/

## A. Open and run the app locally (easiest)
1. Download and extract `homevoice-ai.zip` to your computer.
2. Open Visual Studio Code.
3. Click File → Open Folder → select the extracted `homevoice-ai` folder.
4. In VS Code, open Terminal → New Terminal.
5. Run these commands one at a time:

```bash
npm install
npm install --prefix backend
npm install --prefix frontend
npm run dev
```

6. Wait for Vite to print a local URL, normally `http://localhost:5173`.
7. Open that URL in Chrome.
8. Click **Start voice experience**. Allow microphone access. Say a search request.

Example: “Find a 2 BHK in Guntur under 50 lakhs.”

## B. Run with Docker Compose
1. Install and start Docker Desktop.
2. Open the project folder in Terminal/VS Code terminal.
3. Run:

```bash
docker compose up --build
```

4. Open `http://localhost:3000`.
5. Stop containers with Ctrl+C, then `docker compose down`.

## C. Push your project to GitHub
1. Sign in/create an account at https://github.com.
2. Click New repository.
3. Repository name: `homevoice-ai`.
4. Set it to **Public**; do not create an extra README (the project already has one).
5. In the project folder terminal:

```bash
git init
git add .
git commit -m "HomeVoice AI voice-first real-estate agent prototype"
git branch -M main
git remote add origin https://github.com/YOUR_GITHUB_USERNAME/homevoice-ai.git
git push -u origin main
```
Replace `YOUR_GITHUB_USERNAME` with your actual GitHub username. If Git asks you to sign in, complete GitHub's authentication prompt.

## D. Test voice
- Use Chrome browser first; grant microphone permission.
- Test each language selection. Device/browser speech recognition and available speech voices vary. For Telugu/Hindi/etc., recognition service must support that locale and the device needs an available TTS voice.
- Try the English phrases in README first to verify search/booking demo.
- The prototype is voice-driven, but microphone start/stop and language selection are buttons. The app doesn't offer text entry.

## E. Important prototype limitations
- This prototype has sample listings, not live real-estate inventory.
- Visit bookings are simulated, not sent to brokers.
- It has a rule-based intent parser, not an LLM connected to an external service yet.
- The UI has localized welcome prompts, but natural understanding of all eight languages is not fully implemented. Do not claim all eight-language AI understanding works until you've tested it and integrated a multilingual speech/LLM pipeline.
- Browser recognition can use remote services; this is not guaranteed private/offline speech processing. Ask consent and review the chosen provider's privacy terms before real deployment.
