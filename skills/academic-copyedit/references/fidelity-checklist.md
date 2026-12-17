# Pre-Output Fidelity Audit Checklist

Run this quick verification silently before presenting each rewritten section.
If any check fails, fix the draft before outputting.

## 1. Quantitative & Statistical Fidelity
- [ ] Every sample size ($N$, $n$), percentage, mean, SD, median, IQR, $p$-value,
      test statistic ($t$, $F$, $\chi^2$, $r$, $\beta$), confidence interval,
      and unit matches the original text **exactly**.
- [ ] No rounded numbers were re-rounded or altered.
- [ ] Every reference to a Table, Figure, Equation, or Appendix (`Table 1`,
      `Fig. 2b`, `\ref{eq:loss}`) matches the original numbering/label.

## 2. Epistemic & Methodological Fidelity
- [ ] **Causality preserved:** Associative/correlational verbs (*associated
      with, correlated with, linked to, predicted*) were **not** upgraded into
      causal verbs (*caused, drove, resulted in, led to*).
- [ ] **Hedging preserved:** Tentative claims (*may, might, suggests, appears
      to, is consistent with*) were **not** turned into definitive claims
      (*proves, confirms, demonstrates*)—nor unnecessarily weakened.
- [ ] **Scope & qualifiers preserved:** Conditions, subgroups, time windows,
      and limitations attached to a claim remain intact.
- [ ] **Zero invention:** No new facts, mechanisms, examples, or citations were
      added.

## 3. Citation & Markup Safety
- [ ] Every in-text citation key from the source is present, unchanged, and
      attached to the same claim (e.g., `\cite{smith2024}`, `[@smith2024]`,
      `(Smith et al., 2024)`, `[12]`).
- [ ] LaTeX macros, math blocks (`$...$`, `\[...\]`, `\begin{equation}`),
      Markdown links/footnotes, and XML/HTML tags are syntactically intact.
- [ ] Direct quotations, equations, and standardized ethics/IRB/funding/COI
      boilerplate were **not** altered.

## 4. Style & Anti-Regression Check
- [ ] Spelling matches the locked English variant (US vs. UK) in the Style
      Ledger.
- [ ] Technical terms locked in the Style Ledger were not swapped for awkward
      synonyms.
- [ ] The rewrite itself did **not** introduce new AI-isms (e.g., em-dash
      sprawl, *"Not only... but also"*, triadic padding, or stacked transitions).
- [ ] Edit intensity matches what the user requested (clean human prose was not
      unnecessarily rewritten).
