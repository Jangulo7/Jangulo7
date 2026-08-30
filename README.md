# Johanna Angulo

**AI evaluation & AI safety.** I build the evidence that makes AI systems trustworthy — evaluation
pipelines, safety benchmarks, red-teaming, and the contamination controls that decide whether a
benchmark number means anything.

PhD candidate in Intelligent Systems, working on a neuro-symbolic multi-agent system for variant prioritization in ultra-rare disease, and the contamination-controlled benchmarks needed to trust it.

---

## What I work on

**Benchmark validity.** Memorization and reasoning produce the same output on a passing benchmark,
and we then attribute that output to reasoning. Most of my research is about designing evaluations
where that confusion is impossible — stratified cohorts, phenotype-similar distractors, temporal
splits, held-out regeneration procedures.

**Agentic evaluation.** Multi-agent systems where the action surface, not the text output, is what
needs containing.

**Evidence-generating governance.** Governance artifacts that are produced by running tests, not
written by hand.

---

## Work

| | |
|---|---|
| [**contamination-disclosure**](https://github.com/Jangulo7/contamination-disclosure-paper) | Benchmark Contamination: A Taxonomy by Defeated Mitigation — code and data. A five-type taxonomy of benchmark contamination and four fields to publish alongside any score. CC BY 4.0 — copy it, adapt it, put it in your model card. |
| [**geno_agent**](https://github.com/Jangulo7/geno_agent_thesis) | Agentic multi-agent RAG for causal gene prioritization in rare Mendelian disease. Benchmark Contamination in Rare-Disease Gene Prioritisation: Annotation-Overlap Stratification and Clustered Inference on 1,047 Cases from 415 Publications. The substrate is rare-disease genomics. The result is about measurement/evaluation. |
| [**clef_jaimage_2025**](https://github.com/Jangulo7/clef_jaimage_2025) | JJ-VMed — multimodal concepts, captions and explainability for medical images. ImageCLEFmed Caption, CLEF 2025. |


**Open benchmark datasets** — [GenoAgent Benchmark](https://doi.org/10.6084/m9.figshare.32814449)
(stratified rare-disease cohort, n = 1,047) and
[GenoAgent Benchmark (Hard)](https://doi.org/10.6084/m9.figshare.32816468)
(phenotype-similar distractor variant). Both CC BY 4.0.

**Talk** — *The model passed, but should we believe it? Contamination, memorization and
trustworthy safety evaluations*, 2026.
[doi.org/10.5281/zenodo.21750018](https://doi.org/10.5281/zenodo.21750018)

---

## A note on what's private

Most of my active research lives in private repositories until the corresponding papers are
published. That currently includes a contamination-controlled benchmark for multimodal scientific
summarization, and PhD gene-prioritization work (n = 1,047 cohort,
annotation-overlap deconfounding, publication-recency stratification, LLM-family ablation).

They open on publication. In the pipeline for the rest of 2026:

- Two preprints on contamination-controlled evaluation
- An open Spanish-language safety benchmark, with harm categories grounded in EU AI Act rather than US content policy — **native-speaker annotators welcome, contributors
  credited as co-authors** ([get in touch](https://jangulo.com/#contact))

---

