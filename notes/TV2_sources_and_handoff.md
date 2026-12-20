# TV2: sources and handoff

The English draft covers Section 3, Section 7, and Figure 2. Existing labels
and BibTeX keys are preserved. English language selection is local to the two
sections; Figure 2 is included inside Section 3. The rest of the team's draft
can retain its current language settings.

## Evidence map

These are source-checking notes, not a claim to have reproduced experiments.
Check the indicated passages when reviewing the draft.

| Source / existing key | Problem and approach | Evidence used | Limitation / connection |
| --- | --- | --- | --- |
| [Kalai et al.](https://arxiv.org/html/2509.04664v1), `kalai2025why` | Statistical errors and evaluation incentives | Introduction and Section 4.1 | Distinguish missing knowledge from incentives; connects Sections 3.2, 3.4, and 7. |
| [Gekhman et al., EMNLP 2024](https://aclanthology.org/2024.emnlp-main.444/), `gekhman2024finetuning` | Controlled fine-tuning study | Abstract, Figure 1, Sections 10-11 | Single model, closed-book QA; connects Section 3.2 to TV4's Section 5.1. |
| [Liu et al., TACL 2024](https://aclanthology.org/2024.tacl-1.9/), `liu2024lost` | Relevant-information position in long contexts | Abstract; multi-document QA and key-value retrieval | Context-use evidence, not a direct RAG hallucination-rate experiment; connects Section 3.3 to TV5's Section 5.3. |
| [Yao et al.](https://arxiv.org/html/2505.23646v1), `yao2025reasoning` | Reasoning-model comparisons and behavior analysis | Sections 3-4; Appendix A | Released models and automated judges introduce confounders; agent discussion is our proposed extension. |
| [Xu et al.](https://arxiv.org/html/2401.11817v2), `xu2024inevitable` | Formal limits with deterministic ground truth | Sections 2-3 and 4.4 | Worst-case scope; no benchmark-specific error-rate bound. Draft cites the existing 2024 key; inspected version is v2 (2025). |

Supporting sources:

- [Huang et al.](https://arxiv.org/html/2311.05232v2), Section 3:
  lifecycle organization, data coverage, training, and decoding. Uses the
  existing `huang2025survey` journal key; inspected text is arXiv v2 (2024).
- [TruthfulQA](https://aclanthology.org/2022.acl-long.229/) and
  [FActScore](https://aclanthology.org/2023.emnlp-main.741/): distinguish the
  evaluation targets in Section 7. No numerical cross-benchmark comparison.

## Handoff for the team

- TV1: conclusion takeaway: knowledge gaps, training incentives, and evidence
  use require different interventions. Two proposed directions are calibrated
  abstention and verification of intermediate claims in long workflows.
- TV3: Section 3 ends by motivating detection of unsupported answers. Review
  request for Section 4: separate uncertainty from factual correctness and
  avoid equating repeated answers with independently verified evidence.
- TV4: connect Section 5.1 to the qualified fine-tuning discussion in
  `sec:causes-training`, rather than claiming that all fine-tuning is harmful.
- TV5: connect RAG limitations to `sec:causes-inference`; review Sections 3
  and 7 and confirm the evaluation caveats against the final Section 6.

Peer review by TV5 and review of TV3's completed prose remain pending. The
current Section 4 and Section 6 files contain outlines, so final transitions
should be checked after those members supply their prose.

## Validation

Build from the repository root with:

```bash
latexmk -pdf -interaction=nonstopmode -halt-on-error main.tex
```

Inspect the rendered pages containing Sections 3 and 7 and Figure 2.
The shared bibliography and global layout remain under TV1's coordination.
