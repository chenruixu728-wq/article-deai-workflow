# Concise Rewrite & Surgical Repair Examples

Use these 3 domain-neutral pairs to calibrate Stage 1 (`humanizer`), Stage 3
(85%–95% minimal-diff repair), and Stage 5 (`<2%` rubric/logic scalpel edits).

---

## Example 1: Stage 1 Surface Humanization (`humanizer` Pass)
- **Before (AI-heavy)**:
  > Furthermore, this caching layer serves as a pivotal optimization, ensuring that redundant evaluations are eliminated while simultaneously underscoring the robust linear scalability of the solver.
- **After (Plain & Direct)**:
  > Caching prevents repeating identical subproblem checks. As input size grows, runtime scales linearly instead of blowing up.
- **Technique**: Drops filler transitions (*Furthermore*), copula avoidance (*serves as*), buzzwords (*pivotal, underscoring, robust*), and trailing `-ing` tack-ons; creates natural short-then-medium cadence.

---

## Example 2: Stage 3 Minimal-Diff Repair of StealthWriter Output
- **StealthWriter Raw Output (contains boundary + metric + count hallucinations)**:
  > The filter accepts items when `x >= limit` and drops them otherwise, giving a micro average of 82.4% after 30 runs.
- **Bad Repair (Over-polished — Rebounds AI Score)**:
  > Consequently, the filtering module enforces an upper bound of `x <= limit`, achieving a macro-averaged accuracy of 82.4% across the eight evaluated runs.
- **Good Repair (Minimal-Diff — Keeps ~90% StealthWriter Skeleton)**:
  > The filter accepts items only when `x <= limit` and drops them otherwise, giving a macro average of 82.4% across 8 runs.
- **Technique**: Fixes ONLY the inverted inequality (`<=`), swapped metric (`macro`), and hallucinated count (`8`), while preserving StealthWriter's plain non-LLM syntax.

---

## Example 3: Stage 5 Rubric & Logic Scalpel Pass (`<2%` Churn)
- **Before (Cleared AI check, but contains inverted polarity & conflated stages)**:
  > Variable A co-occurs tightly with Variable B, and because the loss is unweighted, rare classes get few positive gradient updates (threshold 0.5).
- **After (Exact Logic, Minimal Word Churn)**:
  > Variable A correlates negatively with Variable B. Because the loss is unweighted, rare classes receive few positive gradient updates during training, and a fixed 0.5 inference threshold further lowers recall.
- **Technique**: Corrects inverted statistical polarity (*correlates negatively*) and cleanly separates training-time gradient scarcity from inference-time thresholding while touching `<1%` of total prose so the cleared AI score stays intact.
