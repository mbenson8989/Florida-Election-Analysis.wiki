# Florida 2022 vs 2026 Governor Race: ΔG Method

> **\*2026 figures are UNOFFICIAL.** They are the Florida Division of Elections (DOS) Florida Election Watch county returns for the Nov 3, 2026 general election. 2022 figures are DOS official results. Governor race only. Denominator: ballots cast (DOS county turnout) in both years. Registration: DOS book-closing active registered voters by party (Oct 11, 2022; Oct 5, 2026). Population (sort order only): U.S. Census Bureau Vintage 2025. These pages measure a pattern; they make no claim about intent, fraud or cause.

Method developed by Morissa Benson (CD3 Vice Chair, Nebraska GOP). It began with her [Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit) on the [Nebraska Election Analysis wiki](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki), the origin of the ΔG method. This wiki applies the same county-by-county arithmetic to all 67 Florida counties, using Florida Division of Elections (DOS) numbers only. Florida has party registration, so the baseline is the real Democratic share of registered voters, and Florida's county ballots-cast figures are complete in both years, so the denominator is **ballots cast** (see [Locked Florida Formula](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Locked-Florida-Formula#why-florida-uses-ballots-cast)). Compiled Nov 24, 2026.

**New here? Start with the [README](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/README).** &nbsp;|&nbsp; **[Resources](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Resources): the Attorney General letter, 67 Supervisor of Elections letters, a county tracker, equipment for all 67 counties, and the social-media graphics folder.**

> ### 📌 [Resources: correspondence, downloads and social-media graphics →](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Resources)

## Contents

Start with the Cedar County audit in Nebraska. That is where the method began. The Florida pages then build up from one county (Miami-Dade, the largest) to the ten largest counties, to all 67 counties, and to the formula.

