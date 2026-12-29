# PubPulse — Implementation Guide

This guide covers building, locally verifying, and remotely deploying **PubPulse**, a modern research consensus & contradiction mapper powered by **Europe PMC / PubMed**, **Next.js (App Router)**, and **Google Gemini (free tier)**.

---

## 1. Architecture Overview

```mermaid
flowchart LR
    U["User (Question + Year/Count Filters)"] --> UI["Next.js Client UI (Consensus + Matrix)"]
    UI --> API["POST /api/research"]
    API --> C["In-Memory / KV Cache"]
    API --> PMC["Europe PMC REST API (Abstracts JSON)"]
    PMC --> G["Google Gemini Flash (@google/genai)"]
    G --> V["Zod Batch Validation + Aggregation"]
    V --> UI
```

Using **Europe PMC REST API** first gives clean JSON (no brittle XML parsing required) while still returning real `PMID` / `DOI` links to PubMed. You can optionally add NCBI PubMed E-utilities as a secondary source.

---

## 2. Project Directory Structure

```text
pubpulse/
├── src/
│   ├── app/
│   │   ├── layout.tsx
│   │   ├── globals.css
│   │   ├── page.tsx                    # Search workspace + results dashboard
│   │   └── api/
│   │       └── research/route.ts       # POST query -> fetch abstracts -> Gemini classify
│   ├── components/
│   │   ├── ResearchSearchBar.tsx       # Question input, filters, sample topic pills
│   │   ├── ConsensusMeter.tsx          # Stacked agree/mixed/contradict bar + KPIs
│   │   ├── ConsensusTimeline.tsx       # Recharts year-over-year stance chart
│   │   ├── SynthesisBrief.tsx          # Agreements, contradictions, research gaps
│   │   ├── EvidenceTable.tsx           # @tanstack/react-table sortable paper matrix
│   │   ├── PaperDrawer.tsx             # Full abstract + extracted claim + PubMed link
│   │   └── ExportButton.tsx            # Markdown/CSV brief export
│   ├── lib/
│   │   ├── europepmc.ts                # Europe PMC JSON search helper
│   │   ├── pubmed.ts                   # Optional NCBI E-utilities helper
│   │   ├── gemini.ts                   # Batched stance/claim extraction + synthesis
│   │   ├── schemas.ts                  # Zod schemas
│   │   ├── aggregate.ts                # Deterministic consensus math (counts, % by year)
│   │   ├── cache.ts                    # TTL cache keyed by normalized query + filters
│   │   └── samples.ts                  # Pre-cached sample queries for instant demos
├── .env.example
├── .env.local
├── next.config.ts
├── package.json
└── README.md
```

---

## 3. Dependencies & Scaffold Commands

```bash
npx create-next-app@latest app --typescript --tailwind --eslint --app --src-dir --import-alias "@/*"
cd app

npm install @google/genai zod recharts @tanstack/react-table lucide-react clsx tailwind-merge

npx shadcn@latest init -y
npx shadcn@latest add button card badge input select sheet tabs table skeleton separator tooltip
```

---

## 4. Environment Variables

Create `.env.example` and `.env.local`:

```bash
# Required for live literature synthesis
GEMINI_API_KEY=your_gemini_api_key_here
GEMINI_MODEL=gemini-2.5-flash

# Optional: increases NCBI E-utilities rate limit if enabled
NCBI_API_KEY=

# Optional: serve curated sample results without calling Gemini
DEMO_MODE=false
```

---

## 5. Free Public API Integration

### A. Europe PMC JSON API (`src/lib/europepmc.ts`)
```text
GET https://www.ebi.ac.uk/europepmc/webservices/rest/search
  ?query={encodedQuery} AND PUB_YEAR:[{minYear} TO {maxYear}] AND HAS_ABSTRACT:Y
  &format=json
  &pageSize={limit}
  &resultType=core
```
Extract for each paper:
- `id` / `pmid` / `doi`
- `title`
- `authorString`
- `journalTitle`
- `pubYear`
- `abstractText` (strip simple HTML tags, cap at ~1,500 chars)
- `citedByCount`

### B. Optional NCBI PubMed E-utilities (`src/lib/pubmed.ts`)
- Search IDs: `https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=pubmed&term=...&retmode=json`
- Fetch XML details: `https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=pubmed&id=...&retmode=xml`

---

## 6. Gemini Integration & Structured Schema

Process papers in **1–2 batched calls** (e.g., 10–12 abstracts per call) to minimize free-tier RPM usage:

