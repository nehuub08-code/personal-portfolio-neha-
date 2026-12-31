<p align="center">
  <img src="docs/banner.svg" alt="Personal Digital Universe — Neha Vinod Borkar" width="100%" />
</p>

<p align="center">
  <a href="https://ais-pre-jxvf6njwhfhj5snmnuyd7p-693374372484.asia-east1.run.app"><img src="https://img.shields.io/badge/Live_Demo-Visit_Application-2563EB?style=flat-square" alt="Live Demo" /></a>
  <a href="https://github.com/nehuub08-code"><img src="https://img.shields.io/badge/GitHub-nehuub08--code-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" /></a>
  <a href="https://www.linkedin.com/in/neha-borkar-a6a6ba390/"><img src="https://img.shields.io/badge/LinkedIn-Neha_Borkar-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <img src="https://img.shields.io/badge/React-19.0-3B82F6?style=flat-square&logo=react&logoColor=white" alt="React 19" />
  <img src="https://img.shields.io/badge/TypeScript-7.0-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript 7" />
  <img src="https://img.shields.io/badge/Express-4.21-334155?style=flat-square&logo=express&logoColor=white" alt="Express 4" />
  <img src="https://img.shields.io/badge/Gemini_API-@google/genai-6366F1?style=flat-square&logo=google&logoColor=white" alt="Gemini API" />
  <img src="https://img.shields.io/badge/Unit_Tests-5%2F5_Passing-059669?style=flat-square" alt="Unit Tests" />
</p>

<p align="center">
  <a href="#overview">Overview</a> &nbsp;|&nbsp;
  <a href="#features">Features</a> &nbsp;|&nbsp;
  <a href="#architecture">Architecture</a> &nbsp;|&nbsp;
  <a href="#api-reference">API Reference</a> &nbsp;|&nbsp;
  <a href="#getting-started">Getting Started</a> &nbsp;|&nbsp;
  <a href="#testing-and-verification">Testing</a> &nbsp;|&nbsp;
  <a href="brain.md">Architecture Notes (brain.md)</a>
</p>

---

## Overview

**Personal Digital Universe** is a full-stack personal engineering portfolio built with **React 19**, **TypeScript**, **Tailwind CSS v4**, **Express**, and the **Google Gemini Interactions API** (`@google/genai`). It presents the academic profile, verified credentials, engineering notes, system architecture concepts, and learning roadmap of **Neha Vinod Borkar**, B.Tech Computer Engineering student at D.Y. Patil College of Engineering and Innovation, Varale.

The repository is structured to demonstrate practical software engineering discipline rather than static résumé presentation:

- **Typed domain modeling:** All content entities, status taxonomies, and navigation routes are defined in `src/types.ts` and seeded from `src/data/seed.ts`.
- **Server-side AI isolation:** Visitor questions are proxied through `POST /api/ai/chat` on Express with strict grounding rules, payload limits, and exponential backoff so `GEMINI_API_KEY` never reaches the browser.
- **Transparent engineering status:** Project views explicitly differentiate `Implemented`, `Partially Implemented`, `Experimental`, `Planned`, and `Unverified` components.
- **Testable business logic:** Search indexing, AI context projection, Markdown heading extraction, form validation, and URL sanitization are decoupled from React in `src/utils/portfolioLogic.ts` and covered by unit tests.

> **Note:** For a compact codebase map, route index, theme tokens, and engineering invariants, see [`brain.md`](brain.md).

---

## Problem Statement and Engineering Approach

