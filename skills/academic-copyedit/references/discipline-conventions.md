# Discipline & Section Conventions

Academic style is not one-size-fits-all. Use this guide to calibrate voice,
tense, and terminology so copyediting matches real journal norms and avoids
false positives.

---

## 1. Section-by-Section Voice & Tense Norms

| Section | Typical Tense | Voice Guidance | Watch Out For |
| :--- | :--- | :--- | :--- |
| **Abstract** | Past (methods/results); present (conclusions/context) | Tight, high-density prose; active or concise passive both acceptable | Throat-clearing first sentences; vague qualitative claims without key numbers |
| **Introduction** | Present (established knowledge); present perfect (prior research); past/present (this study) | Mostly active; clear logical funnel from gap to contribution | *"In today's rapidly evolving..."* openings; inflated novelty claims |
| **Literature Review** | Past or present perfect for specific studies; present for ongoing consensus | Analytical synthesis rather than *"Author A found X. Author B found Y."* | Stacked transitions (*Furthermore, Moreover*) gluing summaries together |
| **Methods** | Past tense | **Passive voice is often standard and appropriate** (e.g., *"Samples were centrifuged at 3,000 rpm"*), especially in biomedical, chemistry, and engineering journals. Do **not** force awkward first-person active rewrites if the journal/draft uses passive. | Wordy nominalizations (*"an evaluation was performed"*)—simplify to concise passive (*"were evaluated"*) or active (*"we evaluated"*) matching the draft's convention |
| **Results** | Past tense for findings; present tense when referring to tables/figures (*"Table 2 shows..."*) | Objective, restrained, data-forward | Interpreting results prematurely; adding dramatic adjectives (*"remarkably"*, *"strikingly"*) |
| **Discussion** | Past (your findings); present (interpretations, mechanisms, implications) | Measured, analytical, explicitly hedged where needed | Overclaiming causality; repetitive paragraph wrap-ups; padding limitations |
| **Conclusion** | Present / past | Crisp takeaway grounded strictly in the reported evidence | Introducing new claims or repeating the abstract verbatim |

---

## 2. Discipline Calibration

- **Biomedical, Clinical & Life Sciences:** Concise, unambiguous, standardized
  terminology (IMRaD). Passive voice in Methods is normal. Keep exact clinical
  and statistical phrasing intact (e.g., *hazard ratio*, *adjusted odds ratio*,
  *statistically significant*).
- **Computer Science, AI/ML & Engineering:** Direct, active first-person plural
  (*"We propose..."*, *"We evaluate..."*) is standard in top venues (NeurIPS,
  ICML, ACL, IEEE, ACM). Avoid marketing hype (*"revolutionary"*, *"state-of-the-art"*
  unless benchmarked). Preserve mathematical notation and algorithm names verbatim.
- **Economics & Quantitative Social Sciences:** Precise causal vs. associative
  language (*"correlates with"* vs. *"identifies the causal effect of"*).
  Active *"we"* is common in empirical economics. Preserve econometric terms
  (*endogeneity*, *instrumental variable*, *robustness check*).
- **Qualitative Social Sciences & Humanities:** Richer analytical prose and
  longer periodic sentences are acceptable when purposeful; avoid stripping
  deliberate rhetorical rhythm down to robotic telegraphic sentences. Respect
  disciplinary vocabulary and first-person reflexivity where used.

---

## 3. False-Positive Allowlist (Do Not Flag When Technical)

Do **not** flag or replace words from the cliché list when they carry precise
disciplinary meaning:

| Term | Valid Technical Use (Keep Intact) | Cliché Use (Rewrite) |
| :--- | :--- | :--- |
| **robust** | *robust regression, robust standard errors, robust optimization* | *a robust discussion of the literature* |
| **landscape** | *fitness landscape, energy landscape, chromatin landscape, threat landscape* (security) | *the evolving landscape of education* |
| **framework** | *theoretical framework, PyTorch framework, regulatory framework* | *a holistic framework for thinking about...* |
| **leverage** | *financial leverage, leverage point* (regression diagnostics) | *we leverage these insights to foster...* |
| **holistic** | *holistic scoring* (assessment), *holistic care* (nursing/medicine) | *a holistic overview of the field* |
| **nuanced** | *nuanced distinction* (only if immediately explained) | *offers a nuanced perspective* (vague filler) |
| **critical** | *critical temperature, critical mass, critical care, critical theory* | *plays a critical role in...* |
| **significant** | *statistically significant ($p < 0.05$)* | *a significant number of studies* (prefer *several* or *many* to avoid statistical ambiguity) |
