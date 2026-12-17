# Internal Consistency & Research Integrity Checklist

Run these checks during Pass 2. Report concrete, verified discrepancies in
`Major Comments` or `Minor Comments`, and clearly label anything that requires
external verification.

## 1. Verifiable Internal Consistency Checks
- **Abstract vs. Body vs. Tables/Figures:**
  - Do sample sizes ($N$), sub-group counts, key metrics, $p$-values, and main
    conclusions in the abstract match the results section and tables?
- **Arithmetic & Table Integrity:**
  - Do sub-group counts sum to the reported total $N$ (or is missing data
    accounted for)?
  - Do percentages sum to ~100% (allowing for rounding) where mutually exclusive?
  - Are units, decimals, headers, footnotes, and statistical significance markers
    (`*`, `**`, `***`) consistent and defined?
- **Objective-to-Conclusion Thread:**
  - Is every research question or hypothesis introduced in Section 1 actually
    tested in Methods/Results and answered in Discussion/Conclusions?
  - Do conclusions stay within the scope of the data (no unsupported causal,
    generalizability, or policy leaps)?
- **In-Text Citations vs. Reference List:**
  - Flag obvious orphan citations (cited in text but missing from References, or
    vice versa) when the full reference list is provided.
  - Flag key empirical/statistical claims presented without any citation.

## 2. Ethics, Transparency & COPE Red Flags
Check for presence and plausibility of standard disclosures (noting when not
applicable to the discipline):
- **Human / Animal Ethics:** IRB/ethics committee approval number, informed
  consent, anonymization/privacy protections.
- **Conflict of Interest & Funding:** Clear declaration of financial/non-financial
  conflicts and funding sources.
- **Data, Code & Materials Availability:** Statement on where data/code can be
  accessed or why access is restricted.
- **AI / Authorship / Reporting Integrity:** Flag internal signs of
  cut-and-paste artifacts, contradictory study descriptions, impossible values
  (e.g., correlation $|r| > 1$, negative variance, impossible $p$-values), or
  selective reporting (e.g., omitting non-significant outcomes promised in
  Methods).

## 3. External Verification Boundary (Do Not Hallucinate)
Unless external search tools were explicitly run and verified:
- **Do NOT** assert that a manuscript contains plagiarism or self-plagiarism;
  instead, recommend in Section 5 that the editorial office run a similarity
  check if phrasing appears abruptly inconsistent.
- **Do NOT** claim a citation is fabricated unless verified; if a reference looks
  malformed, mismatched, or suspicious, flag it as *"needs author verification"*.
- **Do NOT** penalize missing literature published after your knowledge cutoff
  without stating that limitation.
