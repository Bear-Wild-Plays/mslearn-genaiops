# Automated Cloud Evaluation Analysis

## Evaluation Summary
- **Dataset:** `data/trail_guide_evaluation_dataset.jsonl` (89 items, 0 errors)
- **Model:** `gpt-5-mini`
- **Overall Results:**
  - **Intent Resolution:** 4.95 / 5.0 (100.0% pass rate)
  - **Relevance:** 4.94 / 5.0 (100.0% pass rate)
  - **Groundedness:** 4.81 / 5.0 (95.5% pass rate)

## Failure Analysis (Scores < 3)
- **Low-Scoring Metric:** Groundedness (4 of 89 items scored below 3)
- **Example Query / Pattern:** [Paste 1-2 queries or topics that scored < 3 in Groundedness]
- **Root Cause:** [e.g., The model added helpful general hiking advice or specific estimates not explicitly stated in the provided reference ground truth]

## Recommendations & Next Steps
- **Prompt Refinement:** Clarify instructions to stick strictly to provided context/reference details when factual grounding is required, or enrich the ground-truth reference dataset.
- **CI/CD Gate:** Keep the GitHub Actions pull request evaluation workflow active to catch quality regressions automatically before merging prompt changes to `main`.