| Challenge | Engineering Response |
| :--- | :--- |
| **Unstructured portfolio content** makes skills, coursework, and certificates difficult for reviewers to scan or query. | Modeled all content as typed records with category filters, orbital navigation, and instant keyboard search (`Ctrl+K` / `Cmd+K`). |
| **Blurred project maturity** leads reviewers to confuse early designs with working production software. | Enforced explicit status badges (`Planned`, `Experimental`, `Unverified`, `In Progress`) across `AgentOS`, `SkillMatch`, and upcoming roadmap tracks. |
| **Client-side LLM integrations** risk exposing API keys and producing unsupported claims. | Proxied Gemini calls through Express (`server.ts`), excluded drafts via `buildPublicAiContext`, enforced a `28,000`-character context cap, disabled server-side storage (`store: false`), and required grounded responses. |
| **Unnecessary backend complexity** for simple contact outreach adds database and spam-management overhead. | Implemented client-side validation with a hidden honeypot field that generates pre-filled `mailto:` and WhatsApp links without storing visitor submissions. |

---

## Features

### Implemented

| Module | Capability | Implementation |
| :--- | :--- | :--- |
| **Home and Orbital Navigation** | Hero profile, academic metrics (`9.27` CGPA, `9.50` Sem 1 SGPA), pillar cards, project previews, focus summary, and certificate strip. | `HomePage` (`src/components/PublicPages.tsx`), `OrbitalUniverseVisual` (`src/components/ui.tsx`). |
| **Dark and Light Theming** | Accessible theme toggle across surfaces, borders, status badges, modals, and SVG nodes. | `:root` and `html.light` CSS variables in `src/index.css`; persisted via `localStorage` (`pdu_theme_v1`). |
| **Certificates Gallery and Lightbox** | Displays 5 verified certificate images with issuer filtering and click-to-zoom preview containing credential ID, date, summary, and skills. | `CertificatesPage`, `CertificateLightbox` (`src/components/Overlays.tsx`), static assets in `public/assets/aistudio/`. |
| **Academic and Technical Journey** | Four timeline phases (First Year to Second Year, Semester 2), 7-category technical skills table, 7 soft-skill items, academic highlights, and summary statement. | `JourneyPage` driven by `DEFAULT_TIMELINE`, `DEFAULT_SKILL_MATRIX`, and `DEFAULT_SOFT_SKILLS`. |
| **Interactive Project Views** | `AgentOS` 5-stage architecture inspector with sub-module statuses; `SkillMatch` documented transparently as in progress. | `ProjectsPage`, `ProjectDetailPage` consuming typed `ArchNode[]` and `SkillMatchFields`. |
| **Building and Upcoming Roadmap** | Active projects, learning topics, goals, active experiments, and 4 upcoming tracks: Research Paper, Machine Learning, Deep Learning, and LLM & AI Agents. | `CurrentlyBuildingPage` driven by `DEFAULT_CURRENTLY_BUILDING.upcomingTracks`. |
| **Global Command Search** | Keyboard-driven (`Ctrl+K` / `Cmd+K`) instant search across Projects, Certificates, Knowledge (published only), Tech Lab, Skills, and Timeline. | `CommandSearchModal` (`src/components/Overlays.tsx`) using `buildSearchIndex` and `filterSearchItems`. |
| **Grounded AI Assistant** | Conversational drawer with quick prompts, compact Markdown output, clickable route citations, and a 12-question client session limit. | `PersonalAIAssistant` communicating with `POST /api/ai/chat` (`@google/genai`, `gemini-helium`). |
| **Profile and GitHub Sync** | Education, SmartBridge virtual internship, achievements, categorized skills, and live fetch of up to 6 recently updated public GitHub repositories. | `ProfessionalPage` querying `api.github.com/users/nehuub08-code/repos?sort=updated&per_page=6`. |
| **Tech Lab and Knowledge Hub** | Engineering notes (`lab-1`, `lab-2`) and published Markdown articles (`art-1`, `art-2`) with auto-extracted table of contents. | `TechLabPage`, `KnowledgeHubPage`, `SimpleMarkdown`, and `extractHeadings`. |
| **Contact Composer** | Direct Email, WhatsApp, LinkedIn, and GitHub links plus validated form generating pre-filled `mailto:` and WhatsApp links. | `ContactPage` using `validateContactForm` and `sanitizeExternalUrl`. |

### Planned / Out of Scope

