# LitTraceAI: An Architecture for Verifiable AI-Assisted Literature Review

<p align="center">
  <a href="https://fcobolanos.github.io/LitTraceAI_Interface/"><img alt="Interactive Interface" src="https://img.shields.io/badge/Interactive_Interface-2563eb?style=for-the-badge"></a>
  <a href="#-implementation-architecture"><img alt="Architecture" src="https://img.shields.io/badge/Architecture-475569?style=for-the-badge"></a>
  <a href="#-expert-evaluation-protocol"><img alt="Evaluation Protocol" src="https://img.shields.io/badge/Evaluation_Protocol-475569?style=for-the-badge"></a>
  <a href="#-expert-evaluation-results"><img alt="Evaluation Results" src="https://img.shields.io/badge/Evaluation_Results-475569?style=for-the-badge"></a>
</p>

This repository documents the architecture, implementation, and expert evaluation of LitTraceAI (Literature Traceability using Artificial Intelligence), a research prototype developed to operationalise an architecture for AI-Assisted Literature Review using retrieval-augmented generation (RAG).

LitTraceAI takes as input a curated set of research papers previously selected by domain experts and generates draft literature review sections. This approach focuses on the synthesis of scientific literature independently of the precision and recall challenges associated with literature retrieval and screening.

A key feature of LitTraceAI is its provenance mechanism, grounded in the principle of verifiability. It enables researchers to inspect how generated content was constructed, which source sentences were used, their rhetorical roles, how they were transformed, and the extent to which the cited evidence supports the generated claims. Through these mechanisms, LitTraceAI explores how AI can support researchers in synthesising scientific evidence while maintaining transparency, researcher agency, and human oversight.

## Repository Organisation

This repository is organised into the following sections, covering the conceptual foundations, design principles, architecture, implementation, and expert evaluation of LitTraceAI.

