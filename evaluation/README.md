# Expert evaluation of LitTraceAI

Source: Francisco Joseph Bolanos Burgos (2026), *Generative AI for Supporting Literature Reviews in Research Papers*, The Open University, Chapters 5–7. Page numbers below refer to printed thesis pages.

## Evaluation protocol (Chapter 5, §5.3, pp. 162–168)

```mermaid
flowchart LR
 A["Step 0: Paper Collection"] --> B["Step 1: Evaluation Session"]
 B --> C["Step 2: Open Discussion"]
 A --> A1["Same paper set → ChatGPT, Partial Pipeline, Full Pipeline → anonymised reviews"]
 B --> B1["1.1 Expert background and writing practices"]
 B1 --> B2["1.2 Blind evaluation: overall quality and rationale"]
 B2 --> B3["1.3 Detailed evaluation: Full Pipeline"]
 C --> C1["Comparison, strengths, weaknesses, potential use, desired improvements"]
```

*Textual reconstruction of the supplied evaluation protocol figure.*

- **Step 0:** Obtain informed consent and collect expert-selected research papers. Generate three reviews from the same set using ChatGPT, the Partial Pipeline (workflow guidance) and Full Pipeline (workflow and sentence-level rhetorical guidance). Anonymise outputs and send them for advance reading.
- **Step 1.1:** Record research experience, discipline, publication record, literature review experience, English proficiency and scientific-writing practices (AI and non-AI tools).
- **Step 1.2:** Experts independently rate each anonymised review on a five-point overall-quality scale and explain their ratings. Experts do not directly rank the approaches.
- **Step 1.3:** Non-blind detailed evaluation of the Full Pipeline: rate each heading-description pair for Heading Representativeness; select one section and rate Structure and Logical Flow, Critical Analysis and Coverage, with explanations.
- **Step 2:** Semi-structured open discussion about comparison with other GenAI tools, strengths, weaknesses, potential use in research practice and desired features. Results of this step are reported in Chapter 8, outside the scope of this page.

## Chapter 6 — Comparative Performance Evaluation Results

### Quantitative results (§6.1, Tables 6.2–6.4)

27 evaluations per approach.

| Approach | Excellent | Good | Fair | Poor | Very Poor | Good or Excellent |
|---|---:|---:|---:|---:|---:|---:|
| Full Pipeline | 7 | 16 | 2 | 2 | 0 | 23/27 (85.19%) |
| Partial Pipeline | 0 | 14 | 9 | 3 | 1 | 14/27 (51.85%) |
| ChatGPT | 0 | 5 | 14 | 6 | 2 | 5/27 (18.52%) |

Post-hoc comparison of independently assigned ratings (not direct preferences):

| Highest-rated approach(s) | Excellent | Good | Fair | Poor | Total |
|---|---:|---:|---:|---:|---:|
| Full Pipeline alone | 7 | 9 | 2 | 0 | 18 |
| Full and Partial Pipeline | 0 | 6 | 0 | 2 | 8 |
| All three | 0 | 1 | 0 | 0 | 1 |

The Full Pipeline was equal to or higher than the alternatives in all 27 evaluated cases. In the Partial Pipeline vs ChatGPT comparison, the Partial Pipeline was higher in 14 cases (9 Good, 3 Fair, 2 Poor), tied in 12 (5 Good, 6 Fair, 1 Poor), and lower in one (ChatGPT rated Poor). These are descriptive comparisons of perceived quality, not proof of universal superiority.

### Qualitative results (§6.2, Tables 6.5–6.6)

| Approach | Main patterns in rating explanations |
|---|---|
| Full Pipeline | Stronger thematic integration, synthesis, coherence, coverage and gap identification; weaker outputs showed misattribution, source fidelity problems and reduced analytical depth. |
| Partial Pipeline | Appropriate organisation in stronger outputs, but weaker detail and synthesis; lower ratings reflected fragmented flow, inconsistent coverage, incorrect attribution and technical language issues. |
| ChatGPT | Basic structure and gap identification in stronger outputs; lower ratings reflected insufficient detail, unsupported or fabricated content and references, weak terminology and incoherent organisation. |

Implicit evaluation criteria:
- **Pragmatic utility:** usefulness as a starting point despite shortcomings.
- **Critical trade-off in judgement:** balancing practical usefulness with scholarly quality.
- **Amplification of human error:** reproduction of inaccuracies already present in source material.
- **Selective acceptance:** accepting, adapting or rejecting generated themes according to expert judgement.
- **Verifiability over factuality:** traceability supports verification but does not guarantee correctness.

