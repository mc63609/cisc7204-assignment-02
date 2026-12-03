# CISC7204 Assignment 02 — Revised Project Proposal (Pair Work)

**From Keeping House to Retiring: Employment-State Composition of U.S. Adults, 1972–2024**

He Xinhua (MC638473) · CHEN JUNYANG (MC636096) — **Pair 12**
CISC7204 *Data Science and Data Visualization* · University of Macau · October 2026

---

## The question

> Between 1972 and 2024, how did the distribution of U.S. adults across self-reported employment states change across General Social Survey (GSS) waves, and does the same change appear within age and sex groups?

The project treats employment status as a **composition** problem: for each wave, what share of adults reported each substantive `wrkstat` category — full time, part time, with a job but temporarily not at work, unemployed and looking, retired, in school, keeping house, other. What matters is the balance among states, not the number of people in any one of them. That distinction is the whole point: a count chart moves with survey sample size, a composition chart does not.

## What is in this repository

| Path | What it is |
|---|---|
| `proposal/CISC7204-Assgn02-Pair12-RevisedProjectProposal.docx` | The submitted revised proposal (5 pages: cover + 4), Pair 12 |
| `proposal/CISC7204-RevisedProjectProposal-Preview.pdf` | PDF preview of the same document |
| `notebook/figures_preliminary.ipynb` | Executed notebook that produces all three figures from the extract |
| `figures/fig1_employment_states.png` | Composition 1972→2024, the keeping-house/retired crossing, and sample size per wave |
| `figures/fig2_small_multiples.png` | Every state on its own scale, with the 2010 unemployment peak marked |
| `figures/fig3_composition_change.png` | Net change 1972→2024, plus the same 100 squares drawn for both end years |
| `data/GSS.xlsx` | The four-column GSS extract used by the notebook (`year`, `id_`, `wrkstat`, `ballot`) |

## Preliminary findings

All figures are **unweighted** and computed from valid responses only. They are evidence that the question has content, not final estimates.

- **75,699 respondents across 35 waves** (1972–2024). Eighteen calendar years have no GSS wave, so a line chart with a continuous year axis would invent data.
- **47 rows carry GSS special codes** (`.d`, `.n`, `.s`). A non-empty cell is not a valid response — `isna()` misses them because they are strings. After dropping them, 75,652 usable responses remain.
- **Keeping house 26.8% → 8.8%; retired 8.9% → 24.1%.** Two states absorb almost the entire net change.
- **Retired overtook keeping house in 1993** (15.1% vs 13.4%) and never fell back — a crossing, not a slow drift.
- **Full-time work barely moved: 46.5% → 44.3%.** The composition of the non-working population changed, not the share of full-time work.
- **Unemployment is the only state that tracks the business cycle:** 7.1% in 2010 and 6.6% in 2021.
- **Counts mislead:** 2006 has n = 4,510 but 2008 has n = 2,023. A raw count chart would show a "collapse" in every state that is purely a sampling artefact — which is why panel C of Figure 1 exists.

## Figures

**Figure 1** — (A) 100% stacked composition across 35 waves; (B) keeping house vs retired, showing the 1993 crossing; (C) respondents per wave, with 2006 highlighted as the sample-size diagnostic.

**Figure 2** — eight small multiples, each state on its own y-axis, because a 2% state is invisible in a composition chart.

**Figure 3** — (A) net change in percentage points (retired +15.2, keeping house −17.9, full time −2.2); (B) the same 100 squares drawn for 1972 and 2024.

## Reproducing it

```bash
pip install pandas numpy matplotlib jupyter
jupyter notebook notebook/figures_preliminary.ipynb
```

The notebook reads `data/GSS.xlsx` with a standard-library xlsx reader, so `openpyxl` is not required. Run it from the repository root; figures are written next to the notebook.

## Data sources

| Role | Source |
|---|---|
| Primary | GSS 1972–2024 cross-sectional cumulative file — NORC, **Release 3a (July 2026)**, 35 waves, U.S. adults 18+ |
| Second dataset | BLS Current Population Survey, Table 2 — employment status of the civilian noninstitutional population 16+, **1984** to date |

The extract in `data/` is a four-column subset of the public GSS file, kept so the figures can be rebuilt without downloading the full release.

## Caveats

These are **unweighted** shares from a subset that lacks `age`, `sex` and the survey weight, so the age/sex split promised in the proposal cannot yet be computed. The figures are explicitly labelled as an exploratory pilot. The project itself adds weighted estimates, age-by-sex facets, and a Dash dashboard with a year slider and state filter.

## Status

Submitted for CISC7204 Assignment 02 (pair work). The proposal is the deliverable; the three figures are the preliminary evidence behind it.
