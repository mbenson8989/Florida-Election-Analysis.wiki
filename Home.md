# Florida 2022 vs 2026 Governor Race: ΔG Method

> ### 📌 [NEW: Resources — the ten highest vote-flip county graphics and the Guarantee Clause graphic →](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Resources)

**Version 1, built Nov 22 2026 9:44 AM CST. DRAFT, held for approval; not published.**

> **2026 figures are certified (Nov 17, 2026).** The Florida Elections Canvassing Commission certified the Nov 3, 2026 general election on Nov 17, 2026. This label follows Morissa Benson's decision, based on the Florida Division of Elections' Election Watch site labeling the county returns "Official Election Results" and news reports of the Nov 17 certification. 2022 figures are DOS official results.
>
> **Race: Governor.** 2022: Charlie Crist (D) vs. Ron DeSantis (R); 2026: David Jolly (D) vs. Byron Donalds (R). Votes are votes for the Democratic governor ticket, not a count of registered Democrats who voted. Registration is the DOS book-closing count of active registered voters by party (Oct 11, 2022; Oct 5, 2026). Ballots cast are the DOS county voter-turnout figures. These pages measure a pattern; they make no claim about intent, fraud or cause.

Method developed by Morissa Benson. It began with the **[Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)** in Nebraska: a small county where Democratic governor votes rose while Democratic registration fell. This wiki applies the same county-by-county arithmetic to all 67 Florida counties using Florida Division of Elections (DOS) numbers only. Florida has party registration, so the baseline is the Democratic share of registered voters; no workaround is needed. The Florida constant is computed from Florida data only; no other state's constant is reused.

## Contents

1. [README](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/README): a plain-language guide for first-time readers
2. [Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit) (Nebraska wiki): where the method began
3. [Floor and Ceiling](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Floor-and-Ceiling): floor and ceiling counties and the Texas-style over-ballot check
4. [Reverse Math](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Reverse-Math): the largest county, then the ten largest, then all 67 counties, solved backward for implied extra votes
5. [Graphs](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Graphs): surplus-form fits, ΔG by county, slope chart, residual bars, over-ballot check
6. [Florida County PDF Information](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Florida-County-PDF-Information): all 67 counties in one downloadable PDF (registration, votes and ballots, 2022 vs 2026)
7. [Locked Florida Formula](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Locked-Florida-Formula): the surplus-form equation S = m × (D/100) + b for 2022 and 2026, a fill-in worksheet and a worked example
8. [Resources](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Resources): shareable vote-flip county graphics and the Guarantee Clause graphic

## Statewide at a glance

| Measure | 2022 (official) | 2026 (certified) | Change |
|---|---|---|---|
| Democratic registration (DOS book closing) | 4,971,444 | 4,146,172 | −825,272 (−16.60%) |
| Total active registration | 14,503,978 | 13,704,495 | −799,483 (−5.51%) |
| Democratic governor votes (Crist 2022, Jolly 2026) | 3,106,313 | 4,030,579 | +924,266 (+29.75%) |
| Republican governor votes (DeSantis 2022, Donalds 2026) | 4,614,210 | 4,135,955 | −478,255 |
| All governor votes | 7,771,399 | 8,271,627 | +500,228 |
| Total ballots cast (DOS county turnout) | 7,796,916 | 8,345,654 | +548,738 (+7.04%) |
| **S** = Dem votes ÷ ballots cast | 39.84% | 48.30% | +8.46 pts |
| **R** = Dem registration share | 34.28% | 30.25% | −4.02 pts |
| **G** = S − R | +5.56 | +18.04 | **ΔG +12.48** |

## Key findings

