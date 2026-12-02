# LitTraceAI

This repository implements LitTraceAI (Literature Traceability using Artificial Intelligence), a prototype tool based on retrieval-augmented generation (RAG). It drafts literature review sections based on the papers researchers selected to conduct the literature review. LitTraceAI supports **researcher agency** through sentence-level inspection of source evidence, its rhetorical roles and transformations, and citation support.

## 📖 Overview

LitTraceAI combines AI-Assisted Literature Review (AILR) principales, the rhetorical structure of scientific writing, and trustworthiness principles to guide evidence organisation, synthesis, and researcher inspection.
- **AILR principles.** Supports Literature Review Planning and Critical Synthesis and Knowledge Organisation, with researcher agency guiding draft inspection. [Explore the AILR framework](https://github.com/fcobolanos/RWG_Survey/tree/main).
- **Rhetorical structure.** Uses a fine-tuned Gemma 2 9B classifier to identify the roles of sentences in source literature review sections, including study descriptions, results, limitations, and research gaps. [Explore the classifier](https://github.com/fcobolanos/Classifying-the-Components-of-a-Literature-Review).
- **Thematic organisation.** Groups evidence under topic headings, following a concept-centric approach (Webster and Watson, 2002), and ranks sentences by relevance.
- **Synthesis across studies.** Drafts sections with a topic overview, analysis of convergences and divergences, and research gap synthesis.
- **Trustworthiness and inspection.** Prioritises robustness, transparency, and accountability through relevance ranking, sentence-level provenance, transformation labels, and citation-support assessments, helping researchers decide what to retain, revise, or reject.

## 🎯 Intended Use and Researcher Responsibility

LitTraceAI starts with a collection of relevant papers selected by the researcher and produces an **initial draft** for evaluation, revision, and refinement before incorporation into the final manuscript. Researchers remain responsible for validating citations, checking factual accuracy and potential plagiarism, and assessing whether the synthesis faithfully represents the findings and contributions of the cited studies.

## 🔍 Trustworthiness Design Principles

LitTraceAI uses RAG to combine evidence from selected research papers with language model generation. Trustworthiness in RAG encompasses accuracy, reliability, fairness, transparency, accountability, and user privacy when integrating external knowledge into generated outputs (Ni et al., 2025). The framework guiding LitTraceAI identifies six dimensions: factuality, robustness, fairness, transparency, accountability, and privacy (Zhou et al., 2024b).

LitTraceAI prioritises three of these dimensions through features that help researchers inspect and evaluate a generated review:

- **Robustness through evidence ranking.** Source sentences are assessed and ranked by their relevance to each section heading. This prioritises evidence suited to the topic and reduces the influence of noisy or weakly relevant information on the synthesis.
- **Transparency through sentence-level inspection.** Researchers can see which source sentences contributed to each generated sentence, their rhetorical roles, and how their information was transformed during synthesis. Transformation labels include reuse with minor edits, paraphrasing, summarisation, and critical references. The implementation code is also available for inspection.
- **Accountability through verifiability.** Verifiability means grounding generated claims in supporting evidence and presenting them so that people can readily check that support (Zhang et al., 2025e). Validated provenance identifiers link generated sentences to exact source sentences. Automated citation-support assessments indicate full, partial, or no support, allowing researchers to review each assessment alongside the cited evidence.

Together, these features support **researcher agency** and informed trust. Researchers can inspect how individual sentences were generated, assess their evidential support, and decide what to revise or retain. Citation-support assessments address whether the cited evidence substantiates a claim. Researchers remain responsible for checking factual accuracy and the suitability of the synthesis for their manuscript.

## 🔄 Literature Review Workflow

The workflow is grounded in **AI-Assisted Literature Review (AILR)**, which conceptualises AI support for the scholarly activities involved in developing a literature review while preserving researcher judgement and accountability. AILR encompasses Literature Discovery and Selection, Literature Review Planning, Critical Synthesis and Knowledge Organisation, and Iterative Development. [Explore the AILR framework](https://github.com/fcobolanos/RWG_Survey/tree/main).


LitTraceAI implements **Literature Review Planning** through thematic headings and section organisation, and **Critical Synthesis and Knowledge Organisation** through rhetorical classification, evidence ranking, and synthesis across studies. Its Generation Inspection stage supports researcher agency within the **AI-in-the-Loop** paradigm, where researchers lead scholarly decisions and AI supplies supporting information and analysis (Natarajan et al., 2025). The pipeline takes researcher-selected papers as input and produces a draft for subsequent researcher evaluation and refinement.

LitTraceAI translates these activities and the researcher agency principle into five processing and inspection stages, shown in the flowchart and outlined below.

![LitTraceAI five-stage literature review workflow](./images/LitTraceAI_Workflow.png)

1. **Rhetorical role classification** assigns a functional role to each source sentence.
2. **Section heading identification** identifies subtopics (headings) and groups source sentences under headings.
3. **Sentence relevance assessment** scores the evidence for each heading.
4. **Literature review construction** synthesises the evidence into draft sections with citations and provenance links.
5. **Generation inspection** lets researchers inspect the source evidence, see how it was transformed, and review the citation-support assessment.

## 💻 Implementation Architecture

LitTraceAI implements the literature review workflow as a modular processing pipeline. The overall architecture diagram shows three levels of organisation:

- **Modules** define the major phases of the pipeline, each with an overall purpose, input, and output.
- **Functional units** group related operations within each module, such as document parsing, evidence organisation, or generated content inspection.
- **Procedures** carry out the individual processing operations within each functional unit. Each procedure consumes data, performs an operation, and produces an output that can feed another procedure within the same unit, another functional unit, or a subsequent module.

This flow connects paper preparation in Module 1, review generation in Module 2, and interactive inspection in Module 3. 

![LitTraceAI overall architecture](./images/LitTraceAI_Architecture_General.png)

### Module 1 : Data Ingestion & Preprocessing

- **Input.** A predefined collection of research papers in PDF format, selected by the researcher.
- **Process.** Converts the selected papers into a consistent collection of sentence-level evidence by extracting literature review text and bibliographic information, aligning identifiers across papers and references, and preparing the text for analysis.
- **Output.** An enriched paper-level dataset, a bibliographic-reference dataset with standardised identifiers, and literature review sentences in their original and coreference-resolved forms. These supply Module 2 with structured evidence and its associated paper information.

![LitTraceAI Module 1 architecture](./images/LitTraceAI_Architecture_Module1.png)

### Module 2 : Literature Analysis & Synthesis

- **Input.** Source sentences and their associated paper information prepared by Module 1.
- **Process.** Uses the rhetorical roles of source sentences to organise evidence by theme, prioritise relevant material, compare findings across studies, and synthesise structured review sections while preserving links to the sources.
- **Output.** A literature review draft organised by section headings, with citations and provenance identifiers linking each generated sentence to the source sentences used to construct it.

![LitTraceAI Module 2 architecture](./images/LitTraceAI_Architecture_Module2.png)

### Module 3 : Content Transparency & Inspection

- **Input.** The literature review draft and provenance identifiers from Module 2, together with the corresponding source sentences, paper metadata, and reference information prepared earlier in the pipeline.
- **Process.** Examines how source evidence was used in each generated sentence and how well the citations support its claims, then brings the draft, evidence, and assessments together for interactive researcher inspection.
- **Output.** A self-contained interactive HTML literature review in which researchers can inspect the source evidence, rhetorical roles, information transformations, and citation-support assessments associated with each generated sentence.

![LitTraceAI Module 3 architecture](./images/LitTraceAI_Architecture_Module3.png)

## 💻 Code Information

The LitTraceAI processing pipeline is implemented using customised Python and R scripts, a fine-tuned Gemma 2 9B classifier, and large language models (LLMs). The table maps each procedure to its implementation. [Browse the implementation code](https://github.com/fcobolanos/LitTraceAI_Implementation/tree/main/code).

To see which sources the pipeline used for each generated literature review, consult the selected papers and their corresponding TEI-XML files in the  [raw data directory](https://github.com/fcobolanos/LitTraceAI_Implementation/tree/main/raw%20data).


| Module | Functional unit | Procedure | Implementation |
| --- | --- | --- | --- |
| 1. Data Ingestion & Preprocessing | Document Parsing & Structuring | M1-P1 Document Parsing | [GROBID web interface](https://kermitt2-grobid.hf.space/) |
| | | M1-P2 Data Extraction | Python script |
| | | M1-P3 Literature Review Aggregation | R script |
| | Cross-Dataset Identifier Integration | M1-P4 Reference Identifier Standardisation | R script |
| | | M1-P5 Publication Identifier Standardisation | R script |
| | Text Normalisation & Segmentation | M1-P6 Coreference Resolution | GPT-4o |
| | | M1-P7 Sentence Segmentation Preprocessing | R script |
| | | M1-P8 Sentence Segmentation and Change Detection | R script |
| 2. Literature Analysis & Synthesis | Sentence Annotation & Traceability | M2-P1 Sentence Role Classification | Fine-tuned Gemma 2 9B script |
| | | M2-P2 Provenance Identification & Validation | R script |
| | Thematic Organisation & Relevance Evaluation | M2-P3 Section Heading Discovery | GPT-4o |
| | | M2-P4 Sentence-to-Section Heading Mapping | GPT-4o |
| | | M2-P5 Sentence Relevance Assessment | DeepSeek-R1 |
| | Comparative Relationship Identification | M2-P6 Sentence Pair Validation & Relationship Classification | GPT-4o |
| | Section Synthesis & Composition | M2-P7 Evidence-Grounded Section Construction | GPT-4o |
| 3. Content Transparency & Inspection | Generated Content Inspection | M3-P1 Text Transformation Analysis | GPT-4o |
| | | M3-P2 Citation Support Evaluation | GPT-4o |
| | Content Preparation & Interactive Inspection | M3-P3 Interactive Content Rendering | Python script |

**Sentence Role Classification.** The fine-tuned Gemma 2 9B script classifies each segmented sentence into one of the seven rhetorical categories defined by the annotation schema in Section 3.2.2. [View the Gemma classifier notebook](https://github.com/fcobolanos/Classifying-the-Components-of-a-Literature-Review/blob/main/code/fine-tuning/LRO_ft_Gemma.ipynb).

**Model selection.** GPT-4o implements the procedures that rely on an LLM, with DeepSeek-R1 used for Sentence Relevance Assessment. During development, a preliminary heuristic evaluation for model selection ran the complete LitTraceAI pipeline on ten cases across three disciplines (five in computer science, three in business, and two in psychology). It considered Mistral, Sonnet, OLMo, GPT-4o, and DeepSeek-R1. GPT-4o and DeepSeek-R1 gave the best results for their respective procedures. The expert evaluation reported in subsequent chapters was conducted separately.

**LLM calls.** Each procedure that uses an LLM makes exactly one call to its assigned model per execution.

**Prompt design and temperature.** The prompt template for each LLM-based procedure was refined iteratively following Berryman and Ziegler (2024). The temperature was set to `0` for consistency. During the preliminary evaluation, values above `0` changed the scientific terminology in generated content, altering its intended meaning and reducing the quality of the affected procedures.

## 🧪 Expert Evaluation Protocol

The expert evaluation used a **convergent mixed-methods design**, combining five-point quantitative ratings with qualitative explanations and semi-structured discussion. **Twenty-six researchers contributed 27 evaluations**. The process had three steps, illustrated in the original evaluation protocol figure.

![Expert evaluation protocol: paper collection, evaluation session and open discussion](./images/Evaluation_Protocol.png)

### Step 0 · Paper Collection

Experts provided research papers relevant to their area of expertise. The same set of papers was used to generate three literature reviews using **ChatGPT (baseline)**, **Partial LitTraceAI** and **Full LitTraceAI**. The three outputs were anonymised as Reviews A, B and C, then sent for advance reading.

### Step 1 · Evaluation Session

**1.1 Expert background and scientific-writing practices.** Researchers reported their discipline, research and publication experience, familiarity with writing and reviewing literature reviews, English proficiency, and use of AI and non-AI scientific-writing tools.

**1.2 Blind evaluation of three anonymised reviews.** Experts independently rated the overall scholarly quality of each output on a five-point scale (Very Poor to Excellent), explaining each rating. The identities of the three systems were hidden.

**1.3 Detailed evaluation of Full LitTraceAI.** Experts evaluated the disclosed Full Pipeline output, including **Heading Representativeness** of the heading–description pairs. Each expert also selected one review section to rate **Structure and Logical Flow**, **Critical Analysis** and **Coverage**, with qualitative explanations.

### Step 2 · Open Discussion

The semi-structured discussion addressed comparisons with other GenAI tools, LitTraceAI's strengths and weaknesses, potential research uses, and desired improvements. Detailed open-discussion results are covered in **Chapter 8** of the thesis and in the [LitTraceAI Evaluations repository](https://github.com/fcobolanos/LitTraceAI_Evaluations).

## 📊 Chapter 6 · Comparative Performance Evaluation Results

### Quantitative results

**Overall quality ratings** (Table 6.2; 27 evaluations per approach):

| Approach | Excellent | Good | Fair | Poor | Very Poor | Good or Excellent |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Full LitTraceAI | 7 | 16 | 2 | 2 | 0 | **23/27 (85.19%)** |
| Partial LitTraceAI | 0 | 14 | 9 | 3 | 1 | **14/27 (51.85%)** |
| ChatGPT | 0 | 5 | 14 | 6 | 2 | **5/27 (18.52%)** |

A post-hoc comparison of independently assigned ratings found that **Full LitTraceAI was uniquely highest-rated in 18 cases**, and tied for highest in the other nine (eight ties with Partial LitTraceAI and one three-way tie). The Partial Pipeline was rated higher than ChatGPT in 14 cases, tied in 12 and lower in one (Tables 6.3–6.4). Experts did **not** directly rank the approaches.

### Qualitative results

Experts' rating rationales were examined through reflexive thematic analysis (§6.2).

| Approach | Patterns identified in the experts' explanations |
| --- | --- |
| **Full LitTraceAI** | Stronger thematic integration, coherent organisation, cross-study synthesis, literature coverage and research-gap identification. Some outputs still exhibited source fidelity, attribution and analytical-depth problems. |
| **Partial LitTraceAI** | Stronger reviews had useful thematic organisation, but weaker examples showed fragmentation, limited synthesis and detail, inconsistent coverage, attribution problems or technical-language issues. |
| **ChatGPT** | Some outputs offered a basic structure, but experts noted insufficient detail, weaker synthesis, questionable or unsupported claims and references, terminology problems and organisational weaknesses. |

Experts also applied **five implicit considerations** (Table 6.6): pragmatic utility; a critical trade-off in judgement; amplification of errors already in source papers; selective acceptance of generated insights; and the value of verifiability even where factual correctness still needs checking.

### Ten empirically grounded quality criteria

The thematic analysis of rating explanations yielded **three themes and ten criteria** (§6.3):

| Theme | Criteria | Coded occurrences (within-theme) |
| --- | --- | --- |
| **Content Completeness and Credibility** | Coverage; Citation Accuracy; Citation Distribution; Crosschecking | 43; 12; 11; 2 |
| **Quality Coherence and Academic Discourse** | Critical Analysis; Logical Flow; Logical Structure | 25; 22; 16 |
| **Stylistic and Technical Rigour** | Academic Language Usage; Narrative Tone; Language Quality | 10; 4; 2 |

Frequencies reflect **coded occurrences, not distinct participants**. This framework characterises what experts considered high-quality scholarly literature reviews; it is not a claim that the prototype automatically satisfies all ten criteria. Detailed indicators and evaluation rubrics are supplied in the thesis appendices.

## 📈 Chapter 7 · Quality Criteria Evaluation Results

### Quantitative results

**Heading Representativeness** (Table 7.3; 95 heading–description ratings across 27 evaluations):

| Rating | Number | Reported percentage |
| --- | ---: | ---: |
| Extremely Representative | 40 | 42% |
| Very Representative | 39 | 41% |
| Moderately Representative | 12 | 13% |
| Slightly Representative | 4 | 4% |
| Not at all Representative | 0 | 0% |

**79/95 (approximately 83%)** were rated Extremely or Very Representative. Experts identified no important missing heading.

**Section-level criteria** (Tables 7.7–7.9; 27 ratings per criterion):

| Criterion | Excellent | Good | Fair | Poor | Very Poor | Good or Excellent |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Structure and Logical Flow | 11 | 11 | 5 | 0 | 0 | **22/27 (81.48%)** |
| Critical Analysis | 11 | 13 | 2 | 1 | 0 | **24/27 (88.89%)** |
| Coverage | 18 | 9 | 0 | 0 | 0 | **27/27 (100%)** |

### Qualitative results

**Heading Representativeness.** Explanations tended to match the rubric: highly representative descriptions accurately covered core themes and offered depth; lower-rated descriptions omitted important material, lacked depth or contained inaccuracies. The analysis identified **Coverage** (inclusion of core themes, comprehensive detail, incomplete or incorrect descriptions and insufficient depth) and **Academic Language Usage** (incorrect terminology) as relevant themes (Tables 7.4–7.6).

Experts also discussed contextual factors: efficiency gains, reliance on background sections, incomplete source information, inferential reasoning limits, the scope and relevance of selected papers, and broader disciplinary expectations (Table 7.5).

**Structure and Logical Flow, Critical Analysis and Coverage.** Explanations for these three section-level criteria were generally brief. The dissertation therefore does **not** claim sufficient qualitative detail to establish how consistently the experts interpreted all three evaluation criteria (§7.2).

### Interpretation and limitations

The evaluations indicate that **workflow guidance combined with rhetorical sentence structures improved expert-perceived review quality in these cases**, with positive assessments of organisation, synthesis and coverage. The evaluations are descriptive and context-dependent; they do not establish generalisable superiority, independent factual accuracy or automated citation correctness. Researchers remain responsible for verifying cited evidence and revising generated content.

For full tables, coded frequencies, methodological notes and chapter references, see the [detailed evaluation documentation](./evaluation/README.md). The related [LitTraceAI Evaluations repository](https://github.com/fcobolanos/LitTraceAI_Evaluations) provides a complementary research-agenda presentation.

## 🚀 Usage Instructions

**1. Prerequisites**

- Python 3.9 or higher for the Python scripts and notebooks.
- R for the R scripts.
- An OpenAI API key for GPT-4o calls.
- Amazon Bedrock access with permission to invoke DeepSeek-R1 for Sentence Relevance Assessment (M2-P5).

**2. Execution**

1. Select the papers for your literature review. To reproduce a provided example, use the selected papers and their corresponding TEI-XML files in the [raw data directory](./raw%20data).
2. Run the procedures sequentially in the order listed in the [Code Information table](#-code-information), from M1-P1 through M3-P3. Use the outputs of earlier procedures as inputs to later procedures where required. The [code directory](./code) contains the available scripts and notebooks.
3. At **M2-P1 · Sentence Role Classification**, follow the **Fine-Tuning** instructions in the classifier repository before running the classification notebook. See [the classifier’s Usage Instructions](https://github.com/fcobolanos/Classifying-the-Components-of-a-Literature-Review#-usage-instructions).

## 🚀 Explore the Interactive Examples

The interface catalogue lists **26 LitTraceAI-generated literature reviews across 12 research fields**. Choose a review to explore the generated sections, the source sentences behind individual claims, and the citation-support assessments.

[Open the LitTraceAI Interface](https://fcobolanos.github.io/LitTraceAI_Interface/)
