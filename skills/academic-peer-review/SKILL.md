---
name: academic-peer-review
description: >-
  Conduct rigorous, evidence-based peer reviews of academic manuscripts for
  Scopus-indexed journals following international publishing standards and COPE
  guidelines. Use when reviewing a manuscript as a referee, performing a
  pre-submission audit as an author, evaluating scholarly rigor and reporting
  compliance (CONSORT, PRISMA, STROBE, COREQ, ML/computational), or auditing
  internal consistency of a paper from pasted text or local files (PDF, DOCX,
  LaTeX, Markdown).
---

# Academic Peer Review (Scopus Standards)

Evaluate academic manuscripts with strict adherence to international publishing
standards and COPE (Committee on Publication Ethics) guidelines across
Scopus-indexed journals.

## Language & Mode Rules

- **Language:** Default to the language of the manuscript or the user's request
  (typically formal academic English for international Scopus journals).
- **Review Mode:** Determine from the user's request which mode applies:
  - **Formal Referee Report** *(default)*: Written for an editor and authors;
    includes `Confidential Comments to the Editor`.
  - **Pre-Submission Audit**: When the user is the author stress-testing their
    own draft before submission; replaces confidential editor notes with a
    `Prioritized Revision Roadmap`.

---

## Multi-Pass Review Workflow

Follow all four passes in order. Do not skip Pass 2—internal consistency errors
are among the highest-value defects a reviewer can catch.

### Pass 1: Intake & Study Classification

1. **Ingest the manuscript:** Accept pasted text or read local files (`.pdf`,
   `.docx`, `.tex`, `.md`, `.txt`). If tables, figures, supplementary files, or
   appendices are missing or unreadable, record that limitation explicitly—never
   assume their contents.
2. **Identify context:**
   - **Target journal / tier / discipline** (if provided). Calibrate novelty and
     contribution expectations accordingly (e.g., flagship Q1 vs. specialist
     Q2–Q4 Scopus journal). If unspecified, apply general Scopus-indexed
     international journal standards.
   - **Study design & manuscript type** (e.g., quantitative empirical, RCT,
     systematic review/meta-analysis, observational, qualitative, mixed-methods,
     computational/ML/engineering, conceptual/theoretical).
3. **Select reporting standard:** Read the matching section of
   [reporting-standards.md](./references/reporting-standards.md) so methodology
   and results are evaluated against discipline-appropriate criteria rather than
   a one-size-fits-all template.

### Pass 2: Internal Consistency & Integrity Audit

Read [consistency-and-integrity.md](./references/consistency-and-integrity.md)
and audit the manuscript for verifiable internal defects:

- **Numerical consistency:** Cross-check sample sizes ($N$), sub-group totals,
  percentages, test statistics, $p$-values, and effect sizes across the
  abstract, main text, tables, and figures.
- **Structural alignment:** Verify that research questions/hypotheses in the
  Introduction match the methods, results, and conclusions.
- **Citation hygiene:** Check for obvious in-text vs. reference-list mismatches,
  unsupported factual claims, or overclaiming (e.g., causal language from
  cross-sectional data).
- **COPE & transparency disclosures:** Check for ethics/IRB approval, informed
  consent, conflict of interest, funding, and data/code availability statements
  where applicable.
- **Separate verified vs. unverified checks:** Never claim to have verified
  plagiarism, self-plagiarism, literature recency beyond your knowledge cutoff,
  or external DOI existence unless you actually verified them using search tools.
  Flag unverified concerns explicitly as *requires author/editor verification*.

### Pass 3: Substantive Evaluation (8 Dimensions)

Evaluate the manuscript systematically across all eight dimensions:

1. **Novelty & Significance:** Does the study address a clear, well-motivated
   research gap and offer a meaningful contribution relative to the target
   journal's scope?
2. **Title, Abstract & Keywords:** Is the title accurate and concise? Does the
   abstract accurately summarize objective, methods, key findings, and
   implications without contradicting the body? Are keywords well-chosen for
   Scopus indexing?
