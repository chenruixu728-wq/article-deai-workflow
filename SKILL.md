---
name: article-deai-workflow
description: >-
  End-to-end de-AI and academic quality workflow for long-form reports, essays,
  and papers across Markdown, DOCX, LaTeX, and PDF pipelines. Bundles the
  `blader/humanizer` (v4.0.0) surface-de-AI rulebook alongside free dual-proxy
  AI detection (ZeroGPT + Scribbr/QuillBot), targeted StealthWriter
  perplexity-breaking with minimal-diff technical repair, and a final
  rubric-aligned scalpel logic/data audit. Use when the user asks to lower AI
  detection rate, pass strict AI checkers (e.g., Turnitin <20%), or
  deplagiarize a draft without losing factual, mathematical, or formatting
  accuracy.
---

# Article De-AI & Academic Precision Workflow

Drive strict neural AI-detection rates down into the safety zone (proven
progression: `~100%` baseline -> `~69%` after surface humanization -> `<20%` /
`*%` after targeted perplexity-breaking + minimal-diff repair) while passing
rubric-level academic, logical, and formatting standards.

**Self-contained progressive-disclosure references (zero external skill dependencies):**
- Before **Stage 1** surface humanization, read [humanizer-rules.md](./references/humanizer-rules.md) (bundled `blader/humanizer` v4.0.0 rulebook, MIT; see [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md)).
- Before **Stage 3** repair, read [ai-patterns-and-repair-checklist.md](./references/ai-patterns-and-repair-checklist.md).
- When calibrating minimal-diff repair or Stage 5 scalpel edits, read [rewrite-examples.md](./references/rewrite-examples.md).

---

## Core Guardrails

1. **Default to Blind Pre-Submission Mode**: Assume NO paid official report (e.g., Turnitin) exists upfront. Use **ZeroGPT** (perplexity proxy) + **Scribbr / QuillBot** (stylistic proxy) to measure and converge risk before any paid check or submission. Use an official report only as an optional rescue map if the user supplies one.
2. **Never Waste a Pass Over-Splitting Into Bullets**: Empirically, shattering normal prose into dozens of bullet points only yields marginal drops (e.g., `69% -> 56%`) while hurting academic cohesion. Preserve clean paragraph structure unless the genre requires lists.
3. **White-Zone Immunity**: Never modify paragraphs, sentences, or captions already verified `0%` on ZeroGPT (or marked human/white in an official report).
4. **`>=85%` Retention on Technical Repair (Typically `85%–98%`)**: After running StealthWriter, repair ONLY concrete factual, mathematical, identifier, citation, or grammar defects. Never re-polish plain phrasing back into sleek LLM prose (or make extra edits just to drop below `95%`), or the AI score rebounds.
5. **Final Rubric Scalpel Pass (`<2%` Churn)**: After clearing AI targets, audit against the assignment rubric/marking scheme and apply surgical fixes (`<2%` total prose churn) ONLY for severe academic, logical, or data errors so the cleared AI score stays intact.
6. **Non-Destructive Versioning & Metadata Hygiene**: Write every iteration to a new version (`<version_n+1>`), never overwrite `<version_n>`, omit draft version tags (`v01`, `v02`) from page footers unless requested, and NEVER mention de-AI/humanizer tool names in deliverable metadata (`version.json`, README, changelogs, document properties).

---

## Staged SOP

### Stage 0: Intake, Requirements Check & Invariant Lock
- **Goal**: Lock source-of-truth files, submission requirements, formatting rules, and immutable facts before any text changes.
- **Actions**:
  1. Inspect `<source_file>`, build scripts/templates, and `<rubric_file>` (check page/word limits, required sections, header/footer rules, and version conventions).
  2. Extract an **Invariant Manifest**: every exact number, formula/inequality, code/API identifier, proper noun, citation marker (`[1]..[N]`), figure/table cross-reference (`Figure N`, `Table N`), and dynamic variable binding.
  3. Separate scannable **body prose** from non-prose sections (references, raw table cells, source-code appendices).
- **Output Format**: Intake table (`Source | Prose Words | Invariants Count | Format/Limit Rules | Footer Policy`) + open questions.
- **⏸️ PAUSE GATE 1 (Wait for User Confirmation)**: Confirm target AI threshold (default: ZeroGPT `<=15%–20%`, Scribbr `<=5%`, Turnitin `<20%`), target register/genre, StealthWriter daily quota availability, `<rubric_file>` location, and whether any prior official detector report exists.

