# Pitfalls, Guardrails & Technical Repair Checklist

Read this file before **Stage 3 (Surgical Repair)** and **Stage 5 (Rubric & Logic Scalpel Audit)**.

---

## 1. Hard Prohibitions (Don't)

### Workflow & Strategy
- **Don't skip Stage 1 (`humanizer`) on raw AI drafts** unless the user already ran surface cleanup: starting with clean prose improves alignment and lowers stylistic tells before StealthWriter runs.
- **Don't shatter prose into excessive bullet lists**: Replacing cohesive academic paragraphs with dozens of bullet items yields poor Turnitin reduction (empirically ~13pp) while breaking document flow.
- **Don't touch WHITE / `0%`-cleared paragraphs or captions**: Re-editing already-cleared text risks flipping it back to flagged.
- **Don't re-polish StealthWriter output into sleek LLM prose**: Smoothing slightly plain wording back into textbook symmetry destroys perplexity perturbation and immediately bounces ZeroGPT/Turnitin back up.
- **Don't probe ZeroGPT/Scribbr with `curl`/Python HTTP scripts or misdiagnose ad overlays as anti-bot**: Direct HTTP clients trigger Cloudflare `403` immediately—always use an interactive browser. On ZeroGPT, dismiss ad overlays or refocus the textarea instead of assuming anti-scraping.
- **Don't bypass auth/CAPTCHA or submit to repository-storing checkers**: Pause at Gate 3 (or during Stage 1/4 scans) for manual login or Cloudflare Turnstile—or export copy-ready `chunk_N.txt` files so the user can paste and return scores. Always warn the user to select **No-Repository** mode on institutional checkers to avoid 100% self-plagiarism upon official submission.

### Language & Style
- **Don't leave stock AI vocabulary or mechanical transitions**:
  - Watchlist: *delve, crucial/crucially, pivotal, underscore, highlight (overused), foster, tapestry, interplay, intricate, testament, landscape, showcase, nuanced, robust, comprehensive, notably, furthermore, moreover, additionally, importantly, overall, in summary, in conclusion, leverage, utilize, facilitate, straightforward, compelling, noteworthy*.
- **Don't keep structural AI tells**:
  - Copula avoidance (*serves as / stands as / boasts / exhibits* -> plain *is / has / shows*).
  - Negative parallelisms (*not only X, but also Y*; *not X, but rather Y*).
  - Forced rule-of-three adjective/noun lists and trailing participial `-ing` tack-ons (*..., ensuring / demonstrating / highlighting...*).
  - Rhetorical em-dashes (`—`) / en-dashes (`–`) in prose, smart/curly quotes in plain-text/LaTeX pipelines, or monotonous 30–40 word sentence walls.
- **Don't over-correct into mismatched register**: Avoid sports/journalism verbs (*beats / tops / hits / posts*), colloquial/ungrammatical verbs (*caps at*), forced slang, or awkward translationese in formal academic writing.

### Technical Integrity & Deliverable Hygiene
- **Don't blindly accept StealthWriter output**: High-level StealthWriter routinely introduces hallucinations, reversed math, stutter loops, and dropped citations—every paragraph MUST be audited side-by-side.
- **Don't leak version tags or de-AI tool names**: Omit draft version labels (`v01`..`v07`) from page footers unless requested; NEVER mention StealthWriter, humanizer, ZeroGPT, or de-AI passes inside `version.json`, README, cover sheets, or document metadata.

---

## 2. Mandatory Requirements (Do)

### Writing & Rhythm
- **Do keep natural sentence-length variety** (mix 8–15 word crisp sentences with 20–35 word technical explanations) and match the target genre (academic / official / media).
- **Do shorten verbose template captions** (`Comprehensive comparison of X across Y demonstrating Z` -> `X vs. Y comparison (condition Z)`) while keeping exact `Figure N.` / `Table N.` numbering.
- **Do enforce `>=85%` word retention (typically `85%–98%`)** against raw StealthWriter text during Stage 3 repair (never make extra edits just to drop below `95%`), and **`<2%` total prose churn** during Stage 5 final academic scalpel edits.

### 6-Class Technical Repair Checklist (Stage 3)
Check EVERY StealthWriter paragraph against the Invariant Manifest:
1. **Math, Formulas & Units**: Verify every inequality direction (`<`, `>`, `<=`, `>=`), equation symbol, and unit (e.g., unitless score vs. per-unit rate).
2. **Hallucinated Numbers & Scopes**: Verify counts, percentages, iteration/epoch limits, and sample scopes (subset examples vs. full-sample averages; model-specific vs. global settings); remove any invented facts.
3. **Domain Terms & Code Identifiers**: Restore exact API/function/file/variable names, sample strings, and metric names (`macro` vs. `micro`, `parameters` vs. `weights`).
4. **Citations, Cross-References & Dynamic Bindings**: Restore every `[1]..[N]` citation, exact case-sensitive `Figure N` / `Table N` callout, and live script variable/f-string binding.
5. **Grammar, Stutter Loops & Encoding**: Fix duplicated clauses, stutter loops, missing subjects/verbs, curly quotes, and US/UK spelling drift—without rewriting intact plain sentences.
6. **Layout, Parity & Visual QA**: Confirm `0` compiler errors/warnings/overfull boxes, identical prose/tables/figures/word counts across all formats (TEX/DOCX/PDF/Cover), clean version-free footers, and visually inspect rendered PNGs for 1-word blank spill pages or widows.

### Final Rubric & Logic Scalpel Checklist (Stage 5)
Audit the AI-cleared draft against `<rubric_file>` for ONLY severe defects:
- **Statistical / Causal Polarity**: Does every "co-occurs / increases / contrasts with" claim match the true sign and direction in the data?
- **Process-Stage Separation**: Are distinct stages (e.g., training vs. inference; preprocessing vs. evaluation; per-block vs. post-block) clearly separated instead of collapsed into one clause?
- **State / Mechanism Accuracy**: Are technical mechanisms described accurately (e.g., "kept fixed" vs. "saved"; correct object owning initialization or return values)?
- **Rubric Completeness**: Is every scored criterion in `<rubric_file>` explicitly answered with verifiable evidence?
