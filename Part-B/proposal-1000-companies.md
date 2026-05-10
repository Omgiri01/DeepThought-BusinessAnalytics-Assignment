# Proposal: Scaling to 1000 ICP-Qualified Companies in 30 Days

## 1. Goal & Constraints
**Objective:** Deliver a verified, fully scored list of 1000 "Federer" ICP companies (Rs.50Cr–Rs.500Cr revenue, promoter-driven, specialty manufacturing, technical DM, active growth) within 1 month.
**Constraints:** High quality bar (strict evidence requirement for 6 criteria). Assuming a 30% yield rate from initial sourcing to final pass, the initial universe must be at least 3,500 to 4,000 companies.

## 2. Overall Architecture
The process will be structured as an automated funnel, utilizing programmatic sourcing, LLM-based web analysis, and targeted human Quality Assurance (QA).

```text
Universe (3500-4000 companies)
    ↓ API & Directory Scraping (Python)
Screened pool (2000-2500)
    ↓ Automated Web Scraping & LLM Scoring (Claude Haiku/Gemini)
First-pass qualified (1200-1400)
    ↓ Human QA on borderline + low-confidence scores
Final verified list (1000)
```

## 3. Weekly Execution Plan

### Week 1: Universe Generation (Top of Funnel)
**Goal:** Build a list of 4,000 companies across India with basic metadata (Name, Website, Location).
**Sources:**
1.  **DSIR Directory (Department of Scientific and Industrial Research):** Download and parse the public list of companies with recognized in-house R&D units. This guarantees a baseline of technical differentiation (C3/C4).
2.  **Trade Exhibitor Lists:** Scrape exhibitor directories from major trade shows (CPHI India, BioAsia, ELECRAMA, IMTEX). Exhibiting is a strong proxy for active growth (C6).
3.  **BSE SME / NSE Emerge Lists:** Pull the list of small-cap manufacturing companies. Financials and basic structure are readily available.
4.  **USFDA / EU-GMP Facility Registries:** Filter global registries for Indian manufacturing locations. Guarantees physical manufacturing (C1) and differentiation (C3).
**Automation:** Use Python with `Playwright` and `BeautifulSoup` to scrape directories. Use Google Custom Search API to find missing URLs. Deduplicate via fuzzy string matching on company names.

### Week 2: Data Enrichment & AI Scoring
**Goal:** Scrape company websites and score against the 6 criteria.
**Process:**
1.  **Web Scraping:** A distributed Playwright script navigates to the Homepage, "About Us", "Products", and "News/Press" of each company. Text content is extracted, cleaned, and truncated to ~8,000 tokens per company.
2.  **AI Pipeline:** Pass the scraped text to a fast, cost-effective LLM (like Claude 3 Haiku or Gemini 1.5 Flash) with a strictly formatted system prompt.
    -   *Prompt Design:* Instruct the LLM to output a JSON object containing the 6 criteria scores (Weak/Moderate/Strong), a 1-line evidence string for each, the revenue band (if identifiable), and a confidence score for its assessment.
3.  **Hard Filters:** The script automatically drops companies if the LLM flags them as "traders", "distributors", "CROs", or if revenue explicitly exceeds Rs. 500 Cr.

### Week 3: Human QA & Refinement
**Goal:** Clean up the "Borderline" cases and verify the AI's logic.
**Process:**
1.  **Categorization:** Split the AI output into three buckets:
    -   *Strong Pass (Score > 80, High Confidence):* Spot check 10%.
    -   *Borderline (Score 50-80, or Low Confidence):* 100% Manual Review.
    -   *Fail (Score < 50):* Discard.
2.  **Re-scoring:** For Borderline cases, run the data through a more capable model (like Claude 3.5 Sonnet or Gemini 1.5 Pro) for a secondary opinion.
3.  **Human Verification:** A human researcher spends 3-4 hours daily verifying the borderline list. This involves manual LinkedIn searches to verify the Decision Maker (C4) and MCA checks via third-party tools (like Tofler) to verify revenue and independent ownership.

### Week 4: Final Assembly & Personalization
**Goal:** Finalize the 1000 company list and prepare the outreach hooks.
**Process:**
1.  **Final Pruning:** Consolidate the verified lists. If the list falls short of 1000, trigger a targeted LinkedIn Sales Navigator extraction for technical founders in target cities to top up the funnel.
2.  **Personalization Hook Generation:** For the final 1000, use a highly prompted LLM call. Input the company's specific "What they make" and "C3 Evidence," and instruct the LLM to write a single, non-cheesy, factual opening line acknowledging their niche.
3.  **Deliverables:** Compile the final CSV, the methodology documentation, and the complete codebase used for extraction and scoring.

## 4. Quality Control & Error Handling
-   **Hallucination Prevention:** The LLM prompt strictly requires *exact quoting* from the scraped text for its evidence strings. If it cannot quote it, it must score it 'Weak'.
-   **False Positive Mitigation (C3/C4):** The AI is explicitly prompted that "ISO 9001" does not equal strong differentiation, and a generic "B.Tech" does not automatically equal a deep technical moat compared to a PhD or ex-ISRO scientist.
-   **Revenue Blindspots:** Private MSME revenues are rarely on their websites. We rely on BSE SME data where available, employee count proxies on LinkedIn, and fallback to Tofler/Zauba Corp checks during the Week 3 QA phase to prune >500Cr outliers.