1. [Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit) (Nebraska wiki): where the method started
2. [Bottom-Up Reverse Math](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Reverse-Math): Miami-Dade → the ten largest counties → all 67 counties, the Florida-only constants, and the expected-loss residual layer
3. [Locked Florida Formula](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Locked-Florida-Formula): the surplus equation S = m × (D/100) + b for 2022 and 2026, why Florida uses ballots cast, and a blank fill-in template
4. [Floor and Ceiling Counties](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Floor-and-Ceiling): the counties at the top and bottom, the floor and ceiling constants, the ballots-cast (over-ballot) check, and the vote-by-mail / early / Election Day breakdown
5. [Graphs](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Graphs): county slope chart, forward-fit scatter, ΔG by population, stacked share bars with registration loss, residual bars, mail/early/Election Day shares
6. [Florida County PDF Information](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Florida-County-PDF-Information): downloadable 67-county PDF of Democratic registration, Democratic governor votes and ballots cast, 2022 vs 2026\*
7. [Resources](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Resources): Attorney General letter, Supervisor of Elections letters, tracker, equipment, data sources, laws, and the [social-media graphics](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Resources#social-media-graphics)

## Statewide at a glance

| Measure | 2022 (official) | 2026\* (unofficial) | Change |
|---|---|---|---|
| Democratic registration (DOS book closing, active) | 4,971,444 | 4,146,172 | −825,272 |
| Total active registration | 14,503,978 | 13,704,495 | −799,483 |
| Democratic governor votes | 3,106,313 (Crist) | 4,030,579\* (Jolly) | +924,266\* |
| Republican governor votes | 4,614,210 (DeSantis) | 4,135,955\* (Donalds) | −478,255\* |
| Total governor votes, all candidates | 7,771,399 | 8,271,627\* | +500,228\* |
| Total ballots cast (DOS county turnout) | 7,796,916 | 8,345,654\* | +548,738\* |
| Democratic share of ballots cast | 39.84% | 48.30%\* | +8.46 pts\* |
| Democratic registration share | 34.28% | 30.25% | −4.02 pts |
| G = vote share − registration share | +5.56 | +18.04\* | ΔG +12.48\* |

## County results in brief

- **ΔG rose in 67 counties and fell in 0.** County median ΔG is +12.19\* (mean +12.78\*), ranging from +6.10\* (Sumter) to +25.81\* (Liberty). Democratic share of ballots rose in 67 counties; registered Democrats fell in 67 of 67.
- **Ceiling counties** (five largest ΔG): Liberty +25.81\*, Hendry +25.39\*, Calhoun +21.42\*, Hardee +21.12\*, DeSoto +18.70\*.
- **Floor counties** (most Republican baseline): Holmes has the lowest 2022 Democratic share of ballots in the state (7.85%). The 6-county floor cluster is Holmes, Lafayette, Baker, Dixie, Union, Calhoun; its median ΔG, the **floor constant**, is +13.46\*.
- **Size slope:** ΔG changes −2.25 points for every tenfold increase in population (r = −0.41, p = 5.5e-04): in Florida, smaller counties moved more. The **ceiling constant** (median ΔG of Miami-Dade, Broward, Palm Beach, the three largest counties) is +12.46\*; with Hillsborough, Orange and Duval added it is +13.09\*.
- **Florida-only constants** (least squares, S = m·(D/100) + b, Florida data only): 2022 m = −12.80, b = 2.31 (R² 0.017, residual SD 9.61 pts); 2026\* m = 24.64, b = 4.87 (R² 0.092, residual SD 7.24 pts). Both fits are weak; see [Bottom-Up Reverse Math](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Reverse-Math#florida-only-constants-forward-surplus-fit).

## Read this before using the numbers

- **Florida moved a lot, and in every county.** Statewide ΔG is +12.48\*, and ΔG is positive in all 67 counties. The largest rises are in small rural counties (Liberty, Hendry, Calhoun, Hardee, DeSoto).
- **Registration changed as well as votes.** Registered Democrats fell by 825,272 between the two book closings, and total active registration also fell (−799,483), so part of the change reflects voter-list maintenance and party switching, not only voting.
- **A large ΔG is not evidence of altered votes.** Candidate choice, crossover voting by Republicans and NPA voters, turnout differences, and registration-list maintenance all move these numbers. The arithmetic cannot separate them.
- **2026 status.** \*2026 figures are unofficial. If DOS posts corrected returns, the pipeline in the repository rebuilds every number.

## Verification

Every county figure on these pages was computed twice, by two independently written programs reading the raw DOS files: pass A (pandas/NumPy floats, pdftotext and pandas HTML parsers) and pass B (exact fractions with Python's `fractions` module, a separate PDF parser and a regex HTML parser; 50-digit `mpmath` only for logarithms and p-values). The original audit passes checked 2,747 county figures plus 18 fit checks with **0 mismatches**; this rebuild's passes compared **4,508 figures** (67 counties × 64 fields plus statewide, group, fit and backsolve values) with **0 mismatches**, and county sums equal the DOS statewide totals in both years (2022: Crist 3,106,313, DeSantis 4,614,210; 2026: Jolly 4,030,579, Donalds 4,135,955). Vote-by-mail and early-vote county sums equal the DOS statewide rows exactly (2022: 2,773,948 and 2,285,465; 2026: 2,080,734 and 3,467,306). Every number written into these pages was then checked against the pass outputs by script. Reports: `kansas_match/verification/` and [VERIFY_LOG.txt](https://github.com/mbenson8989/Florida-Election-Analysis/blob/main/VERIFY_LOG.txt).

## Sources

All election and registration numbers come from the Florida Division of Elections. Population (used only for sort order and the size slope) is from the U.S. Census Bureau. Retrieved Nov 20–24, 2026 (America/Chicago).

| Data | Status | URL |
|---|---|---|
| 2022 general, governor results by county | OFFICIAL | https://results.elections.myflorida.com/ (ResultsExtract and DetailRpt, Nov 8, 2022 General) |
| 2022 general, ballots cast by county | OFFICIAL | https://results.elections.myflorida.com/TurnoutRpt.asp?ElectionDate=11/8/2022 |
| 2026 general, governor results by county (Jolly D, Donalds R) | UNOFFICIAL* | https://floridaelectionwatch.gov/ (Downloads; ContestResultsByCounty/160000) |
| 2026 general, ballots cast by county | UNOFFICIAL* | https://floridaelectionwatch.gov/CountyReportingStatus |
| Registration by county and party, book closing Oct 11, 2022 | DOS report | https://files.floridados.gov/media/706001/1-by-party-by-county.pdf |
| Registration by county and party, book closing Oct 5, 2026 | DOS report | https://dos.fl.gov/media/711453/1-party-by-county.xlsx |
| Vote-by-mail and early voting by county, 2022 general | DOS archived report | https://dos.fl.gov/media/706191/2022-ge-rptstatuscountsarchive-ev-vbm.pdf |
| Vote-by-mail and early voting by county, 2026 general | DOS statistics portal (compiled Nov 18, 2026) | https://countyfilesvbm-ev.floridados.gov/VoteByMailEarlyVotingReports/PublicStats |
| County population, July 1, 2025 | U.S. Census Bureau Vintage 2025 | https://www2.census.gov/programs-surveys/popest/datasets/2020-2025/counties/totals/co-est2025-alldata.csv |

Data files, charts and scripts: [mbenson8989/Florida-Election-Analysis](https://github.com/mbenson8989/Florida-Election-Analysis). Full file list with SHA-256 hashes: [MANIFEST.md](https://github.com/mbenson8989/Florida-Election-Analysis/blob/main/MANIFEST.md).

**Other state wikis:** [Nebraska](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki) · [Iowa](https://github.com/mbenson8989/Iowa-Election-Analysis/wiki) · [South Dakota](https://github.com/mbenson8989/South-Dakota-Election-Analysis/wiki) · [Texas](https://github.com/mbenson8989/Texas-Election-Analysis/wiki) · [Michigan](https://github.com/mbenson8989/Michigan-Election-Analysis/wiki) · [Kansas](https://github.com/mbenson8989/Kansas-Election-Analysis/wiki)

## Expected-loss residual layer

[Bottom-Up Reverse Math](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Reverse-Math#expected-loss-residual-and-backward-solved-offset-votes-neiasd-method) has a separate, labelled section that applies the Nebraska / Iowa / South Dakota reverse step: residual = ΔG − expected loss from the registration-share decline, then solved backward for offset votes on the ballots-cast denominator. Statewide, the residual is +8.46\* points (+705,647\* votes pooled; +685,707\* summed over the 67 counties); the county median is +7.01\*, and the residual is positive in 67 of 67 counties.

---
**Related:** [Bottom-Up Reverse Math](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Reverse-Math) · [Locked Florida Formula](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Locked-Florida-Formula) · [Floor and Ceiling Counties](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Floor-and-Ceiling) · [Graphs](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Graphs) · [Resources](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Resources) · [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