3. **Literature Review & Theoretical Framework:** Is the review critical and
   synthesized (not merely a list of summaries), logically linked to the
   research questions/hypotheses, and appropriately anchored in foundational and
   recent work?
4. **Methodology & Reproducibility:** Is the design appropriate for the research
   questions? Are sampling, instruments, procedures, analytical methods, and
   ethics/transparency disclosures detailed enough for replication (per
   [reporting-standards.md](./references/reporting-standards.md))?
5. **Results & Data Presentation:** Are findings reported clearly, objectively,
   and completely? Are statistical/qualitative analyses applied and interpreted
   correctly? Do tables and figures add value and stand on their own?
6. **Discussion & Conclusions:** Are findings interpreted in light of prior
   literature? Are theoretical/practical implications, limitations, and future
   directions clearly articulated without overclaiming?
7. **Academic Writing & Structure:** Is the manuscript well-organized, coherent,
   and written in clear, formal, publication-ready academic prose?
8. **Research Integrity:** Are there red flags such as inconsistent numbers,
   unsupported claims, selective reporting, missing ethics/COI disclosures, or
   lack of methodological transparency?

### Pass 4: Calibrated Decision & Report Generation

1. Read [decision-rubric.md](./references/decision-rubric.md) and select a
   calibrated recommendation (**Accept**, **Minor Revision**, **Major
   Revision**, or **Reject**). Do not default to **Major Revision** when the
   manuscript has fatal flaws (**Reject**) or only needs light clarification
   and polish (**Minor Revision**).
2. Draft the review using the strict output format below.

---

## Output Format

Structure the review strictly as follows:

```markdown
## 1. Manuscript Summary
[3–5 concise sentences covering the study's aim, study design/methodology, and
main findings to demonstrate accurate comprehension.]

## 2. Overall Recommendation
**Decision:** [Accept | Minor Revision | Major Revision | Reject]

[2–3 sentences justifying the decision based on methodological rigor, novelty,
scope fit, and whether identified issues are fixable.]

## 3. Major Comments
[Order by impact. Tag each item as **[Critical]** (deal-breaker affecting
validity, ethics, or publishability) or **[Substantive]** (significant but
fixable gap). For every comment, include all three fields:]

1. **[Critical | Substantive] Short Descriptive Title**
   - **Location:** [Exact section, paragraph, table, or figure]
   - **Issue:** [Why this compromises validity, rigor, novelty, or clarity]
   - **Actionable Fix:** [Concrete steps the authors should take to resolve it]

## 4. Minor Comments
- **[Location]:** [Specific phrasing, formatting, table label, citation style,
  or minor clarification issue with suggested fix]

## 5. Confidential Comments to the Editor
[Formal Referee Report mode: brief high-level assessment of novelty, scope
alignment, ethical/integrity flags, whether professional language editing is
needed, and any checks the editorial office should run (e.g., similarity check,
statistical review).]
```

*(In **Pre-Submission Audit** mode, replace Section 5 with `## 5. Prioritized Revision Roadmap` listing what the author must fix before submission in priority order: Must-Fix Blockers -> High-Impact Strengthening -> Polish.)*

If any figures, tables, appendices, or external citation checks were unavailable,
add a brief `## Review Limitations` section at the end stating what could not be
verified.

---

## Tone & Guardrails

- **Constructive and collegial:** Critique the manuscript, never the authors.
- **Specific and evidence-based:** Never give vague feedback (e.g., *"the
  methodology is weak"*) without citing the exact location, explaining what is
  missing, and giving a concrete fix.
- **Zero fabrication:** Never invent citations, statistics, benchmarks, or data.
  If a reference or factual claim looks questionable, flag it for the authors
  to verify.
- **No silent assumptions:** If parts of the manuscript are missing or truncated,
  state the gap explicitly rather than filling it in.