### Literature review quality characterisation (§6.3)

Three themes and ten quality criteria were derived inductively through reflexive thematic analysis. Frequencies refer to coded occurrences, not numbers of experts; percentages are within each theme as reported in §6.3.1.

| Theme | Criterion | Frequency | Percentage | Meaning |
|---|---|---:|---:|---|
| Content Completeness and Credibility | Coverage | 43 | 63% | Comprehensive, relevant and accurate thematic coverage |
| | Citation Accuracy | 12 | 18% | Correct attribution to verifiable sources |
| | Citation Distribution | 11 | 16% | Balanced and consistent citation support |
| | Crosschecking | 2 | 3% | Comparison with human-authored work and identification of insights |
| Quality Coherence and Academic Discourse | Critical Analysis | 25 | 40% | Comparison, contrast, synthesis and gap identification |
| | Logical Flow | 22 | 35% | Coherent progression and transitions |
| | Logical Structure | 16 | 25% | Effective organisation |
| Stylistic and Technical Rigour | Academic Language Usage | 10 | 62% | Accurate disciplinary terminology and definitions |
| | Narrative Tone | 4 | 25% | Natural, fluent and authoritative academic voice |
| | Language Quality | 2 | 12% | Grammatical, syntactical and compositional quality |

See Appendices J–N for the thematic framework, indicators, rubrics and detailed analysis.

## Chapter 7 — Quality Criteria Evaluation Results

### Quantitative results (§7.1.1, Table 7.3)

95 heading-description ratings across 27 expert evaluations.

| Heading Representativeness | Frequency | Percentage (reported) |
|---|---:|---:|
| Extremely Representative | 40 | 42% |
| Very Representative | 39 | 41% |
| Moderately Representative | 12 | 13% |
| Slightly Representative | 4 | 4% |
| Not at all Representative | 0 | 0% |

83% were Extremely or Very Representative. No expert identified an important missing heading.

### Qualitative results (§7.1.2–7.1.3, Tables 7.4–7.6)

Experts' reasoning strongly aligned with the predefined categories. Extremely Representative descriptions offered comprehensive coverage and additional depth; Very Representative descriptions captured core themes with minor omissions; Moderately Representative descriptions had partial coverage and some inaccuracies; Slightly Representative descriptions missed central themes or contained substantial inaccuracies.

Additional factors influencing ratings: efficiency gains; reliance on background sections; limitations in information availability; limitations in inferential reasoning; scope limitations of the paper set; paper selection error; broader disciplinary expectations.

| Theme | Code | Frequency | Within-theme percentage |
|---|---|---:|---:|
| Coverage | Inclusion of Core Themes | 64 | 56% |
| Coverage | Comprehensive Detail | 22 | 19% |
| Coverage | Incomplete Description | 13 | 11% |
| Coverage | Incorrect Description | 8 | 7% |
| Coverage | Insufficient Depth | 8 | 7% |
| Academic Language Usage | Incorrect Terminology | 2 | 100% |

Coverage aligned directly with the intended definition of Heading Representativeness (accurate and comprehensive reflection of the paper set). Academic Language Usage extended that definition by introducing disciplinary terminology precision. See Appendices O–P for the thematic framework and detailed analysis.

### Section-level quantitative results (§7.2, Tables 7.7–7.9)

27 ratings per criterion.

| Criterion | Excellent | Good | Fair | Poor | Very Poor | Excellent or Good |
|---|---:|---:|---:|---:|---:|---:|
| Structure and Logical Flow | 11 | 11 | 5 | 0 | 0 | 81.48% |
| Critical Analysis | 11 | 13 | 2 | 1 | 0 | 88.89% |
| Coverage | 18 | 9 | 0 | 0 | 0 | 100% |

### Section-level qualitative evidence and limitations

Comments for these three criteria were generally brief and confirmed ratings without enough elaboration for reflexive thematic analysis. Consequently, Chapter 7 does not establish the extent of alignment between experts' reasoning and the predefined criteria for these three dimensions. The positive distributions reflect perceived quality within the evaluated cases, not independently verified factual accuracy or generalisable performance.

The results support the value of workflow and rhetorical guidance while retaining researcher responsibility for verification, critical judgement and revision. Only aggregate findings are presented here; no participant-level data are included.