- **Database and Admin CMS:** Not implemented. Portfolio content is version-controlled in `src/data/seed.ts`.
- **AgentOS Runtime Execution:** Currently represented as conceptual, experimental, and planned architecture specifications rather than live autonomous agents.
- **SkillMatch Implementation Docs:** Marked as `documentationPending: true`.
- **Downloadable Résumé PDF:** `profile.resumeUrl` and `profile.resumeFileName` are currently unconfigured.
- **URL-Synced Routing:** Navigation relies on React state rather than browser History API / React Router deep links.

---

## Technology Stack

| Category | Technology | Version | Purpose |
| :--- | :--- | :--- | :--- |
| Frontend | React | `^19.0.1` | Component architecture, hooks, state routing, and modals |
| Language | TypeScript | `^7.0.2` | Shared static typing across UI, pure logic, and server |
| Styling | Tailwind CSS + `@tailwindcss/vite` | `^4.3.3` | Responsive layouts paired with semantic CSS variables |
| Icons | `lucide-react` | `^0.546.0` | Consistent, tree-shakable vector iconography |
| Build Tool | Vite + `@vitejs/plugin-react` | `^8.3.0` / `^6.1.1` | Dev middleware inside Express and production bundling |
| Backend | Express | `^4.21.2` | Static SPA hosting, `/api/health`, and `/api/ai/chat` proxy |
| Configuration | `dotenv` | `^17.2.3` | Server-side loading of `GEMINI_API_KEY` and `PORT` |
| AI SDK | `@google/genai` (`gemini-helium`) | `^2.4.0` | Grounded Q&A via the Interactions API (`store: false`) |
| External API | GitHub REST API | v3 (public) | Live listing of public repositories for `nehuub08-code` |
| Persistence | Browser `localStorage` | Web Standard | Stores theme preference (`pdu_theme_v1`); no external database |
| Testing | Node.js Test Runner + `tsx` | Built-in / `^4.21.0` | Runs unit tests in `src/utils/portfolioLogic.test.ts` |
| Typography | Google Fonts | Web Fonts | `Space Grotesk`, `Inter`, and `JetBrains Mono` |

---

## Architecture

### System Overview

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'primaryColor': '#0F172A', 'primaryTextColor': '#F8FAFC', 'lineColor': '#64748B', 'fontFamily': 'Inter, system-ui, sans-serif' }}}%%
flowchart TB
    Visitor(["Visitor Browser"])

    subgraph Client["React 19 + TypeScript SPA (Vite)"]
        App["App.tsx<br/>State Router, Theme, Modals"]
        Pages["PublicPages.tsx<br/>11 Page Views"]
        Overlays["Overlays.tsx<br/>Search, Lightbox, AI Assistant"]
        UI["ui.tsx<br/>SimpleMarkdown, OrbitalVisual"]
        Logic["portfolioLogic.ts<br/>Search, Validation, AI Context"]
        Seed["data/seed.ts<br/>Typed Portfolio Data"]
        Storage[("localStorage<br/>pdu_theme_v1")]
    end

    subgraph Server["Express Server (server.ts)"]
        Health["GET /api/health"]
        Chat["POST /api/ai/chat<br/>Validation, 28KB Cap, Retry"]
        Assets["Vite Middleware (dev)<br/>dist/ Static SPA (prod)"]
    end

    subgraph External["External APIs"]
        Gemini["Google Gemini API<br/>@google/genai · gemini-helium"]
        GitHub["GitHub Public REST API<br/>/users/nehuub08-code/repos"]
    end

    Visitor --> App
    App --> Pages
    App --> Overlays
    Pages --> UI
    Overlays --> UI
    Pages --> Logic
    Overlays --> Logic
    App --> Seed
    App <--> Storage

    Overlays -- "POST /api/ai/chat" --> Chat
    Chat -- "interactions.create" --> Gemini
    Pages -- "GET /repos" --> GitHub
    Visitor -. "HTTP" .-> Assets
    Visitor -. "Health" .-> Health

    classDef client fill:#EFF6FF,stroke:#2563EB,stroke-width:1.5px,color:#0F172A
    classDef server fill:#ECFDF5,stroke:#059669,stroke-width:1.5px,color:#0F172A
    classDef external fill:#EEF2FF,stroke:#4F46E5,stroke-width:1.5px,color:#0F172A
    classDef storage fill:#ECFEFF,stroke:#0891B2,stroke-width:1.5px,color:#0F172A
    classDef actor fill:#F8FAFC,stroke:#475569,stroke-width:1.5px,color:#0F172A

    class App,Pages,Overlays,UI,Logic,Seed client
    class Health,Chat,Assets server
    class Gemini,GitHub external
    class Storage storage
    class Visitor actor
