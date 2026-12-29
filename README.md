# PubPulse — Research Consensus & Contradiction Mapper

> A text-first AI literature synthesis app that queries real **PubMed / Europe PMC** abstracts and uses **Google Gemini (free tier)** to map where peer-reviewed studies **agree, mix, or contradict** each other—complete with clickable citations and consensus timelines.

> [!NOTE]
> See [IMPLEMENTATION.md](./IMPLEMENTATION.md) for the full step-by-step build, local launch, and remote deployment guide. See [../ANALYSIS.md](../ANALYSIS.md) for the cross-project comparison.

---

## Problem Statement
Searching PubMed for a health or science question returns hundreds of dense abstracts. Students, clinicians, and writers spend hours trying to tell whether the latest evidence actually supports a claim, depends on study quality, or contradicts earlier papers.

## Target Users & Common Use Cases
- **Target users:** College researchers, pre-med/bio/public-health students, medical writers, health journalists, and evidence-minded readers.
- **Common use cases:**
  - Checking consensus on questions like *"creatine and cognitive performance in sleep deprivation"* or *"SSRI therapy and gut microbiome composition"*.
  - Preparing literature reviews, slide decks, or medical-communications briefs with real PubMed citations.
  - Spotting research gaps (e.g., few RCTs, small sample sizes, outdated findings).

## Key Features
- **Natural-language query input:** Enter any health/biomedical question + optional filters (year range, max papers: 10–25, study type preference).
- **One-click sample topics:** Instant presets demonstrating consensus, mixed evidence, and controversial topics.
- **Real literature retrieval:** Pulls titles, authors, publication years, journal names, study types, and abstracts directly from PubMed E-utilities (or Europe PMC JSON API).
- **AI structured claim extraction:** Gemini classifies each paper as `Supports`, `Mixed / Conditional`, or `Contradicts`, extracts sample size/population/design (RCT, meta-analysis, observational, animal), and distills a 1-sentence finding.
- **Consensus Meter & Evidence Matrix:** Stacked consensus bar, year-by-year trend chart showing how findings evolved, and a sortable/filterable paper table linking directly to PubMed.
- **Research Gap Brief:** Gemini highlights key disagreements, methodological limitations, and open questions grounded in the retrieved set.

## Modern UI Design
- **Aesthetic:** Editorial research workspace (crisp typography, calm neutral surfaces, subtle borders, light/dark mode).
- **Layout:** Hero search bar → top KPI/Consensus Meter card + Consensus Over Time chart → AI Synthesis Brief (Agreements / Contradictions / Gaps) → filterable Evidence Matrix table with slide-over Abstract & Claim Inspector.
- **UX polish:** Inline citation chips (`[PMID: ...]`), stance badges (`emerald` / `amber` / `rose`), skeleton cards during batch processing, and CSV/Markdown brief export.

## Tech Stack & Data Sources
| Layer | Choice |
| :--- | :--- |
| Framework | Next.js (App Router, TypeScript) |
| Styling & UI | Tailwind CSS, `shadcn/ui`, `lucide-react` |
| Visualization & Tables | Recharts (consensus bar & timeline) + `@tanstack/react-table` |
| Validation | `zod` |
| AI Integration | Google Gemini Flash via `@google/genai` (batched structured JSON extraction) |
| Public APIs (free, no key) | **Europe PMC REST API** (clean JSON) and/or **NCBI PubMed E-utilities** (`esearch`/`efetch`) |
| Caching (optional) | In-memory LRU / Upstash Redis (avoids re-summarizing identical queries) |
| Hosting | Vercel (zero-config Next.js) |

## Engineering Effort & MVP Scope
- **Estimated effort:** **Low–Medium (~1 week solo)**
- **Main technical challenges:** Handling PubMed XML (or opting for Europe PMC JSON for simplicity), batching abstracts cleanly within Gemini free-tier rate limits, and keeping stance classifications consistent across runs.

## Commercial Potential & Web Naming
- **Monetization path:** **Strongest short-term path to first dollar.** Proven market (similar category to Consensus, Elicit, and Scite) with **Very Low regulatory risk** because it synthesizes public literature rather than diagnosing patients. Sellable as freemium SaaS ($15–$40/mo) or niche B2B briefs (medical affairs, nutritionists, systematic-review prep).
- **Web name verdict:** `PubPulse` is short and memorable (`pubpulse.vercel.app`). Note "Pub" can feel ambiguous outside science and "Pulse" is crowded in health tech—verify trademark/domain conflicts before launching commercially.

## Quickstart (Local & Remote)
1. Follow [IMPLEMENTATION.md](./IMPLEMENTATION.md) to scaffold the Next.js app in this directory (or a dedicated repo).
2. Configure `GEMINI_API_KEY` (and optional `NCBI_API_KEY` for higher PubMed rate limits) in `.env.local`.
3. Run locally:
   ```bash
   npm install
   npm run dev
   ```
   Open `http://localhost:3000` and test with a sample query.
4. Deploy remotely to Vercel via GitHub or `vercel --prod` with `GEMINI_API_KEY` configured in project settings.

## Disclaimer
> **Educational & Research POC:** Summaries and stance labels are AI-generated from paper abstracts only (not full-text critical appraisal). Always verify clinical decisions and citations against the original peer-reviewed publications.
