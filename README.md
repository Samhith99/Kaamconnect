# KaamConnect — Voice-First Construction Site Communication & Daily Reporting

**Tagline:** Every worker heard. Every instruction understood. Every site connected.
**Demo Setting:** Hyderabad Construction Site (Jubilee Hills Tower B)
**Primary Personas:** Ramesh (Telugu-speaking Site Supervisor) & Bikash (Bengali-speaking Plastering Worker)

## Project Structure
- `index.html` — Complete self-contained mobile-first web application (HTML/Tailwind/JS, IndexedDB + localStorage, Web Speech API + deterministic Simulated Mode).
- `KaamConnect_Product_Brief.md` — Source-of-truth product specification (v2.0).
- `server/llm-proxy.example.ts` — Server-side LLM & speech proxy interface contract.
- `.env.example` — Required server environment variables (zero secrets in browser code).
- `docs/TEST_CHECKLIST.md` — 25-point acceptance criteria verification checklist.
- `docs/PRODUCTION_READINESS_GAPS.md` — Known limitations and production deployment checklist.

## Setup & Run Instructions
1. Open `index.html` directly in Google Chrome (Android or Desktop), OR serve locally:
   ```bash
   python3 -m http.server 8080
   ```
   Then visit `http://localhost:8080` in Chrome.
2. No login, API key, or internet connection is required to run the full 7-step deterministic demo in **SIMULATED MODE**.
3. Click **Run Demo** in the top bar to step through all 7 flows, or interact manually using the **Supervisor (Ramesh)** and **Worker (Bikash)** role switcher.

## Guided 7-Step Demo Script
1. **Step 1 (Instruction):** Ramesh selects Bikash by photo, records Telugu instruction *"Finish the brickwork on the east side before lunch"*, verifies Telugu + English back-translation + Bengali + read-back items, and taps **Send**.
2. **Step 2 (Clarification):** Switch to Worker → Bikash plays Bengali audio, asks *"Do we have to finish the whole wall today?"*, and Ramesh replies *"No, just the east side today, the rest tomorrow."* Status chips track `Delivered`, `Played`, and `Replied` distinctly.
3. **Step 3 (Safety Lock):** Ramesh sends *"Wear your safety belt before you climb the scaffolding."* Red shield & `SAFETY` badge appear; Bikash's green confirmation tick stays locked until full Bengali playback finishes. Toggle **Clock: 60x** to test the 10-minute overdue rule and **Resend** action in 10 seconds.
4. **Step 4 (Daily Report):** Bikash opens Daily Report and speaks 200 sq ft plastering, 15 bags cement used, 10 bags needed tomorrow. Turn **Noisy Site: ON** to obscure cement count on Attempt 1 and trigger the exact Bengali re-ask (*"কত বস্তা সিমেন্ট? দয়া করে আবার বলুন।"*).
5. **Step 5 (Missing Questions Only):** App skips extracted fields and asks only *"Is any work still pending?"* then *"Did you have any problems today?"* one at a time.
6. **Step 6 (Blocker):** Bikash reports sand running out before tomorrow morning → saved as a high-severity `material_shortage` blocker.
7. **Step 7 (Read-Back & Dashboard):** Full Bengali read-back with every number + unit. Tap **Green Tick** to save (or **Red Cross** to correct a single field without repeating the whole report), then review Ramesh's Telugu dashboard (with English toggle) showing the top red Blocker banner, worker report cards, unit-safe material totals, and safety confirmation panel.

## Browser Compatibility Notes
- **Recommended:** Google Chrome on Android (latest) or Chrome Desktop.
- **SpeechSynthesis / SpeechRecognition:** Native Indic voice packs (Bengali `bn-IN`, Telugu `te-IN`, Odia `or-IN`, Assamese `as-IN`, Manipuri `mni-IN`) vary significantly by Android OEM and OS version. When a matching native voice is missing, KaamConnect never silently substitutes an English voice as Bengali—it switches to explicitly labelled **Simulated Voice Playback** while tracking start/progress/completion accurately.
- **Persistence:** Uses `IndexedDB` for audio blobs & operational snapshots and `localStorage` for lightweight preferences. Clearing browser site data erases demo records.