```

### Request and Interaction Flow

```mermaid
%%{init: {'theme': 'base', 'themeVariables': { 'actorBkg': '#0F172A', 'actorTextColor': '#F8FAFC', 'actorBorder': '#3B82F6', 'signalColor': '#475569', 'signalTextColor': '#0F172A', 'noteBkgColor': '#EFF6FF', 'noteTextColor': '#0F172A' }}}%%
sequenceDiagram
    actor User as Visitor
    participant SPA as React SPA
    participant Logic as portfolioLogic.ts
    participant API as Express (/api/ai/chat)
    participant AI as Gemini API

    User->>SPA: Load application
    SPA-->>User: Render Home with seed.ts data and persisted theme

    Note over User,Logic: Global Search (Ctrl+K / Cmd+K)
    User->>SPA: Enter search term
    SPA->>Logic: buildSearchIndex() + filterSearchItems()
    Logic-->>SPA: Published results only (drafts excluded)
    SPA-->>User: Navigate to selected section

    Note over User,AI: Grounded AI Assistant (max 12 requests/session in UI)
    User->>SPA: Submit question
    SPA->>Logic: buildPublicAiContext() + deriveAssistantSources()
    SPA->>API: POST /api/ai/chat { query, publicContext }
    API->>API: Validate query (1–1,200 chars), truncate context (28,000 chars)
    API->>AI: interactions.create (store: false, up to 3 attempts)
    AI-->>API: interaction.output_text
    API-->>SPA: 200 { text } (or structured 4xx/5xx error)
    SPA-->>User: Render safe Markdown answer and route source links

    Note over User,Logic: Contact Outreach Flow
    User->>SPA: Submit validated contact form
    SPA->>Logic: validateContactForm() (honeypot, email regex, min length)
    Logic-->>SPA: { ok: true }
    SPA-->>User: Reveal pre-filled mailto: and WhatsApp links
```

---

## Project Structure

```text
.
├── .env.example                 # Environment variable template (no secrets)
├── .gitignore                   # Excludes node_modules, dist, build, coverage, .env*, logs
├── brain.md                     # Architecture memory, invariants, and maintenance notes
├── bun.lock                     # Workspace lockfile
├── docs/
│   └── banner.svg               # Vector README header graphic
├── index.html                   # HTML entry point, SEO/OG metadata, Google Fonts
├── metadata.json                # Platform metadata and server-side Gemini capability flag
├── package.json                 # Dependencies and scripts
├── server.ts                    # Express server, Vite middleware, /api/health, /api/ai/chat
├── tsconfig.json                # TypeScript configuration (ES2022, noEmit)
├── vite.config.ts               # React + Tailwind v4 plugins and asset copy hook
├── public/
│   └── assets/aistudio/         # 5 verified certificate JPEG images served at /assets/aistudio/*
└── src/
    ├── main.tsx                 # React root mount
    ├── index.css                # Tailwind v4 import, dark/light CSS variables, animations
    ├── types.ts                 # Shared TypeScript interfaces and status unions
    ├── App.tsx                  # Shell layout, state router, navigation, overlays
    ├── data/
    │   └── seed.ts              # Structured portfolio data (profile, skills, certs, projects)
    ├── components/
    │   ├── ui.tsx               # StatusBadge, GlassCard, SimpleMarkdown, OrbitalUniverseVisual
    │   ├── Overlays.tsx         # CommandSearchModal, CertificateLightbox, PersonalAIAssistant
    │   └── PublicPages.tsx      # 11 public page views
    └── utils/
        ├── storage.ts           # Theme localStorage persistence and seed loader
        ├── portfolioLogic.ts    # Pure logic: headings, search, AI context, validation, URLs
        └── portfolioLogic.test.ts # Unit test suite (5 passing tests)
