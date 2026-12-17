# Study-Type Reporting Standards

Select the section matching the manuscript's primary design during Pass 1 and
apply its criteria during Pass 3 (Methodology & Results).

## 1. Quantitative Empirical & Observational Studies (STROBE-aligned)
- **Design & Sampling:** Clear study design (cross-sectional, cohort, case-control,
  survey, quasi-experimental), sampling frame, inclusion/exclusion criteria,
  sample-size justification / power analysis, and response/attrition rates.
- **Variables & Instruments:** Operational definitions, reliability/validity
  metrics (e.g., Cronbach's $\alpha$, CR, AVE, factor loadings) for scales, and
  handling of confounders and missing data.
- **Analysis:** Appropriateness of statistical tests, assumption checks
  (normality, homoscedasticity, multicollinearity), exact $p$-values alongside
  effect sizes and confidence intervals, and correction for multiple testing
  where applicable.
- **Causal discipline:** Cross-sectional or correlational designs must not use
  causal claims.

## 2. Randomized Controlled Trials / Experiments (CONSORT-aligned)
- **Randomization & Blinding:** Sequence generation, allocation concealment,
  blinding of participants/assessors, and baseline equivalence table.
- **Flow & Outcomes:** Participant flow (enrolled, allocated, lost to follow-up,
  analyzed), pre-specified primary vs. secondary outcomes, and
  intention-to-treat (ITT) vs. per-protocol analysis.
- **Registration & Ethics:** Trial registration ID (where standard), IRB/ethics
  approval, informed consent, and adverse events reporting.

## 3. Systematic Reviews & Meta-Analyses (PRISMA-aligned)
- **Protocol & Search:** Clear eligibility criteria (e.g., PICO/SPIDER),
  databases searched with exact search strings and date cutoffs, and protocol
  registration (e.g., PROSPERO/OSF) if applicable.
- **Screening & Extraction:** Dual independent screening/extraction procedures,
  conflict resolution, and a complete PRISMA flow diagram with exclusion reasons
  at full-text stage.
- **Quality & Synthesis:** Risk-of-bias / quality appraisal tool applied to
  included studies; for meta-analyses, heterogeneity ($I^2$, $\tau^2$), model
  choice (random vs. fixed effects), sensitivity analyses, and publication bias
  assessment.

## 4. Qualitative Studies (COREQ / SRQR-aligned)
- **Epistemology & Reflexivity:** Clear qualitative tradition (grounded theory,
  phenomenology, case study, thematic analysis) and researcher reflexivity /
  positionality.
- **Sampling & Data Collection:** Purposive/theoretical sampling rationale,
  saturation/information-power justification, interview/observation guide, and
  recording/transcription procedures.
- **Analysis & Trustworthiness:** Transparent coding process, audit trail,
  credibility/transferability/dependability strategies (e.g., triangulation,
  member checking, negative case analysis), and rich verbatim quotes linked to
  themes.

## 5. Mixed-Methods Studies (GRAMMS-aligned)
- **Justification & Design:** Explicit rationale for mixing methods and design
  type (convergent, explanatory sequential, exploratory sequential).
- **Integration:** Genuine integration of quantitative and qualitative strands
  (e.g., joint displays, meta-inferences), not two disconnected mini-studies
  pasted together.

## 6. Computational, AI/ML & Engineering Studies
- **Problem & Baselines:** Clear problem formulation, strong and fair
  state-of-the-art baselines (not weak or outdated strawmen), and dataset
  provenance/splits.
- **Leakage & Evaluation:** Strict train/validation/test separation (no data
  leakage), task-appropriate metrics, variance across multiple random seeds or
  cross-validation folds, and statistical significance testing where relevant.
- **Ablations & Reproducibility:** Ablation studies isolating each proposed
  component's contribution, hyperparameter/hardware/compute reporting, and
  code/data/checkpoint availability.

## 7. Conceptual, Theoretical & Review Essays
- **Scope & Synthesis:** Clear boundary conditions, explicit conceptual
  contribution (new framework, taxonomy, propositions, or theoretical synthesis)
  rather than a purely descriptive summary.
- **Logical Coherence:** Tight definitions of constructs, clear mechanisms
  linking propositions, engagement with competing perspectives, and falsifiable
  or actionable research agenda.
