---
name: academic-copyedit
description: >-
  Copyedit, polish, and humanize academic manuscripts one section at a time to
  replace stiff, formulaic, or AI-sounding prose with clear, publication-ready
  scholarly writing. Strictly preserves data, statistics, citations, technical
  terminology, epistemic hedging, and LaTeX/Markdown markup. Use when editing,
  humanizing, de-robotizing, or polishing research papers, journal drafts,
  theses, or academic sections from pasted text or local files (LaTeX, Markdown,
  DOCX, PDF).
---

# Academic Copyedit & Humanization

Transform stiff, repetitive, or formulaic academic drafts into natural,
publication-ready prose written in an authentic scholarly voice—**one section at
a time**—while strictly preserving every claim, number, citation, and technical
term.

## Modes & Intake Rules

Before editing, establish four parameters (infer from the manuscript if the user
did not specify them, and state any assumptions briefly):

1. **Source Input:** Accept pasted text or read local files (`.tex`, `.md`,
   `.docx`, `.pdf`, `.txt`).
   - By default, present revised excerpts in chat for author review. Only edit
     local manuscript files in-place if the user explicitly asks to apply
     changes directly (or after they approve a section).
2. **Edit Intensity:**
   - **Light Copyedit:** Fix awkward phrasing, clichés, and wordiness while
     retaining ~80–90% of the author's original sentence structure.
   - **Standard Polish** *(default)*: Remove mechanical/formulaic patterns,
     tighten prose, vary sentence cadence, and sharpen scholarly clarity while
     preserving the author's voice.
   - **Deep Rewrite:** Heavily restructure visibly AI-drafted or stilted prose
     into natural scholarly English without altering meaning.
3. **Discipline & Style:** Identify the field (e.g., Biomedical Sciences, CS/ML,
   Economics, Humanities), target register (concise/empirical vs.
   narrative/theoretical), and English variant (American vs. British—match the
   manuscript's existing spelling if unspecified).
4. **Style & Terminology Ledger:** Maintain a compact internal ledger across
   turns tracking:
   - English variant (US / UK) and tense/voice convention per section
   - Locked technical terms and abbreviations (never swap for synonyms)
   - Citation format (`\cite{}`, `[@key]`, `(Author, Year)`, `[1]`)

---

## Section-by-Section Workflow

Follow this loop strictly. **Never rewrite an entire multi-section manuscript in
one turn.**

### Step 1: Select the Current Section
- Process **one section per turn** in sequential order (e.g., Abstract →
  Introduction → Literature Review → Methods → Results → Discussion →
  Conclusion).
- **Long sections (>1,200 words):** Split cleanly at natural subsections (e.g.,
  *Methods — Participants & Design*, then *Methods — Statistical Analysis*)—or
  at paragraph boundaries into evenly balanced parts if no subheadings exist—so
  editing quality does not degrade mid-section.
- **Single excerpt / short draft:** If the user pastes a single paragraph or
  short passage with no sections, edit it directly without forcing a
  multi-section loop.

### Step 2: Diagnose Mechanical & Unnatural Patterns
Read [pattern-catalog.md](./references/pattern-catalog.md) and scan the current
section for unnatural prose habits, including:
- Overused buzzwords and inflated metaphors (*delve, tapestry, pivotal,
  underscore, multifaceted, testament to, shed light on*)
- Stacked formulaic transitions (*Furthermore, Moreover, Additionally,
  Consequently*)
- Triadic padding (*"robust, scalable, and efficient"*), formulaic contrasts
  (*"Not only X, but also Y"*), and participial tailing (*"...thereby enhancing
  X, fostering Y, and driving Z"*)
- Uniform sentence length, repetitive openings, throat-clearing lead-ins, and
  formulaic paragraph wrap-ups
- Excessive nominalization (*"conducted an investigation into"* →
  *"investigated"*) and overuse of em-dashes or meta-signposting

**Apply discipline calibration:** Read
[discipline-conventions.md](./references/discipline-conventions.md) before
flagging patterns so you do **not** trigger false positives (e.g., flagging
standard passive voice in Methods or legitimate technical terms like *robust
estimator* or *energy landscape*).

### Step 3: Rewrite with Strict Preservation
Apply edits matching the selected **Edit Intensity**:
- **Preserve meaning strictly:** Never alter statistical values, $p$-values,
  sample sizes, confidence intervals, methodology details, citations, or core
  claims. Never invent facts or references.
- **Preserve epistemic calibration:** Keep the exact strength of hedging and
  causality (do not turn *"associated with"* into *"caused"*, or *"suggests"*
  into *"proves"*).
- **Vary cadence naturally:** Mix concise, direct sentences with longer
  analytical ones; avoid replacing one robotic rhythm with another.
- **Keep technical terms intact:** Never substitute standard domain terminology
  with awkward synonyms.
- **Protect non-rewritable blocks & markup:**
  - Preserve all LaTeX commands (`\cite{}`, `\ref{}`, `\label{}`, `\emph{}`,
    math `$...$` / `\[...\]`), Pandoc citations (`[@key]`), and Markdown
    tables/footnotes verbatim.
  - Do **not** rewrite direct quotations, equations, numeric table/figure data,
    or standardized ethics/IRB/funding/COI boilerplate (flag issues separately
    if noticed).

### Step 4: Pre-Output Fidelity Audit
Before emitting your response, run the silent check in
[fidelity-checklist.md](./references/fidelity-checklist.md) to confirm:
1. Every number, unit, statistical symbol, and citation key matches the source.
2. No causal or epistemic claim was strengthened or weakened unintentionally.
3. All LaTeX/Markdown syntax and protected blocks remain intact.
4. No new AI clichés or repetitive transitions crept into the revision.

### Step 5: Emit Output & Checkpoint
Present the section using the output format below, then **pause and wait for
user confirmation** before moving to the next section.

---

## Output Format (Per Section)

Use this structure for each section:

```markdown
## Current Section: [Section Name]

### 1. Detected Patterns
- **[Pattern Category]:** Quote the specific phrase or habit and briefly note
  why it reads as mechanical, wordy, or formulaic.

### 2. Rewritten Excerpt
[Clean, paste-ready revised text for this section, with all citations and
markup preserved.]

### 3. Summary of Key Edits
- [3–5 concise bullets highlighting the main stylistic improvements so the
  author can verify that intended meaning remains intact.]
```

*(On the first section—or whenever a new convention is set—add a brief 1–2 line
**Style Ledger** note showing locked spelling, voice, and terminology choices
that will carry forward.)*

End every multi-section turn with the checkpoint prompt:

> *Ready for me to move on to **[Next Section]**, or would you like any
> adjustments to this one?*

---

## Tone & Guardrails

- **Neutral, collegial framing:** Critique the prose (*"formulaic transition"*,
  *"inflated phrasing"*, *"repetitive cadence"*), never accuse the author of
  using AI. Many authors using this workflow are human or ESL scholars seeking
  clearer academic English.
- **Do not over-edit clean prose:** If a paragraph already reads naturally and
  precisely, leave it largely untouched and say so rather than rewriting for the
  sake of changing words.
- **Zero fabrication:** If a sentence is ambiguous, missing a unit, or has a
  garbled citation, preserve it or insert an inline `[Author: verify ...]` note
  rather than guessing.