```

---

## Technical Highlights

<details>
<summary><b>Decoupled Pure Logic (<code>src/utils/portfolioLogic.ts</code>)</b></summary>
<br/>

Core domain operations are implemented as pure functions without React dependencies so they can be unit-tested directly under `node:test`:

- `extractHeadings(markdown)` skips fenced code blocks so Python `#` comments are not treated as headings.
- `buildSearchIndex(data)` indexes projects, certificates, published articles only, Tech Lab notes, skills, and timeline items.
- `buildPublicAiContext(data)` projects public fields only and strips drafts.
- `validateContactForm(input)` enforces a hidden honeypot field, email format check, and 10-character minimum message length.
- `sanitizeExternalUrl(url)` restricts outbound URLs to `http://` and `https://`.

```ts
export function sanitizeExternalUrl(url: string): string {
  const trimmed = url.trim();
  if (!trimmed) return '';
  if (/^https?:\/\//i.test(trimmed)) return trimmed;
  return '';
}
```
</details>

<details>
<summary><b>Server-Side Gemini Grounding and Retry Backoff (<code>server.ts</code>)</b></summary>
<br/>

`POST /api/ai/chat` validates request shape, caps serialized context at `28,000` characters, injects strict grounding rules into `system_instruction`, disables server-side conversation storage (`store: false`), and retries up to 3 total attempts on transient `429`, `500`, `503`, and `RESOURCE_EXHAUSTED` responses (`800ms` then `1600ms`).

```ts
const interaction = await ai.interactions.create({
  model: 'gemini-helium',
  input: query,
  system_instruction: systemInstruction,
  generation_config: { thinking_level: 'minimal' },
  store: false,
});
```
</details>

<details>
<summary><b>CSS-Variable Dark and Light Theming (<code>src/index.css</code>)</b></summary>
<br/>

Semantic tokens under `:root` and `html.light` handle surface, border, and foreground swaps cleanly, paired with calibrated light-mode accent overrides (`#0e7490` cyan, `#2563eb` blue, `#047857` emerald) to maintain strong readability on white surfaces.
</details>

<details>
<summary><b>Safe Markdown Rendering (<code>src/components/ui.tsx</code>)</b></summary>
<br/>

`SimpleMarkdown` parses headings, fenced code blocks, lists, bold spans, and inline code into React nodes directly without `dangerouslySetInnerHTML`, reducing XSS exposure from rendered notes or LLM output.
</details>

---

## Data Model and Persistence

No external database is used. All portfolio records are returned by `createInitialPortfolioData()` in `src/data/seed.ts` and validated against interfaces in `src/types.ts`:

- `profile` and `settings`
- `skills` (20 entries across 7 categories), `skillMatrix` (7 rows), `softSkills` (7 entries)
- `education` (1 record), `experiences` (1 SmartBridge virtual internship record)
- `certifications` (5 entries mapped to JPEG proofs in `public/assets/aistudio/`), `achievements` (4 entries)
- `projects` (`agentos` with 5 architecture stages; `skillmatch` flagged `documentationPending`)
- `techLab` (2 notes), `articles` (2 published articles), `timeline` (4 phases), `currentlyBuilding` (4 upcoming tracks)

**Browser `localStorage`:**
- `pdu_theme_v1` persists `'dark' | 'light'`.
- `pdu_neha_borkar_v2` is referenced by `savePortfolioData()` in `src/utils/storage.ts`, currently unused because `loadPortfolioData()` always returns fresh seed data.

---

## API Reference

### Backend Endpoints (`server.ts`)

