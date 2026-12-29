<!-- showcase:banner:start -->
<p align="center">
  <img src="docs/images/banner.png" alt="prompt-optimization-model-preferences by CompleteTech LLC" width="100%">
</p>
<!-- showcase:banner:end -->

<!-- showcase:nav:start -->
**CompleteTech AI Benchmarks** · [All repositories](https://github.com/CompleteTech-AI-Benchmarks) · [Contributing](https://github.com/CompleteTech-LLC/.github/blob/main/CONTRIBUTING.md) · [Security](https://github.com/CompleteTech-LLC/.github/blob/main/SECURITY.md)
<!-- showcase:nav:end -->

<div align="center">

# Model Preferences in Prompts

<!-- showcase:badges:start -->
![Language HTML](https://img.shields.io/badge/language-HTML-1E3A8A)
![Type Workspace](https://img.shields.io/badge/type-Workspace-005ADD)
![License CC-BY-4.0](https://img.shields.io/badge/license-CC--BY--4.0-64748B)
<!-- showcase:badges:end -->

<!-- showcase:tagline:start -->
<!-- showcase:tagline:generated sha256=83a1995c79573fcee60249aff7a7ed18f5385c6f43ae08e902f7590164c5fb5a -->
**Read benchmark results on how short prompt reminders change Qwen3 accuracy and token use on research tables.**
<!-- showcase:tagline:end -->

</div>

---

## About

**CompleteTech LLC** · Research tables, study 01 · December 27, 2026

[Download the report and data (ZIP)](https://github.com/CompleteTech-AI-Benchmarks/prompt-optimization-model-preferences/archive/refs/heads/main.zip) · [Results by paper](PAPERS.md) · [Methods](METHODS.md) · [CSV files](data/)

**Giving the model a smaller job made the largest difference.** With the same experimental reminder strategy, Qwen3 1.7B got 13 of 40 observations right when it had to return every value. When it selected one column and code read the values, it got **40 of 40** right and used **67% fewer tokens**.

![Accuracy for two Qwen3 sizes with and without a reminder, broken down by extraction task. Exact counts follow.](assets/accuracy.png)

### What changed with a reminder?

Each comparison uses one prepared table from each of eight held-out research papers. A correct observation requires the method, numeric value and whether higher or lower is preferred. The baseline keeps the same task wording and output requirements.

| Qwen3 | Model's job | Baseline | With reminder | Change | Papers better / tied / worse |
| --- | --- | ---: | ---: | ---: | ---: |
| 0.6B | Return all values | 7/40 | 14/40 | +17.5 pp | 2 / 6 / 0 |
| 1.7B | Return all values | 5/40 | 13/40 | +20.0 pp | 2 / 5 / 1 |
| 0.6B | Select the header | 31/40 | 36/40 | +12.5 pp | 1 / 7 / 0 |
| 1.7B | Select the header | 32/40 | 40/40 | +20.0 pp | 1 / 7 / 0 |

Changes are in percentage points. The two header gains each came from **one paper**. The 0.6B model recovered five observations on CB-GVAE. The 1.7B model recovered eight on LIR. A single column choice can change every row in a table.

The released optimizer passed both local model identifiers through unchanged. We tested **experimental reminder profiles** through the same adapter. Both sizes independently selected the same reminder for each task. This study leaves open whether model-specific wording is necessary.

### How much did it cost in tokens?

![Input and output tokens per eight calls, broken down by model and task.](assets/tokens.png)

The reminder added tokens within every task. Changing the division of work more than offset that cost. On 1.7B, the two reminder runs used 3,437 tokens for full extraction and 1,123 for header selection.

Two checks put the gains in context.

- An earlier, differently worded header question scored **36/40** on 0.6B and **27/40** on 1.7B. The smaller model matched that earlier score with the reminder, using more tokens.
- On three additional papers, both models moved from **9/13 to 13/13** on header selection. We report this later check separately because it followed an exploratory analysis.

## Usage

Extract the ZIP and open [report.html](report.html) in a browser. The interactive report works offline. Filter by task, paper or evaluation set and switch between accuracy and tokens.

| Question | Evidence |
| --- | --- |
| How did each paper score? | [Paper versions and scores](PAPERS.md) · [Per-paper CSV](data/per-paper.csv) |
| How many calls succeeded and how long did they take? | [Summary](data/summary.csv) · [Scoring diagnostics](data/diagnostics.csv) |
| How were reminders selected? | [Development scores](data/development.csv) · [Protocol and limits](METHODS.md) |
| How sensitive was the comparison to wording? | [Control scores](data/controls.csv) · [Control scores by paper](data/checks-by-paper.csv) |

The [companion study on ontology guidance](https://github.com/CompleteTech-AI-Benchmarks/prompt-optimization-model-preferences-and-ontology) reuses these baseline and reminder runs. Count them once when comparing studies. These results concern prepared tables. They do not measure paper discovery, OCR or end-to-end knowledge graph accuracy.

---

[CompleteTech LLC](https://www.complete.tech) · *Innovation at Every Integration* · @CompleteTechLLC · 1-844-TECH-WIN

CompleteTech LLC reserves all rights in its names, marks, tagline and brand artwork.

## License

Text, figures and data are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); see [`LICENSE`](LICENSE).
Copyright (c) 2026 CompleteTech LLC. CompleteTech names and logos are reserved. The papers and
models used in the study belong to their owners and are not covered.

<!-- showcase:credit:start -->
<!-- generated-by: github-showcase-skill v=1.0.0 std=ct-std-v1 -->
<p align="center"><sub>README styled with <a href="https://github.com/CompleteTech-Skills/github-showcase-skill">github-showcase-skill</a> by CompleteTech LLC · <a href="https://github.com/CompleteTech-Skills/github-showcase-skill#quick-start">Get the skill</a></sub></p>
<!-- showcase:credit:end -->

<!-- showcase:footer:start -->
<p align="center">
  <a href="https://www.complete.tech">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/CompleteTech-Skills/github-showcase-skill/main/assets/brand/logo-dark.png">
      <img src="https://raw.githubusercontent.com/CompleteTech-Skills/github-showcase-skill/main/assets/brand/logo.png" alt="CompleteTech LLC" width="200">
    </picture>
  </a>
  <br>
  Built by <a href="https://www.complete.tech">CompleteTech LLC</a> · Innovation at Every Integration
</p>
<!-- showcase:footer:end -->
