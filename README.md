# Internship Readiness OS (Oral Defense & Evidence Dossier)

> **Internship Readiness OS** transforms software engineering hiring from passive resumes into verifiable proof-of-work. By connecting directly to a candidate's GitHub Pull Request, an AI-guided **Oral Defense** conducts an adaptive, diff-anchored technical audit (referencing concrete file lines, error codes, and concurrency failure modes) and generates a recruiter-ready **Evidence Dossier** with turn-by-turn scores, behavioral indicators, and authentic debugging scars.

---

## Visual Previews

```
+-------------------------------------------------------------------------------+
| [Oral Defense Active]            Turn 2 of 5          AI Voice: Active [ON]   |
+-------------------------------------------------------------------------------+
| Target File: src/middleware/rateLimiter.ts (line 12)                          |
| Q: "Why did you implement SlidingWindowCounter over fixed counters here?"     |
| Candidate: "To prevent 2x burst boundary attacks at minute transitions..."    |
| Evaluation: Specificity 5/5 | Consistency 5/5 | Depth 4/5                     |
+-------------------------------------------------------------------------------+
| [Recruiter Evidence Dossier]     Score: 92% • Passed                          |
| Grounded in PR diffs • Behavioral signals recorded • Transcripts only         |
+-------------------------------------------------------------------------------+
```
*(Screenshot Placeholders: `/docs/screenshots/oral-defense-live.png` & `/docs/screenshots/recruiter-dossier.png`)*

---

## Architecture

```mermaid
graph TD
    User([Candidate / Recruiter]) --> Web[Next.js App Router Client]
    
    subgraph Core Product Engine
        Web --> |1. Submit PR URL| APIGitHub[/api/github/]
        APIGitHub --> |Octokit Inspection + Cache| GH[GitHub API / PR Diffs]
        
        Web --> |2. Adaptive Diff Questions| APIQuestion[/api/viva/question/]
        APIQuestion --> |Diff-Anchored Rules / LLM| AIQ[Question Engine]
        
        Web --> |3. Voice STT or Typed Answer| Speech[Web Speech API / Typed Fallback]
        Speech --> |Evaluate Turn + Latency| APIEval[/api/viva/evaluate/]
        APIEval --> |Scores 0-5 & Soft Signals| EvalEngine[Evaluation & Flag Engine]
        
        Web --> |4. Persist Dossier| APIDossier[/api/dossier/]
        APIDossier --> Store[(Dossier Memory & Supabase Store)]
    end

    subgraph Preparation Modules
        Web --> Found[Level 0 Foundations]
        Web --> Appr[Level 1 Apprentice Labs]
        Web --> Focus[Level 2 Focus Sprint]
        Web --> Road[4-Year Compass]
        Web --> Alumni[Alumni DB - 25 Trajectories]
    end

    Store --> DossierView[Public Dossier /dossier/:username]
    User -.-> |Review Evidence & Flags| DossierView
```

---

## How the Oral Defense Works

1. **GitHub Diff Inspection:**
   Octokit inspects the candidate's repository or pull request, extracting changed files, patch snippets, commit messages, and author metadata. Results are cached in memory for 10 minutes to protect against API rate limits.
2. **Adaptive, Code-Grounded Questioning (5–7 Turns):**
   - **Turns 1 & 2:** Strictly anchored to a specific file and line number or function from the diff.
   - **Turns 3 & 4:** Probe *"why this approach"*, *"what would break if X"*, and *"what alternative did you reject"*, building on the candidate's prior spoken response.
   - **Turn 5:** Inspects authentic *"Developer Scars"* (real runtime bugs and debugging hurdles).
   - *Never asks generic textbook definitions.*
3. **Turn-by-Turn Evaluation & Behavioral Signals:**
   - Every answer is scored across three axes (0–5): **Specificity**, **Consistency with code**, and **Depth**.
   - Non-invasive soft signals are recorded: response onset latency, mid-speech pauses, answer word count, and matches against declared diff identifiers.
   - **Notice:** *These signals are indicators, not verdicts.*
4. **Candidate Evidence Dossier:**
   Generates a shareable, read-only dossier displaying the inspected PR link, turn transcripts, evaluation scores, flagged moments, and multi-attempt retake history.

---

## Privacy & Audio Guarantees