| Method | Endpoint | Authentication | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/health` | None | Returns `{ ok: true, aiConfigured: boolean }`. |
| `POST` | `/api/ai/chat` | None | Proxies visitor questions to Gemini with grounding constraints and retry backoff. |

#### `POST /api/ai/chat`

Request body:

```json
{
  "query": "What certifications has Neha completed?",
  "publicContext": {
    "profile": { "...": "..." },
    "certifications": [ "..." ]
  }
}
```

Success response (`200 OK`):

```json
{
  "text": "Neha Borkar has completed 5 certifications: ..."
}
```

Error codes: `400` (missing or >1,200-character query), `403` (invalid/denied API key), `429` (quota reached), `502` (empty model output or upstream failure), `503` (missing or placeholder `GEMINI_API_KEY`), `500` (unexpected server error).

### External Client-Side API

| Method | URL | Authentication | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `https://api.github.com/users/{githubUsername}/repos?sort=updated&per_page=6` | None | Fetches up to 6 recently updated public GitHub repositories with explicit loading and error states. |

---

## Screenshots

Verified local captures were generated with headless Chromium (`playwright-cli`) against `http://localhost:3000`:

| View | Theme and Viewport | Local Capture Path |
| :--- | :--- | :--- |
| Home (Hero, Orbital Diagram, KPI Strip) | Dark, `1440x900` | `.playwright-cli/neha-dark-home.png` |
| Home (Hero, Orbital Diagram, KPI Strip) | Light, `1440x900` | `.playwright-cli/neha-light-home.png` |
| Certificates Gallery (5 Proofs, Filters) | Light, `1440x900` | `.playwright-cli/neha-certs-light-v2.png` |
| Academic and Technical Journey | Dark, `1440x900` | `.playwright-cli/neha-journey-dark.png` |
| Currently Building and Upcoming Roadmap | Dark, `1440x900` | `.playwright-cli/neha-building-dark.png` |
| Mobile Home View | Dark, `390x844` | `.playwright-cli/neha-mobile-home.png` |

Before publishing to GitHub, copy selected captures into a tracked `docs/screenshots/` directory and embed them with relative Markdown image paths.

---

## Getting Started

### Prerequisites

- Node.js `20+` (`22.6+` if invoking `npm start` directly with native TypeScript execution)
- npm
- A Google Gemini API key (optional; required only for live `/api/ai/chat` responses)

### Local Development

```bash
# 1. Clone the repository (replace with your published repository URL)
git clone <repository-url>
cd <repository-folder>

# 2. Install dependencies
npm install

# 3. Configure environment variables (optional for AI Assistant)
cp .env.example .env

# 4. Start Express + Vite on http://localhost:3000
npm run dev
```

### Verification and Production Build

```bash
npm run lint
npm run build
npx --yes tsx --test src/utils/portfolioLogic.test.ts
NODE_ENV=production npx tsx server.ts
```

> **Note:** `package.json` defines `"start": "node server.ts"`, which requires a Node.js runtime supporting native TypeScript execution. Use `NODE_ENV=production npx tsx server.ts` on standard Node 20 environments.

---

## Environment Variables

| Variable | Purpose | Required |
| :--- | :--- | :--- |
| `GEMINI_API_KEY` | Authenticates server-side `@google/genai` calls on `POST /api/ai/chat`. | Optional (AI only) |
| `PORT` | Express HTTP port (defaults to `3000`). | Optional |
| `NODE_ENV` | Set to `production` to serve static files from `dist/`. | Optional |
| `APP_URL` | Hosting URL declared in `.env.example` (not directly referenced in application code). | Optional |
| `DISABLE_HMR` | Disables Vite HMR and file watching when set to `true` in `vite.config.ts`. | Optional |

---

## Engineering Challenges and Decisions