| Section | Description |
|---|---|
| [Overview](#-overview) | Introduces the conceptual and methodological foundations guiding the design of LitTraceAI. |
| [Intended Use and Researcher Responsibility](#-intended-use-and-researcher-responsibility) | Defines the intended scope of the prototype and the responsibilities researchers retain when using AI-generated literature reviews. |
| [Trustworthiness Design Principles](#-trustworthiness-design-principles) | Explains how robustness, transparency, and accountability inform the design of LitTraceAI. |
| [Literature Review Workflow](#-literature-review-workflow) | Describes the literature review activities supported by LitTraceAI and their relationship to the AI-Assisted Literature Review framework. |
| [Implementation Architecture](#-implementation-architecture) | Presents the proposed modular architecture, its functional units, procedures, and data flows. |
| [Code Information](#-code-information) | Maps the architectural procedures to their corresponding scripts, classifiers, and language models. |
| [Usage Instructions](#-usage-instructions) | Provides the technical prerequisites and instructions for executing the prototype's processing pipeline. |
| [Expert Evaluation Protocol](#-expert-evaluation-protocol) | Describes the mixed-methods research design and procedures used to evaluate LitTraceAI with domain experts. |
| [Expert Evaluation Results](#-expert-evaluation-results) | Presents the quantitative and qualitative findings, including comparative assessments, detailed evaluations of LitTraceAI-generated reviews, and links to expert feedback. |
| [Explore the Interactive Examples](#-explore-the-interactive-examples) | Provides access to 26 generated literature reviews across 12 research fields, enabling readers to inspect source evidence, sentence-level provenance, and citation support. |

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

The following architecture diagram illustrates how paper preparation in Module 1, review generation in Module 2, and interactive inspection in Module 3 are connected.

![LitTraceAI overall architecture](./images/LitTraceAI_Architecture_General.png)

### Module 1 : Data Ingestion & Preprocessing

- **Input.** A predefined collection of research papers in PDF format, selected by the researcher.
- **Process.** Converts the selected papers into a consistent collection of sentence-level evidence by extracting literature review text and bibliographic information, aligning identifiers across papers and references, and preparing the text for analysis.
- **Output.** An enriched paper-level dataset, a bibliographic-reference dataset with standardised identifiers, and literature review sentences in their original and coreference-resolved forms. These supply Module 2 with structured evidence and its associated paper information.

The following diagram shows how the functional units and procedures in Module 1 transform the selected papers into structured sentence-level evidence.

![LitTraceAI Module 1 architecture](./images/LitTraceAI_Architecture_Module1.png)

### Module 2 : Literature Analysis & Synthesis

- **Input.** Source sentences and their associated paper information prepared by Module 1.
- **Process.** Uses the rhetorical roles of source sentences to organise evidence by theme, prioritise relevant material, compare findings across studies, and synthesise structured review sections while preserving links to the sources.
- **Output.** A literature review draft organised by section headings, with citations and provenance identifiers linking each generated sentence to the source sentences used to construct it.

Building on the evidence prepared in Module 1, the following diagram illustrates how Module 2 organises, evaluates, and synthesises source sentences into a literature review draft.

![LitTraceAI Module 2 architecture](./images/LitTraceAI_Architecture_Module2.png)

### Module 3 : Content Transparency & Inspection

- **Input.** The literature review draft and provenance identifiers from Module 2, together with the corresponding source sentences, paper metadata, and reference information prepared earlier in the pipeline.
- **Process.** Examines how source evidence was used in each generated sentence and how well the citations support its claims, then brings the draft, evidence, and assessments together for interactive researcher inspection.
- **Output.** A self-contained interactive HTML literature review in which researchers can inspect the source evidence, rhetorical roles, information transformations, and citation-support assessments associated with each generated sentence.

The following diagram illustrates how Module 3 connects the generated draft with its source evidence and prepares the content for interactive inspection.

![LitTraceAI Module 3 architecture](./images/LitTraceAI_Architecture_Module3.png)

## 💻 Code Information

The LitTraceAI processing pipeline is implemented using customised Python and R scripts, a fine-tuned Gemma 2 9B classifier, and large language models (LLMs). [Browse the implementation code](https://github.com/fcobolanos/LitTraceAI_Implementation/tree/main/code).

To see which sources the pipeline used for each generated literature review, consult the selected papers and their corresponding TEI-XML files in the  [raw data directory](https://github.com/fcobolanos/LitTraceAI_Implementation/tree/main/raw%20data).

The following table maps the procedures within each module and functional unit to their corresponding implementation, including scripts, classifiers, and language models.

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

**Model selection.** GPT-4o implements the procedures that rely on an LLM, with DeepSeek-R1 used for Sentence Relevance Assessment. During development, a preliminary heuristic evaluation for model selection ran the complete LitTraceAI pipeline on ten cases across three disciplines (five in computer science, three in business, and two in psychology). It considered Mistral, Sonnet, OLMo, GPT-4o, and DeepSeek-R1. GPT-4o and DeepSeek-R1 gave the best results for their respective procedures. The expert evaluation presented below was conducted separately.

**LLM calls.** Each procedure that uses an LLM makes exactly one call to its assigned model per execution.

**Prompt design and temperature.** The prompt template for each LLM-based procedure was refined iteratively following Berryman and Ziegler (2024). The temperature was set to `0` for consistency. During the preliminary evaluation, values above `0` changed the scientific terminology in generated content, altering its intended meaning and reducing the quality of the affected procedures.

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

## 🔄 Expert Evaluation Protocol

The evaluation of LitTraceAI employed a convergent mixed-methods design, combining quantitative ratings with qualitative explanations and open-ended responses. Twenty-six experienced researchers contributed 27 evaluations.

The following figure illustrates the three steps of the evaluation protocol: Paper Collection, Evaluation Session, and Open Discussion.

![Expert evaluation protocol showing paper collection, the evaluation session, and open discussion](./images/Evaluation_Protocol.png)

### Step 0 · Paper Collection

Each expert provided a set of research papers relevant to their area of expertise. Three literature reviews were generated from the same set of papers using three approaches:

- **ChatGPT (Baseline):** Literature review generation without the structured guidance provided by LitTraceAI.
- **Partial LitTraceAI:** Literature review generation guided by the proposed workflow without sentence-level rhetorical guidance.
- **Full LitTraceAI:** Literature review generation guided by both the proposed workflow and sentence-level rhetorical structures.

The three literature reviews were anonymised and sent to the expert for advance reading.

### Step 1 · Evaluation Session

The evaluation session comprised three activities:

**1.1 Expert Background and Scientific-Writing Practices.** Collection of information about the experts' research experience, disciplinary background, publication record, literature review experience, English proficiency, and scientific-writing practices.

**1.2 Blind Evaluation of Three Anonymised Reviews.** Experts independently evaluated the overall quality of each anonymised literature review using a five-point rating scale and provided qualitative explanations for their ratings.

**1.3 Detailed Evaluation of Full LitTraceAI Output.** Experts evaluated the representativeness of the generated heading–description pairs and assessed a selected literature review section according to three quality criteria: Structure and Logical Flow, Critical Analysis, and Coverage.

### Step 2 · Open Discussion

A semi-structured discussion explored experts' perceptions of LitTraceAI, including comparisons with other generative AI tools, perceived strengths and weaknesses, potential use in research practice, and desired features and improvements.

## 📊 Expert Evaluation Results

### Step 1.1 · Participant Profile and Scientific-Writing Practices

The 26 participants came from social and behavioural sciences (15), STEM (6), and health and life sciences (5). They averaged 17 years of research experience, had each published at least 10 peer-reviewed papers, and reported extensive experience writing or evaluating literature reviews. All reported advanced or native English proficiency and evaluated a topic within an established research area.

General-purpose generative AI, reference managers, and writing tools were the most commonly reported tool categories. Participants mainly used generative AI for language support, especially improving writing style (84.6%), checking grammar and spelling (80.8%), and translating text (73.1%). Fewer reported using it to generate literature reviews (42.3%). The profile provides context for the evaluation. The writing-practice responses were collected in Step 1.1.

---

### Step 1.2 · Blind Evaluation of Three Anonymised Reviews

The Blind Evaluation examined the perceived quality of literature review sections generated by the three approaches, the explicit and implicit criteria experts applied when evaluating their quality, and how experts characterised literature review quality.

#### Quantitative Findings

Experts independently assessed the overall quality of the three literature reviews against the standard of a high-quality literature review section written by a skilled researcher. The following table presents the distribution of ratings across the three approaches and five evaluation categories.

| Approach | Excellent | Good | Fair | Poor | Very Poor |
|---|---:|---:|---:|---:|---:|
| Full Pipeline | 7 | 16 | 2 | 2 | 0 |
| Partial Pipeline | 0 | 14 | 9 | 3 | 1 |
| ChatGPT | 0 | 5 | 14 | 6 | 2 |

The Full Pipeline received the most favourable evaluations, followed by the Partial Pipeline and ChatGPT. A post-hoc comparison of independently assigned ratings showed that the Full Pipeline received the sole highest rating in 18 of the 27 evaluations and shared the highest rating in the remaining nine. The Partial Pipeline received an equal or higher rating than ChatGPT in 26 of the 27 evaluations.

These findings suggest an association between structured workflow and sentence-level rhetorical guidance and more favourable expert evaluations. Given the descriptive and expert-based nature of the evaluation, the findings should be interpreted as indicative rather than conclusive.

#### Qualitative Findings

The qualitative analysis of experts' rating explanations identified explicit and implicit evaluation criteria and provided an empirically grounded characterisation of literature review quality.

##### Explicit evaluation criteria

Explicit criteria are evaluation standards that experts directly articulated when explaining the quality assigned to an output. These include coherence, analytical depth, synthesis, coverage, and citation quality. The following table summarises the strengths and limitations of each approach across the five rating categories.

| Category | Full Pipeline | Partial Pipeline | ChatGPT |
|---|---|---|---|
| Excellent | Integrates all themes; gap identification and comparison; high coherence | Rare occurrence; limited integration of themes | Not observed |
| Good | Strong structure, coverage, and synthesis; coherent and analytically developed | appropriate structural organisation; weaker depth; limited detail; partial synthesis | Basic structure and gap identification; limited depth; uneven citations |
| Fair | minor or inherited errors (misattribution) | Systemic issues in logical flow; fragmented structure; inconsistent coverage | Insufficient detail; fabricated/unsupported content; weak structure and terminology |
| Poor | Issues with source fidelity and organisation; occasional unsupported content; reduced analytical depth | Incorrect attribution; weak technical language; disjointed structure; limited synthesis | Fabricated references; invalid citations; incoherent structure; weak coverage |
| Very Poor | Not observed | Breakdown in organisation and logical flow; no coherent structure | Severe failures across all dimensions; fabricated content; invalid sources; disorganised and incoherent |

##### Implicit evaluation criteria

Beyond the explicit evaluation criteria, experts applied underlying considerations that influenced their judgements but were not expressed as formal standards of literature review quality. The following table summarises these considerations, highlighting the role of practical utility, expert judgement, and verifiability in evaluating AI-generated content.

| Aspect | Description |
|---|---|
| Pragmatic utility | Outputs may be evaluated positively when they provide a useful starting point for academic writing, even when they do not fully meet scholarly standards. |
| Critical trade-off in judgement | Experts balance usefulness against scholarly quality, acknowledging practical value while simultaneously maintaining critical evaluation standards. |
| Amplification of human error | High-performing pipelines may reproduce inaccuracies already present in the source material, demonstrating that AI can propagate existing human errors rather than independently fabricate them. |
| Selective acceptance | AI-generated themes and insights are accepted, adapted, or rejected depending on the expert’s judgement, research priorities, and perceived relevance to the topic. |
| Verifiability over factuality | LitTraceAI is grounded in the traceability of generated claims to supporting sources rather than the guarantee of factual correctness, requiring users to critically verify outputs against the underlying literature. |

##### Characterisation of literature review quality

Building on the analysis of experts' rating explanations, the reflexive thematic analysis identified ten quality criteria. The following table defines these criteria, providing an empirically grounded characterisation of literature review quality.

| Quality Criterion | Definition |
|---|---|
| **Coverage** | Refers to the degree to which the generated content captures all core themes comprehensively, maintains appropriate depth, avoids unnecessary details, and aligns headings with content while remaining factually accurate. |
| **Citation Accuracy** | Refers to the extent to which claims, concepts, and findings are correctly attributed to verifiable sources from the provided set of papers. |
| **Citation Distribution** | Refers to the consistency and balance with which citations are integrated throughout the text to support arguments. |
| **Crosschecking** | Refers to the extent to which the generated content supports comparison with human-authored work and enables the identification of new insights or research directions. |
| **Critical Analysis** | Refers to the extent to which the content demonstrates higher-order scholarly reasoning through comparison, contrast, synthesis, and gap identification. |
| **Logical Flow** | Refers to the extent to which ideas progress smoothly and coherently, with appropriate transitions and sustained topical focus. |
| **Logical Structure** | Refers to the clarity and effectiveness of the overall organisational strategy used to structure and present the literature. |
| **Academic Language Usage** | Refers to the accuracy, clarity, and appropriateness of domain-specific terminology and conceptual definitions. |
| **Language Quality** | Refers to the extent to which the text adheres to grammatical, syntactical, and compositional standards of academic writing. |
| **Narrative Tone** | Refers to the degree to which the text demonstrates a natural, fluent, and authoritative academic voice. |

---

### Step 1.3 · Detailed Evaluation of Full LitTraceAI Output

The Detailed Evaluation examined experts' assessments of the Full Pipeline according to four predefined quality criteria: Heading Representativeness, Structure and Logical Flow, Critical Analysis, and Coverage. It also examined the extent to which experts' interpretations aligned with the intended evaluative criteria.

#### Heading Representativeness

Heading Representativeness refers to the measure of how accurately and comprehensively the generated heading and its description reflect the content within a given set of papers.

##### Quantitative Findings

Across the 27 evaluations, experts assigned 95 ratings to generated heading–description pairs. The following table presents the distribution of ratings across the representativeness categories.

| Category | Frequency | Percentage |
|---|---:|---:|
| Extremely Representative | 40 | 42% |
| Very Representative | 39 | 41% |
| Moderately Representative | 12 | 13% |
| Slightly Representative | 4 | 4% |

Overall, 83% of the ratings fell within the two highest representativeness categories, and no experts identified important missing headings.

##### Qualitative Findings

The qualitative analysis examined the reasoning underlying experts' ratings, the additional factors influencing their judgements, and the extent to which their conceptualisation of Heading Representativeness aligned with its intended definition.

###### Alignment with predefined evaluation categories

Experts' explanatory reasoning demonstrated strong alignment with the predefined representativeness categories. The following table summarises the characteristics emphasised by experts when assigning each rating and their alignment with the intended evaluative criteria.

| Category definition | What experts emphasised | Alignment Level |
|---|---|---|
| Extremely Representative | Complete coverage of foundational themes, additional detail, comprehensive explanations, coherent synthesis | Strong alignment |
| Very Representative | Core themes captured, generally accurate, some missing detail but not enough to undermine representativeness | Strong alignment |
| Moderately Representative | Partial coverage, omissions of important themes, incomplete development of concepts, some inaccuracies | Strong alignment |
| Slightly Representative | Missing central themes, substantial inaccuracies, weak conceptual fit | Strong alignment |

These findings indicate that experts differentiated between adjacent rating categories based on thematic completeness, depth, and accuracy.

###### Factors influencing expert evaluations

Although experts generally evaluated heading descriptions according to the predefined representativeness categories, additional factors influenced how they interpreted and justified their ratings. The following table summarises these factors, which relate to the technology, the paper set, and the intended use of the generated output.

| Factor | Description |
|---|---|
| Efficiency Gains | The perceived value of LitTraceAI’s ability to reduce the time and effort required to complete a task while still producing useful outputs. |
| Reliance on background sections | The extent to which outputs depend on information extracted from specific sections of papers, potentially excluding relevant information located elsewhere in the papers. |
| Limitations in information availability | Situations where the information required for a complete or accurate description is absent from the source material available for analysis. |
| Limitations in inferential reasoning | Difficulties in identifying or reconstructing relationships that are implied rather than explicitly stated in the source material. |
| Scope limitations of the paper set | Constraints arising when the papers included for analysis do not fully represent the breadth, dimensions, or diversity of a topic. |
| Paper selection error | Distortions introduced when papers that are not relevant to the intended topic are included in the analysed corpus. |
| Broader disciplinary expectations | Recognition that a description may be accurate for the given set of papers but may not fully reflect how the topic is understood across the wider discipline. |
| Pragmatic utility | The extent to which an output remains useful for its intended purpose despite the presence of limitations or imperfections. |
| Selective acceptance | The recognition that a generated output may be valid and supported by the evidence, but not sufficiently important to be adopted or emphasised. |

Collectively, these factors help distinguish limitations attributable to LitTraceAI from those arising from the source material, paper selection, expert judgement, or the broader evaluation context.

###### Conceptualisation of Heading Representativeness

To further examine how experts conceptualised Heading Representativeness, the reflexive thematic analysis identified two themes: Coverage and Academic Language Usage. The following table presents the distribution of themes and codes identified in experts' rating explanations.

| Theme | Code | Code Frequency | Percentage within Code |
|---|---|---:|---:|
| Coverage | Inclusion of Core Themes | 64 | 56% |
| | Comprehensive Detail | 22 | 19% |
| | Incomplete Description | 13 | 11% |
| | Incorrect Description | 8 | 7% |
| | Insufficient Depth | 8 | 7% |
| Academic Language Usage | Incorrect Terminology | 2 | 100% |

Coverage aligned directly with the intended definition of Heading Representativeness through its emphasis on accuracy, comprehensiveness, and representation of source content. In contrast, Academic Language Usage extended beyond the intended definition by introducing the appropriateness and precision of disciplinary terminology as an additional consideration.

#### Structure and Logical Flow

Experts evaluated the organisation, coherence, and logical progression of ideas within a selected literature review section. The following table presents the distribution of ratings for this criterion.

| Category | Frequency | Percentage |
|---|---:|---:|
| Excellent | 11 | 40.74% |
| Good | 11 | 40.74% |
| Fair | 5 | 18.52% |

Overall, 81.48% of the ratings were classified as Excellent or Good, indicating generally favourable evaluations of the structure and logical flow of the generated sections.

#### Critical Analysis

Experts assessed the extent to which the selected literature review section demonstrated critical engagement with the scientific literature. The following table presents the distribution of ratings for this criterion.

| Category | Frequency | Percentage |
|---|---:|---:|
| Excellent | 11 | 40.74% |
| Good | 13 | 48.15% |
| Fair | 2 | 7.41% |
| Poor | 1 | 3.7% |

Overall, 88.89% of the ratings were classified as Excellent or Good, although the Fair and Poor ratings indicate some variability in analytical depth.

#### Coverage

Experts evaluated the extent to which the selected literature review section captured the relevant content of the paper set. The following table shows that Coverage received the strongest evaluations among the section-level criteria.

| Category | Frequency | Percentage |
|---|---:|---:|
| Excellent | 18 | 66.67% |
| Good | 9 | 33.33% |

All ratings were classified as Excellent or Good, indicating consistently favourable evaluations of Coverage.

Unlike Heading Representativeness, the qualitative explanations accompanying Structure and Logical Flow, Critical Analysis, and Coverage were generally brief and tended to confirm the assigned ratings. Consequently, they did not provide sufficient elaboration to support reflexive thematic analysis.

---

### Step 2 · Open Discussion

The Open Discussion examined broader expert feedback on LitTraceAI, including comparisons with other generative AI tools, perceived strengths and weaknesses, potential use in research practice, and desired features and improvements.

These findings informed the development of a research agenda for advancing AI-Assisted Literature Review. The complete qualitative findings and resulting research agenda are available in the complementary repository:

**[LitTraceAI Evaluations — Expert Feedback and Research Agenda](https://github.com/fcobolanos/LitTraceAI_Evaluations)**

## 🚀 Explore the Interactive Examples

The interface catalogue lists **26 LitTraceAI-generated literature reviews across 12 research fields**. Choose a review to explore the generated sections, the source sentences behind individual claims, and the citation-support assessments.

[Open the LitTraceAI Interface](https://fcobolanos.github.io/LitTraceAI_Interface/)

## 📚 References

The following works are cited in this README. Bibliographic details follow the reference list in *Generative AI for Supporting Literature Reviews in Research Papers* (Bolanos Burgos, 2026).

- Natarajan, S., Mathur, S., Sidheekh, S., Stammer, W., and Kersting, K. (2025). Human-in-the-loop or AI-in-the-loop? Automate or collaborate? In *Proceedings of the AAAI Conference on Artificial Intelligence*, 39, 28594–28600.
- Ni, B., Liu, Z., Wang, L., Lei, Y., Zhao, Y., Cheng, X., Zeng, Q., Dong, L., Xia, Y., Kenthapadi, K., et al. (2025). Towards trustworthy retrieval augmented generation for large language models: A survey. *arXiv preprint* arXiv:2502.06872. https://arxiv.org/abs/2502.06872
- Webster, J., and Watson, R. T. (2002). Analyzing the past to prepare for the future: Writing a literature review. *MIS Quarterly*, 26(2), xiii–xxiii.
- Zhang, J., Marone, M., Li, T., Van Durme, B., and Khashabi, D. (2025e). Verifiable by design: Aligning language models to quote from pre-training data. In *Proceedings of the 2025 Conference of the Nations of the Americas Chapter of the Association for Computational Linguistics: Human Language Technologies (Volume 1: Long Papers)*, 3748–3768.
- Zhou, Y., Liu, Y., Li, X., Jin, J., Qian, H., Liu, Z., Li, C., Dou, Z., Ho, T.-Y., and Yu, P. S. (2024b). Trustworthiness in retrieval-augmented generation systems: A survey. *arXiv preprint* arXiv:2409.10102. https://arxiv.org/abs/2409.10102