- **Transcripts Only:** We strictly transcribe speech into text via the browser's native `SpeechRecognition` API. **No raw audio streams or voice recordings are ever saved, streamed to external servers, or stored.**
- **Candidate Consent:** Candidates review and accept collection terms before microphone or GitHub access begins.
- **Permanent Data Deletion:** Candidates can purge their dossier, transcripts, and evaluation history at any time using the **"Delete my data"** button.

---

## Data Provenance & Ethical Alumni Directory

To maintain credibility and avoid presenting simulated data as real professionals, the Alumni Directory enforces strict provenance and consent boundaries:

1. **Explicit Provenance Model:** Every alumni record carries a mandatory `source` tag:
   - `'submitted'`: Contributed directly by a college senior via the `/alumni/submit` portal with verified consent.
   - `'imported'`: Vetted batch contributions imported via `scripts/import-alumni.ts` from signed CSV rosters.
   - `'sample'`: Synthetic benchmark profiles stored in `data/alumni.sample.ts` for schema and interface demonstration.
2. **Default Isolation (Zero Synthetic Contamination):**
   - The public `/alumni` directory and `/api/alumni` endpoint return **ONLY** records where `source` is `'submitted'` or `'imported'` AND `consentPublic === true`.
   - If no real seniors have contributed yet, an honest empty state is shown: *"No alumni profiles yet. Be the first to contribute."* It does **not** fall back to synthetic data.
3. **Demo Mode (`?demo=1`):**
   - Sample profiles appear only when explicitly requested via `/alumni?demo=1`.
   - When active, a prominent banner warns: *"Demo mode: sample data, not real people"*, and each card displays a visible **"Sample"** badge.
   - Sample and real records are **never** mixed together.
4. **Importing Real Alumni via CSV:**
   ```bash
   # Populate data/alumni-import.csv using data/alumni-template.csv as a guide
   npx ts-node scripts/import-alumni.ts path/to/alumni.csv
   ```
   - Validates each row with Zod, validates LinkedIn URLs (`https://linkedin.com/in/<handle>`), skips rows where `consent` is not `"yes"` or `"true"`, and automatically deduplicates entries.
5. **Zero Scraping Guarantee:**
   - We do **NOT** scrape LinkedIn, use unauthorized residential proxy scrapers, or pull third-party data without consent. All real alumni profiles are voluntarily contributed or school-verified.

---

## Setup & Running Locally

### 1. Prerequisites
- Node.js 18+ (tested on Node.js 20+)
- npm or pnpm

### 2. Environment Variables (`.env.local`)
Create a `.env.local` file in the project root:
```env
# Optional: Higher rate limits for inspecting GitHub PRs
GITHUB_TOKEN=ghp_your_github_personal_access_token

# Optional: LLM question generation & scoring (falls back to deterministic adaptive engine if omitted)
OPENAI_API_KEY=sk-proj-your-openai-api-key

# Optional: Cloud database persistence (falls back to in-memory store if omitted)
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
```

### 3. Installation & Run
```bash
# Install dependencies
npm install

# Run database seed (populates 25 alumni trajectories)
npm run seed  # or: npx ts-node scripts/seedAlumni.ts

# Start development server
npm run dev
```

Visit `http://localhost:3000` to launch the platform.
To run an instant demo without needing a microphone or GitHub token, visit:
`http://localhost:3000/demo` (or `/viva?demo=1`).

### 4. Running Vitest Suite
```bash
npm test
```

---

## Limitations & Honest Disclosures

1. **Browser Speech Support:** Voice transcription relies on the Web Speech API (`webkitSpeechRecognition`), natively available in Google Chrome, Microsoft Edge, and Safari. For Firefox, Brave (with shields), or environments without microphone access, an always-visible **Typed-Answer Fallback** and manual toggle are provided.
2. **LLM Hallucination Boundaries:** When using an external LLM for question generation, questions are prompted with strict diff constraints. If no API key is provided, the engine deterministically generates anchored questions from the extracted diff symbols to ensure zero downtime.
3. **Behavioral Flags as Indicators, Not Proof:** Speech latency and pause measurements reflect natural pauses and thinking cadence. They are flagged purely for interviewer context and must **never** be treated as definitive automated verdicts or proof of dishonesty.
4. **Git Authorship Scope:** Authorship is derived from GitHub commit metadata; git blame granularity is limited to commit diff author headers provided by the GitHub API.
