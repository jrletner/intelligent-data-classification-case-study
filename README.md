# Intelligent Data Classification Engine

![Intelligent Data Classification: exact lookup, semantic search, confidence routing and human review](assets/banner.svg)

> **Use AI to resolve ambiguity, deterministic logic to handle known answers, and human expertise to validate the results.**
>
> A case study in hybrid classification, semantic retrieval, confidence-based recommendations, and enterprise application architecture.

[![Applied AI](https://img.shields.io/badge/Applied_AI-6D28D9)](https://github.com/jrletner)
![Vector Embeddings](https://img.shields.io/badge/Vector_Embeddings-2563EB)
![Power Platform](https://img.shields.io/badge/Power_Platform-742774)
![Human-in-the-Loop](https://img.shields.io/badge/Human_in_the_Loop-0F766E)

> [!NOTE]
> This repository is a technical case study, not a distributable application. Architecture diagrams are generalized, and examples use synthetic records. The original source code, datasets, configuration, and implementation-specific details are not included. The Azure modernization described below is proposed, not a completed migration.

---

## The problem

Classifying data sounds straightforward when every incoming record uses the same language and follows the same structure. Real data rarely does.

Different sources can describe the same concept with different terminology, inconsistent abbreviations, unfamiliar identifiers, or incomplete descriptions. Records that look similar may require different classifications, while records that look completely different may belong to the same category.

A rigid lookup works when the relationship is already known. A language model can help when it is not. Neither approach alone is sufficient for every record.

I wanted to build a system that could:

- Recommend classifications using previously established knowledge.
- Recognize meaningful relationships even when the wording differs.
- Communicate uncertainty rather than forcing a recommendation.
- Give domain experts control over final classifications.
- Use deterministic matching where a reliable mapping already exists.
- Evolve as the classification structure and the organization's needs change.

**The goal was not to apply AI to every record. It was to use the appropriate classification method for each problem.**

---

## What I built

An enterprise classification application that combines traditional application development with AI-assisted decision-making. My work included requirements analysis, experimentation with classification methods, implementation of the review experience, data and category modeling, and planning for a more flexible deployment architecture.

| Capability | Purpose |
| --- | --- |
| Traditional text-based classification | Explore a lexical baseline against which semantic approaches can be compared |
| Vector embeddings | Represent the meaning of descriptions as numerical vectors |
| Semantic retrieval | Find related examples beyond exact word matches |
| LLM-assisted reasoning | Evaluate candidate classifications using available context |
| Confidence indicators | Communicate how strongly the available evidence supports a recommendation |
| Human validation | Let an analyst accept a recommendation or choose a different classification |
| Deterministic lookup | Apply known mappings where exact matching is appropriate |
| Data dictionaries | Provide context for abbreviations, synonyms, and domain terminology |
| Configurable hierarchies | Organize records using maintained classification categories and parent relationships |

The system is designed around a distinction that matters in applied AI: **similarity is evidence, not proof of correctness.**

---

## How the approach evolved

The classification strategy grew through experimentation rather than starting with a predetermined AI architecture.

```mermaid
flowchart LR
    A["Lexical baseline<br/>Term-frequency representation"] --> B["Semantic retrieval<br/>Vector embeddings"]
    B --> C["Context-aware classification<br/>LLM reasoning"]
    C --> D["Hybrid strategy<br/>AI + deterministic lookup"]
```

### 1. Establish a traditional baseline

I initially explored term-frequency and bag-of-words methods. By representing text through its observed vocabulary, a classifier can identify patterns without asking a generative model to reason through every record.

This is useful as a baseline because it highlights what can be achieved with relatively simple text representations. Its limitation is that word overlap is not always a reliable proxy for meaning.

### 2. Introduce vector embeddings

Embeddings provide another way to represent text, allowing records with different wording to be compared by semantic similarity.

I explored embedding-based matching to retrieve related historical examples. Those examples give the system potentially useful context when there is no obvious exact match.

Semantic similarity is especially useful for discovering candidate relationships. It does not override the need to interpret terminology or account for meaningful differences between similar records.

### 3. Add language-model reasoning

I incorporated language-model reasoning into the classification process to evaluate records against the available classification context.

The goal was to move beyond asking which descriptions are closest in vector space and toward asking which classification is actually supported by the evidence.

I also evaluated model behavior and refined prompts to improve the usefulness of recommendations, especially for ambiguous records.

### 4. Move toward a hybrid approach

Not every classification requires semantic search or an LLM. For categories with a reliable, known identifier-to-category relationship, I implemented exact lookup as an alternative to AI matching.

I also designed a workflow to convert additional analyst-approved classifications into reusable mappings. Extending that workflow is part of the ongoing work.

The architectural principle is straightforward: use the least complex method that can reliably solve the problem.

---

## Classification architecture

The following diagram describes the generalized hybrid design. It combines implemented classification methods with a proposed expansion of the mapping feedback loop. It is not a reproduction of the original deployment or an assertion that every existing record passes through the same routing logic.

```mermaid
flowchart TD
    INPUT["Incoming record"] --> ROUTE{"Applicable known mapping?"}
    MAP[("Validated lookup mappings")] --> ROUTE
    ROUTE -->|Yes| EXACT["Deterministic classification"]
    ROUTE -->|No or ambiguous| RETRIEVAL["Semantic retrieval"]
    HISTORY[("Historical reference records")] --> RETRIEVAL
    RETRIEVAL --> REASON["LLM-assisted classification"]
    DICT[("Terminology dictionary")] --> REASON
    CATEGORIES[("Classification hierarchy")] --> REASON
    REASON --> CONF["Recommendation and confidence"]
    CONF --> REVIEW["Human review"]
    REVIEW -->|Accept or correct| RESULT["Validated classification"]
    REVIEW -->|Insufficient evidence| MANUAL["Manual investigation"]
    MANUAL --> RESULT
    EXACT --> RESULT
    RESULT -.->|Proposed expansion: approved reusable mapping| MAP
```

The deterministic route and the AI-assisted route serve different purposes. Known relationships can be resolved without model inference; uncertain relationships are reviewed using the available evidence.

### Semantic retrieval and reasoning

The AI-assisted path is responsible for surfacing useful candidate classifications, not establishing unquestionable answers.

```mermaid
flowchart LR
    A["Record description"] --> B["Embedding"]
    B --> C["Similarity search"]
    REF[("Reference embeddings")] --> C
    C --> D["Related examples"]
    D --> E["LLM evaluates context"]
    F["Terminology and category context"] --> E
    E --> G["Candidate classification"]
    E --> H["Confidence indicator"]
```

Examples identified through similarity search can help the reviewer understand possible relationships. For low-confidence cases, related records become useful supporting context even when the system cannot make a defensible recommendation.

---

## Confidence is part of the user experience

A classification recommendation is only useful if the person reviewing it knows when to trust it and when to investigate further.

I refined the recommendation experience to use high, medium, and low confidence indicators and to treat unresolved ambiguity as a reason to withhold confidence rather than force a seemingly precise answer.

| Indicator | Intended interpretation |
| --- | --- |
| High | Available evidence strongly supports a candidate classification |
| Medium | A plausible recommendation exists, but some uncertainty remains |
| Low | Evidence is limited or conflicting; investigate related records |
| Unresolved | No defensible recommendation can be made; manual review is required |

These indicators are **qualitative decision-support signals**, not statistically calibrated probabilities. The descriptions above illustrate the intended interpretation rather than disclose internal scoring rules.

The reviewer can accept a recommendation or select a different classification. The AI assists the decision; it does not replace the domain expert.

---

## Making validated knowledge reusable

One of the most valuable opportunities in the design is to avoid repeatedly solving a problem that has already been resolved.

I implemented deterministic lookups for classifications that have known, authoritative mappings. I also designed an extension that would allow an approved classification to establish a reusable mapping when one does not yet exist.

The following example illustrates the proposed extended workflow using unrelated, synthetic inventory data.

| Identifier | Description | Mapping status |
| --- | --- | --- |
| INV-A17 | Replacement filter cartridge | Known → Maintenance supplies |
| INV-B42 | Protective equipment kit | Not yet mapped |
| INV-C09 | Service support item | Ambiguous; review required |

In this example:

1. The first record can be classified directly using its existing mapping.
2. The second record can receive a recommendation and be reviewed by a human.
3. If the reviewer approves a reusable relationship, the mapping can be recorded for future exact matches.
4. The third record remains unresolved until additional evidence is available.

```mermaid
flowchart TD
    A["Record without an established mapping"] --> B["AI-assisted or manual classification"]
    B --> C["Human approves classification"]
    C --> D{"Reusable mapping appropriate?"}
    D -->|Yes| E["Save approved mapping"]
    D -->|No| F["Retain classification only"]
    E --> G["Future matching record"]
    G --> H["Exact lookup without AI inference"]
```

*The example and workflow above are illustrative. The mapping expansion is designed work, not a claim that the entire feedback loop has been deployed.*

This approach is not model fine-tuning. It is the deliberate reuse of validated business knowledge through structured lookup data.

---

## Terminology and classification data

A strong model still needs useful context. Abbreviations can have several meanings, descriptions can omit important information, and category definitions can change over time.

I worked with data dictionaries and terminology mappings to give the classification process additional domain context. I also developed and refactored classification hierarchies and administrative functionality as the application's requirements evolved.

A generalized conceptual data model is shown below. It is not the physical schema of the original application.

```mermaid
erDiagram
    CATEGORY ||--o{ CATEGORY : "parent of"
    CATEGORY ||--o{ CLASSIFIED_RECORD : "assigned to"
    CATEGORY ||--o{ LOOKUP_MAPPING : "target of"
    CATEGORY ||--o{ REFERENCE_EXAMPLE : "represented by"
    TERMINOLOGY_ENTRY {
        string term
        string contextual_meaning
    }
    CATEGORY {
        string category_id
        string label
    }
    CLASSIFIED_RECORD {
        string record_id
        string description
    }
    LOOKUP_MAPPING {
        string source_identifier
        string category_id
    }
    REFERENCE_EXAMPLE {
        string description
        string category_id
    }
```

Separating structured mappings, reference examples, category definitions, and terminology gives each type of knowledge a clear purpose.

---

## Notable engineering decisions

| Decision | Rationale |
| --- | --- |
| Compare lexical and semantic approaches | Establish a simpler baseline and understand what semantic representations add |
| Retrieve related records instead of relying solely on model knowledge | Give the reasoning process evidence relevant to the classification task |
| Use confidence indicators | Make uncertainty visible rather than conceal it behind a single answer |
| Keep humans in control | Allow domain expertise to resolve ambiguity and correct recommendations |
| Prefer exact matches for established relationships | Avoid unnecessary inference for known classifications |
| Keep classification hierarchies configurable | Accommodate evolving requirements without treating every taxonomy change as a new classification problem |
| Separate dictionaries from classification logic | Manage domain terminology as context rather than embedding every synonym in application code |
| Evaluate a decoupled API architecture | Create a path toward independent frontend and backend development |

---

## Challenges and lessons learned

### Similarity does not establish equivalence

Two descriptions can be close in embedding space yet require distinct classifications. Conversely, short or unfamiliar descriptions may not produce useful matches at all.

**Lesson:** Use semantic retrieval as supporting evidence, then evaluate context and category definitions.

### Ambiguity is a legitimate outcome

Forcing a recommendation can create additional review work and give users false confidence.

**Lesson:** Design for low-confidence and unresolved outcomes from the beginning. A responsible classification system must be able to say that it does not have enough information.

### Model choice is only one part of the system

Prompt design, reference data, terminology, classification rules, and review workflows all influence the usefulness of the result.

**Lesson:** Evaluate the complete classification process rather than treating a model upgrade as a universal solution.

### Not every record deserves an AI call

Where a known relationship is sufficient, generative inference adds complexity without necessarily adding value.

**Lesson:** Separate deterministic and probabilistic problems. Engineering a reliable lookup can be more valuable than engineering another prompt.

### Requirements evolve as users work with the application

Classification structures and workflows needed to change as the underlying requirements became clearer.

**Lesson:** Keep category relationships and configuration maintainable, and involve domain specialists in design and validation.

---

## Architectural modernization

The existing application work used Microsoft Power Platform, alongside AI-assisted classification functionality and structured reference data.

I am evaluating a modernization that separates the user experience from the classification backend, moving toward a web application hosted in Azure with a dedicated API.

### Proposed target architecture

```mermaid
flowchart TD
    USER["Authorized user"] -->|Single sign-on| WEB["Azure-hosted web application"]
    IDP["Microsoft Entra ID"] -.->|Identity| WEB
    WEB -->|Authenticated requests| API["Azure Functions API"]
    API --> CLASSIFIER["Classification orchestration"]
    CLASSIFIER --> LOOKUP["Deterministic lookup"]
    CLASSIFIER --> AI["AI-assisted classification"]
    AI --> MODEL["Embedding and language-model services"]
    LOOKUP --> DATA[("Existing reference and classification data")]
    AI --> DATA
    API --> DATA
    WEB --> REVIEW["Recommendation and review interface"]
```

*Conceptual target architecture only. Component boundaries, authentication flow, data access, and deployment details remain subject to implementation and testing.*

The design objectives are to:

- Move classification operations behind a dedicated API.
- Support a web-based user experience with enterprise single sign-on.
- Retain existing validated classification data and integration points where appropriate.
- Give the frontend and backend more flexibility to evolve independently.
- Evaluate the licensing and operational trade-offs of the existing and proposed architectures.

The implementation would need to validate authorization, API contracts, secret management, monitoring, error recovery, and parity with the existing application before migration.

---

## Implementation status

| Capability | Status |
| --- | --- |
| Traditional term-frequency and bag-of-words approach | Explored in initial experiments |
| Embedding-based semantic matching | Developed and explored |
| LLM-assisted recommendations and prompt refinement | Implemented |
| Confidence indicators and ambiguity handling | Implemented and refined |
| Human review and manual classification | Implemented |
| Exact lookup for established relationships | Implemented for applicable classification paths |
| Data dictionaries and contextual terminology | Developed and refined |
| Classification hierarchy and administration | Implemented and refactored |
| Expanded mapping creation from approved classifications | Designed / planned |
| Azure Functions API and web frontend modernization | Proposed / architecture planning |
| Systematic benchmark suite and calibrated confidence | Future work |

No classification accuracy, time savings, cost savings, or other measured outcomes are claimed here.

---

## Technology and skills demonstrated

**AI and machine learning** — Text representation, term frequency, vector embeddings, semantic similarity, LLM-assisted reasoning, prompt engineering, confidence-aware decision support.

**Enterprise application development** — Microsoft Power Apps, Power Fx, SharePoint-backed data, configuration management, administrative interfaces, and analyst review workflows.

**Data modeling and analysis** — Classification hierarchies, structured reference data, lookup relationships, data dictionaries, and terminology normalization.

**Solution architecture** — Hybrid decision systems, deterministic routing, separation of concerns, iterative refactoring, and enterprise integration.

**Cloud architecture (proposed)** — Azure Functions, Azure-hosted web applications, and Microsoft Entra ID authentication.

**Technology consulting** — Requirements gathering, stakeholder collaboration, technical evaluation, and translating complex requirements into maintainable application behavior.

---

## What's next

Potential next steps include:

- Build a public, reproducible demonstration using synthetic data from an unrelated domain.
- Develop a representative evaluation dataset to compare lexical, semantic, LLM-assisted, and deterministic approaches.
- Measure classification agreement, unresolved cases, latency, and inference cost.
- Evaluate confidence calibration against independently validated outcomes.
- Expand the approved-mapping workflow while defining controls for duplicate, stale, or conflicting mappings.
- Validate the proposed Azure architecture through a controlled proof of concept.

---

## The takeaway

AI is not always the best answer to an AI problem.

The most important work in this project was figuring out where language-model reasoning helps, where traditional software provides a more reliable answer, and where a human should make the decision.

**A useful classification system combines all three.**

## About the author

**Joe Letner**  
Software Developer · Technology Consultant · AI Solutions Builder · Educator

[GitHub](https://github.com/jrletner) · [LinkedIn](https://www.linkedin.com/in/joe-letner-4a37ba99/)