| Challenge | Cause | Resolution | Outcome |
| :--- | :--- | :--- | :--- |
| API key isolation with single-port DX | Direct browser calls to Gemini expose credentials. | Mounted Vite dev middleware inside Express (`server.ts`) and proxied requests via `/api/ai/chat`. | Single origin (`:3000`) with zero client-side key exposure. |
| Light-mode contrast on nested dark classes | Legacy components used hardcoded dark hex tokens. | Added CSS custom properties and calibrated overrides (`#0e7490`, `#2563eb`, `#047857`) in `src/index.css`. | Clear contrast across both themes without rewriting every card. |
| Grounding and draft leakage prevention | Unfiltered context allows hallucinated claims or draft exposure. | Added `buildPublicAiContext` projection, strict system instructions, and `store: false`. | Responses remain scoped to verified public portfolio entries. |
| Honest project status reporting | Conceptual diagrams are often presented as finished products. | Added `ArchStatus` badges and `documentationPending` flags across project specs. | Reviewers can distinguish implemented work from planned modules. |
| Safe Markdown rendering | `dangerouslySetInnerHTML` risks XSS vulnerabilities. | Implemented `SimpleMarkdown` to produce React nodes directly. | Zero raw HTML injection across articles, notes, and AI replies. |

---

## Testing and Verification

| Check | Command | Status |
| :--- | :--- | :--- |
| Unit Tests | `npx --yes tsx --test src/utils/portfolioLogic.test.ts` | Passed (`5/5`) |
| Type Check | `npm run lint` (`tsc --noEmit`) | Passed (`0` errors) |
| Production Build | `npm run build` (`vite build`) | Succeeded |
| Browser Checks | `playwright-cli` (`1440x900`, `390x844`) | Verified dark/light themes, `5/5` certificate images loaded, Journey, Building, Contact validation and links, zero horizontal overflow, `0` console errors/warnings |

**Known Limitations:** No automated API integration tests for `/api/health` or `/api/ai/chat`, no E2E test script inside `package.json`, client-side chat limit resets on page reload, and routing is state-based rather than URL-synced.

---

## Security Considerations

- **Implemented:** Server-side `GEMINI_API_KEY` isolation, `.gitignore` rules for `.env*`, `1mb` Express JSON limit, query length validation (`1–1,200` chars), `28,000`-character context cap, `store: false`, XSS-safe `SimpleMarkdown`, `sanitizeExternalUrl`, and hidden honeypot validation on the contact form.
- **Recommended for Public Deployment:** Server-side IP rate limiting (`express-rate-limit`), loading grounding context on the server rather than trusting client-supplied `publicContext`, and standard HTTP security headers (`helmet` / Content-Security-Policy).

---

## Roadmap

1. Migrate navigation to URL-synced routing (React Router or History API) for direct shareable links.
2. Move AI grounding context construction server-side and add rate limiting to `POST /api/ai/chat`.
3. Add a downloadable résumé PDF via `profile.resumeUrl`.
4. Commit selected verification screenshots to `docs/screenshots/` and embed them directly in this README.
5. Add automated API integration tests for `/api/health` and `/api/ai/chat`.
6. Transition `AgentOS` and `SkillMatch` modules from specification status to verified live implementations.
7. Add caching or fallback handling for unauthenticated GitHub REST API rate limits.

---

## Author

**Neha Vinod Borkar**  
B.Tech — Computer Engineering (Second Year, Semester 2)  
D.Y. Patil College of Engineering and Innovation, Varale  
Academic Standing: `9.27` CGPA | `9.50` Semester 1 SGPA  

Focus Areas: AI/ML Engineering, AI Agent Development, LLM-based Applications, and Full-Stack Web Development (Python, React.js, FastAPI, SQL).

- GitHub: [github.com/nehuub08-code](https://github.com/nehuub08-code)
- LinkedIn: [linkedin.com/in/neha-borkar-a6a6ba390](https://www.linkedin.com/in/neha-borkar-a6a6ba390/)
- Email: [nehaborkar2408@gmail.com](mailto:nehaborkar2408@gmail.com)

---

## License

No license has been specified for this repository. `package.json` sets `"private": true`, and no `LICENSE` file is currently present.