- **ΔG is positive in all 67 counties**, from +6.10 (Sumter) to +25.81 (Liberty); county median +12.19, mean +12.78.
- **Democratic registration share fell in all 67 counties**, and the Democratic registration **count** fell in 67 of 67 (no non-loss counties).
- **Locked Florida formula (surplus form, FL data only):** 2022: S = -12.80 × (D/100) + 2.31 (R² = 0.017); 2026: S = 24.64 × (D/100) + 4.87 (R² = 0.092). Both are weak fits; see [Locked Florida Formula](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Locked-Florida-Formula).
- **Descriptive ΔG trend (not the locked formula):** across counties, ΔG rises with the registration-share drop: ΔG ≈ 8.48 + 0.820 × drop (R² = 0.515).
- **Ceiling (highest ΔG):** Liberty +25.81, Hendry +25.39, Calhoun +21.42, Hardee +21.12, DeSoto +18.70. **Floor (lowest ΔG):** Sumter +6.10, Charlotte +7.32, Citrus +7.97, Sarasota +8.24, Nassau +8.75.
- **Baseline floor (most Republican registration, lowest 2022 Dem registration share):** Walton 15.78%, Santa Rosa 16.80%, Okaloosa 17.88%, Gilchrist 18.17%, Nassau 19.02%.
- **Solved backward (hypothesis):** the registration-loss residuals add up to **+685,707 implied extra votes** across the 67 loss counties (+705,647 on the pooled statewide numbers). These are the votes a hypothesis of added or switched votes would have to account for, not votes shown to be improper.
- **Over-ballot checks:** counties where Democratic governor votes, Democratic + Republican votes, or all governor votes exceed ballots cast: **2022: 0; 2026: 0.**

## Verification

Every figure for all 67 counties was computed in **two independent passes** from the raw DOS files, with separately written code and different parsers and, where DOS publishes the same numbers twice, different source documents (2022 votes: tab extract vs. county detail report; 2026 votes: tab results file vs. pipe-delimited files; 2022 registration: party-by-county PDF vs. party-by-race PDF; 2026 registration: Excel vs. PDF). Every value was compared as an exact fraction: **2,479 county-figure checks (67 counties × 37 fields) plus 4 fit checks, 0 mismatches.** County sums match all 16 DOS statewide totals checked, and the 2026 county votes match the Election Watch by-county page in all 134 checks. Log: [VERIFY_LOG.txt](https://github.com/mbenson8989/Florida-Election-Analysis/blob/main/VERIFY_LOG.txt).

## Read this before using the numbers

- **A residual is not evidence of altered votes.** Candidate choice, crossover voting by Republicans and NPA voters, turnout differences, and registration-list maintenance all move these numbers. The arithmetic cannot separate them.
- **Total active registration also fell** (−799,483 statewide; lower in 46 of 67 counties) between the two book closings, so registration changes partly reflect voter-list maintenance, not only voters leaving the party.
- **2026 is certified.** 2026 figures follow the Nov 17, 2026 certification (see the note at the top). If DOS later posts corrected returns, the pipeline in the repository rebuilds every number.

## Sources

| Data | Source |
|---|---|
| 2022 governor results by county (official) | DOS results.elections.myflorida.com: ResultsExtract (tab) and DetailRpt (Governor), Nov 8, 2022 General |
| 2026 governor results by county (certified Nov 17, 2026) | DOS Florida Election Watch downloads: 20261103_ElecResultsFL.txt and pipe-delimited Info/Votes files; ContestResultsByCounty/160000 |
| 2022 ballots cast | DOS TurnoutRpt, Nov 8, 2022 General (official) |
| 2026 ballots cast | DOS Florida Election Watch County Reporting Status, "Voter Turnout" |
| 2022 registration by party | DOS book closing Oct 11, 2022: party by county (PDF) and party by county by race (PDF) |
| 2026 registration by party | DOS book closing Oct 5, 2026: party by county (Excel and PDF) |

Full list with URLs, download times and SHA-256 hashes: [MANIFEST.md](https://github.com/mbenson8989/Florida-Election-Analysis/blob/main/MANIFEST.md).

---
**Related:** [README](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/README) · [Floor and Ceiling](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Floor-and-Ceiling) · [Reverse Math](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Reverse-Math) · [Graphs](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Graphs) · [Florida County PDF Information](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Florida-County-PDF-Information) · [Locked Florida Formula](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Locked-Florida-Formula) · [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
