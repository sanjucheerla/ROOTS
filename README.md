# ROOTS: Reasoning Over Ontological Triples for Summarization for Comparative Toxicogenomics
Database

ROOTS is a neuro-symbolic pipeline that constructs a Knowledge Graph (KG) from the [Comparative Toxicogenomics Database (CTD)](https://ctdbase.org/), generates audience-specific summaries for chemicals, genes, and diseases, and verifies summary claims against the source KG using Scallop logic.

---

## Pipeline

ROOTS runs in five stages:

1. **KG Construction** — CTD tabular data is enriched with MeSH and NCBI metadata and converted into a structured KG.
2. **Summary Generation** — Top-N KG triples are ranked by entity-specific attributes, encoded with a Graph Attention Network (GAT), and injected into an LLM via chain-of-thought prompting to generate audience-specific summaries (expert and general public).
3. **Scallop Verification** — Each cited triple is verified against the source KG using Scallop probabilistic logic. Citations are classified as Verified, Inferred, or Unverified.
4. **Scoring** — Summaries are evaluated using the Completeness Score (CS) and Structure Score (SS).
5. **Iterative Feedback Loop** — Summaries that do not meet score thresholds are revised by the LLM using flagged corrections, up to a maximum of 3 iterations.

---

## Supported Models

ROOTS has been evaluated across four LLMs:

- GPT-4.1
- Claude Haiku 4.5
- DeepSeek-V3

API keys should be set  before running.


## Citation

If you use ROOTS in your work, please cite: TBD

---

## License

All rights reserved. No permission is granted to use, copy, modify, or distribute this software without explicit permission.