### Stage 1: Surface Humanization (Bundled `humanizer` Rules) + Dual-Proxy Baseline
- **Goal**: Strip surface AI tells into a clean base draft and obtain a zero-cost dual-proxy risk map.
- **Actions**:
  1. Read [humanizer-rules.md](./references/humanizer-rules.md) and apply the bundled **`blader/humanizer`** rulebook across body prose (keeping coherent paragraphs; do NOT touch tables, references, code, or invariants). For long documents, shard non-overlapping sections in parallel and verify invariants before compiling `<version_n+1>`.
  2. Extract body prose into detector-safe chunks (`<=850` words / `<=15,000` chars) matching natural section boundaries.
  3. Run free dual-proxy scans ONLY through a **real interactive browser** (NEVER use `curl`, Python `requests`, or HTTP scripts, which immediately trigger Cloudflare `403` on ZeroGPT/Scribbr):
     - **ZeroGPT** (`https://www.zerogpt.com/`): perplexity-sensitive proxy; record chunk `%` and exact flagged paragraphs. Note: ZeroGPT frequently renders ad overlays that block clicks or obscure the textarea—dismiss/close overlays or scroll/refocus the input element rather than misdiagnosing DOM obstruction as anti-scraping.
     - **Scribbr AI Detector** (`https://www.scribbr.com/ai-detector/`, embedded QuillBot engine, `<=1,200` words/scan): stylistic & `AI-refined` proxy; record `%`, breakdown, and flagged spans.
     - **CAPTCHA / Turnstile / Rate-Limit Fallback**: Never bypass Cloudflare Turnstile, CAPTCHA, or login gates. If a real human-verification prompt or IP rate-limit triggers, pause with the browser tab open so the user can complete verification and resume—OR export clean copy-ready `chunk_N.txt` files so the user can paste them manually and return the scores without stalling the pipeline.
  4. **Zone Assignment**:
     - *Default (No Official Report)*: Freeze paragraphs already `0%` on ZeroGPT as **WHITE (Skip)**; mark remaining ZeroGPT-flagged paragraphs (especially long analytical/discussion blocks) and verbose template captions as **TARGET**.
     - *Optional Rescue (Official Report Provided)*: Lock ALL officially cleared (white) paragraphs and captions 100% verbatim; mark ONLY flagged blocks as **TARGET**.
- **Output Format**: Dual-proxy baseline table (`Chunk | Words | ZeroGPT % | Scribbr % | Flagged Paragraphs`) + proposed StealthWriter batch count.
- **⏸️ PAUSE GATE 2 (Wait for User Confirmation)**: Report the gap between stylistic (`Scribbr`) and perplexity (`ZeroGPT`) scores and wait for user approval to proceed to Stage 2 StealthWriter batching (or stop here if the target checker is lenient).

### Stage 2: Targeted Perplexity Breaking via StealthWriter
- **Goal**: Perturb token-probability distributions strictly on TARGET paragraphs while keeping WHITE paragraphs untouched.
- **Actions**:
  1. Pack ONLY TARGET paragraphs into clean, blank-line-separated batches strictly below StealthWriter's 1,000-word per-run limit (`<=850` words/batch) and save a `paragraph_id <-> original_text` manifest.
  2. Open `https://stealthwriter.ai/dashboard/humanizer` in the browser using default high-strength settings (e.g., Ghost Mini, Level 8).
  3. **⏸️ PAUSE GATE 3 (Conditional — Login / CAPTCHA Only)**: If redirected to sign-in or presented with any CAPTCHA/anti-bot check, STOP immediately, leave the browser tab open, and ask the user to complete it manually; resume in the same tab once ready. Never bypass login or CAPTCHA.
  4. Process batches sequentially (return 2–3 batches per turn to prevent truncation), log StealthWriter's output word count and in-app score, verify 1-to-1 paragraph count alignment, and archive raw outputs.
  5. Separately shorten flagged formulaic figure/table captions into concise, plain descriptive phrases while preserving exact `Figure N.` / `Table N.` prefixes.
- **Output Format**: Paired `original <-> stealth_raw` JSON manifest + quota usage summary (`used / daily_cap`).

