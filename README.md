# article-deai-workflow

An Agent Skill providing an end-to-end de-AI and academic quality workflow for long-form reports, essays, and papers across Markdown, DOCX, LaTeX, and PDF pipelines.

It bundles the [`blader/humanizer`](https://github.com/blader/humanizer) (v4.0.0, MIT) surface-humanization rulebook directly—requiring **zero external skill dependencies**—and combines it with free dual-proxy AI detection (**ZeroGPT** + **Scribbr / QuillBot** via interactive browser with Turnstile fallback), targeted **StealthWriter** perplexity breaking, minimal-diff technical repair (`>=85%` retention, typically `85%–98%`), and a final rubric-aligned scalpel audit (`<2%` prose churn) to lower strict AI-detection scores while preserving factual, mathematical, and formatting accuracy.

## Repository Structure

```text
article-deai-workflow/
├── SKILL.md                                     # Core skill definition & staged SOP
├── README.md                                    # Overview & installation guide
├── THIRD_PARTY_NOTICES.md                       # Upstream MIT attribution for blader/humanizer
└── references/
    ├── humanizer-rules.md                       # Bundled blader/humanizer v4.0.0 rulebook (loaded in Stage 1)
    ├── ai-patterns-and-repair-checklist.md      # Hard guardrails, Stage 3 repair & Stage 5 audit checklists
    └── rewrite-examples.md                      # Domain-neutral calibration examples for Stages 1, 3, and 5
```

## Workflow Overview

The skill runs as a gated 6-stage pipeline (with explicit user pause gates before key decisions):

| Stage | Purpose | Key Output |
| :--- | :--- | :--- |
| **Stage 0** | Intake, requirements check & invariant lock | Invariant Manifest + intake summary (**Pause Gate 1**) |
| **Stage 1** | Surface humanization (bundled `humanizer-rules.md`) + free dual-proxy baseline | ZeroGPT + Scribbr baseline table & WHITE/TARGET zones (**Pause Gate 2**) |
| **Stage 2** | Targeted perplexity breaking via StealthWriter | `original <-> stealth_raw` manifest (**Pause Gate 3** on login/CAPTCHA) |
| **Stage 3** | Minimal-diff surgical technical repair (`>=85%` retention) | Repair log + clean rebuild & visual QA |
| **Stage 4** | Dual-proxy convergence loop (max 1–2 point-kill mini-rounds) | Version-by-version comparison table (**Pause Gate 4**) |
| **Stage 5** | Rubric evaluation & scalpel academic/logic/data audit (`<2%` churn) | Exact churn report, `Before -> After` table & final build (**Pause Gate 5**) |

## Core Guardrails

- **Default to Blind Pre-Submission Mode**: Converge risk using free ZeroGPT (perplexity) + Scribbr/QuillBot (stylistic) proxies before any paid/institutional check.
- **White-Zone Immunity**: Never modify paragraphs or captions already cleared at `0%` (or marked white in an official report).
- **Preserve Paragraph Cohesion**: Avoid shattering cohesive academic prose into excessive bullet lists.
- **`>=85%` Retention on Technical Repair (Typically `85%–98%`)**: Fix only concrete factual, mathematical, code, citation, or grammar defects—never re-polish StealthWriter prose back into sleek LLM style or make unnecessary edits just to drop below `95%`.
- **Final Scalpel Pass (`<2%` Churn)**: Fix only severe rubric, logical, or data errors after clearing AI targets.
- **Non-Destructive Versioning & Clean Metadata**: Write every pass to `<version_n+1>`, omit draft tags from footers unless requested, and keep de-AI tool names out of deliverable metadata.

## Installation

This skill is **fully self-contained** (`blader/humanizer` v4.0.0 is bundled in `references/humanizer-rules.md` under its MIT license; see [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md)). No separate companion skill is required.

### Clone into Your Agent Skills Directory

```bash
# Example: Antigravity global skills directory
git clone https://github.com/chenruixu728-wq/article-deai-workflow.git ~/.gemini/config/skills/article-deai-workflow
```

For other agent platforms that support the `SKILL.md` standard, clone the repository into that agent's `skills/article-deai-workflow` directory.

## Usage

Once installed, ask your agent to apply the `article-deai-workflow` skill to a draft (Markdown, DOCX, LaTeX, or PDF build pipeline), optionally providing your assignment rubric/marking scheme and target detector thresholds.