```ts
// src/lib/schemas.ts
import { z } from "zod";

export const PaperClaimSchema = z.object({
  pmid: z.string(),
  stance: z.enum(["supports", "mixed", "contradicts", "insufficient"]),
  studyType: z.enum([
    "meta_analysis",
    "rct",
    "observational",
    "animal_or_invitro",
    "review",
    "other",
  ]),
  sampleSize: z.string(),
  keyFinding: z.string(),
  limitation: z.string(),
});

export const ResearchResponseSchema = z.object({
  query: z.string(),
  overallVerdict: z.enum([
    "strong_consensus",
    "moderate_consensus",
    "mixed_evidence",
    "emerging_or_limited",
  ]),
  synthesis: z.object({
    summary: z.string(),
    agreements: z.array(z.string()),
    contradictions: z.array(z.string()),
    researchGaps: z.array(z.string()),
  }),
  claims: z.array(PaperClaimSchema),
});
```

### Prompt Rules
- Evaluate *strictly* against the user's question and the provided abstract text.
- Mark studies without clear directional evidence as `insufficient` rather than guessing.
- Never fabricate PMIDs—return only IDs present in the input payload, and enforce that check in TypeScript (`src/lib/aggregate.ts`).
- Compute all percentages and timeline buckets **deterministically in code**, never letting the LLM invent percentages.

---

## 7. Modern UI Requirements

- **Hero Search Bar:** Clean centered input that shrinks to a sticky header once results load; include 3 sample topic pills (*"Creatine & sleep-deprived cognition"*, *"Intermittent fasting & blood sugar"*, *"Probiotics & anxiety"*).
- **Consensus Meter Card:** Color-coded horizontal stacked bar (`Supports` emerald / `Mixed` amber / `Contradicts` rose / `Insufficient` slate) + total papers analyzed + meta-analysis/RCT count badges.
- **Consensus Timeline:** Recharts stacked bar chart grouped by publication year.
- **Synthesis Brief:** Clean 3-part card (`Where Studies Agree`, `Where They Disagree`, `Open Research Gaps`).
- **Evidence Matrix (`@tanstack/react-table`):** Filter by stance and study type, sort by year/citations, click row to open `PaperDrawer` with highlighted abstract and direct PubMed link (`https://pubmed.ncbi.nlm.nih.gov/{pmid}/`).
- **Export:** One-click copy as Markdown brief or download CSV.

---

## 8. Local Launch & Verification

1. Start the dev server:
   ```bash
   npm run dev
   ```
2. Verify in browser at `http://localhost:3000`:
   - Click a sample topic pill; confirm Consensus Meter, Timeline, Synthesis Brief, and Evidence Table populate.
   - Filter table to `Contradicts` or `RCT` and verify row counts update.
   - Click a row → verify `PaperDrawer` shows the real abstract and working PubMed link.
   - Test CSV / Markdown export download.
   - Confirm mobile layout stays readable without horizontal overflow.
3. Smoke-test API endpoint:
   ```bash
   curl -X POST http://localhost:3000/api/research \
     -H "Content-Type: application/json" \
     -d '{"query":"creatine cognitive performance sleep deprivation","maxPapers":10,"minYear":2015}'
   ```
4. Static checks & production build:
   ```bash
   npm run lint
   npx tsc --noEmit
   npm run build
   npm run start
   ```

---

## 9. Remote Host Deployment (Vercel)

1. Push the project to a GitHub repository.
2. Import the repo into **Vercel** (`Add New → Project`).
3. Configure Environment Variables:
   - `GEMINI_API_KEY`
   - `GEMINI_MODEL` (`gemini-2.5-flash`)
   - `NCBI_API_KEY` *(optional)*
4. Deploy and verify on `https://pubpulse.vercel.app` (or assigned URL):
   - Test a live query not in cache.
   - Confirm PubMed/Europe PMC links open correctly.
   - Verify `GEMINI_API_KEY` never leaks to client bundles.
   - Set `export const maxDuration = 30;` on `/api/research/route.ts` if fetching/summarizing 20+ abstracts.

---

## 10. Suggested Build Milestones
- **Days 1–2:** Next.js setup + Europe PMC fetcher + raw search results table.
- **Days 3–4:** Gemini batched claim extraction + Zod validation + deterministic consensus aggregation.
- **Days 5–6:** Consensus Meter + Timeline chart + Synthesis Brief + `PaperDrawer` + Export.
- **Day 7:** Caching, error/empty states, local verification, Vercel deploy.