### Stage 3: Minimal-Diff Surgical Technical Repair (`>=85%` Retention)
- **Goal**: Fix every factual, mathematical, code, citation, and grammar corruption introduced by StealthWriter without reverting its non-LLM phrasing.
- **Actions**:
  1. Read [ai-patterns-and-repair-checklist.md](./references/ai-patterns-and-repair-checklist.md) and [rewrite-examples.md](./references/rewrite-examples.md).
  2. Audit every StealthWriter output side-by-side against the Invariant Manifest (shard by section in parallel for long drafts, followed by an independent verifier).
  3. Repair ONLY concrete defects:
     - Corrupted formulas, inequalities (`<=` vs `>=`, flipped `<`/`>`), or wrong units;
     - Hallucinated numbers, epoch counts, sample scopes, or invented claims;
     - Swapped domain metrics (`micro` vs `macro`, `weights` vs `parameters`) or corrupted code/API/sample strings;
     - Dropped citations, case-sensitive `Figure N` / `Table N` callouts, or dynamic f-string bindings;
     - Stutter loops, duplicate headings, curly quotes, or broken grammar.
  4. Measure word retention against raw StealthWriter output and keep it **`>=85%`** (typically **`85%–98%`**; do NOT add unnecessary rewrites just to push retention below `95%`, and drop below `85%` only when heavy hallucinations require reconstruction).
  5. Rebuild `<version_n+1>` across all required formats (`.tex` / `.docx` / `.pdf` / cover word count), verify `0` compiler errors/warnings/overfull boxes, visually inspect rendered PDF pages (no 1-word blank spill pages, widows, or clipping), confirm version-free page footers, and keep metadata free of tool names.
- **Output Format**: Repair log (`Paragraph ID | Retention % | Defects Fixed`) + build & visual QA pass summary.

### Stage 4: Dual-Proxy Convergence Loop (ZeroGPT + Scribbr)
- **Goal**: Confirm real perplexity drop and eliminate stubborn residual segments before formal verification.
- **Actions**:
  1. Re-scan modified chunks on **ZeroGPT** and **Scribbr** via the interactive browser using identical chunk boundaries (applying the same ad-overlay handling and Turnstile/CAPTCHA pause-or-`chunk_N.txt` fallback from Stage 1).
  2. Check target exit thresholds (calibrate to user goal): overall weighted **ZeroGPT `<=15%–20%`**, **Scribbr `<=5%`** (`0% AI-refined`), and zero high-risk clusters in key sections.
  3. **Targeted Point-Kill (Max 1–2 Mini-Rounds)**:
     - Watch for **sliding-window spillover** (editing one paragraph can tip adjacent untouched paragraphs on ZeroGPT).
     - Extract ONLY the residual flagged paragraphs (or affected window cluster) into 1 compact batch (`<=850` words), run StealthWriter + Stage 3 minimal-diff repair, rebuild, and re-scan ONLY the updated chunks. Never re-run chunks already at `0%`.
- **Output Format**: Version-by-version comparison table (`Chunk | Baseline -> Pass 1 -> Converged` on ZeroGPT & Scribbr) + remaining quota.
- **⏸️ PAUSE GATE 4 (Wait for User Confirmation)**: Confirm proxy scores meet exit criteria before running the final Stage 5 rubric & academic precision pass (or optional No-Repository official check).

### Stage 5: Rubric Evaluation & Scalpel Academic/Logic/Data Audit (`<2%` Churn)
- **Goal**: Ensure the AI-cleared draft meets 100% of `<rubric_file>` criteria and contains zero severe academic, logical, or data flaws—without rebounding AI detection.
- **Actions**:
  1. Evaluate the converged draft item-by-item against `<rubric_file>` (task coverage, required evidence, figure/table linkage, word/page compliance) and perform a deep domain-logic review.
  2. Flag ONLY **severe** academic, logical, or data defects (ignore minor stylistic roughness that helps keep AI scores low):
     - Inverted statistical or causal polarity (e.g., positive co-occurrence stated where correlation is negative);
     - Conflated process stages (e.g., training gradient dynamics merged with inference threshold effects; per-stage vs. post-stage operations);
     - Inaccurate mechanism/state semantics (e.g., "saved" vs. "kept fixed"; misattributed initialization or responsibility);
     - Data/unit contradictions or unmet rubric requirements.
  3. Apply **scalpel edits** fixing ONLY those severe items, keeping total prose churn strictly **`<2%`** (`>98%` of cleared text byte-identical).
  4. Rebuild final `<version_final>` across all formats (sync cover word count, `0` build warnings, visual spot-check of modified pages, clean `version.json`/`LATEST.txt` with zero mention of de-AI tools).
- **Output Format**:
  - Exact churn report (`Unchanged %`, `Replaced Words`, `Inserted Words`, `Net Word Delta`).
  - Numbered `Before -> After` table of every scalpel fix with file/line links.
  - Final submission checklist + reminder to use **No-Repository** mode if running Turnitin (and note that Turnitin displays `<20%` as `*%` because scores under 20% have high false-positive uncertainty).
- **⏸️ PAUSE GATE 5 (Final Delivery)**: Deliver verified `<version_final>` files for user sign-off and submission.
