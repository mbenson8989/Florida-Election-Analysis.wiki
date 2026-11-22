# Florida County PDF Information

> **2026 figures are certified (Nov 17, 2026).** The Florida Elections Canvassing Commission certified the Nov 3, 2026 general election on Nov 17, 2026. This label follows Morissa Benson's decision, based on the Florida Division of Elections' Election Watch site labeling the county returns "Official Election Results" and news reports of the Nov 17 certification. 2022 figures are DOS official results.
>
> **Race: Governor.** 2022: Charlie Crist (D) vs. Ron DeSantis (R); 2026: David Jolly (D) vs. Byron Donalds (R). Votes are votes for the Democratic governor ticket, not a count of registered Democrats who voted. Registration is the DOS book-closing count of active registered voters by party (Oct 11, 2022; Oct 5, 2026). Ballots cast are the DOS county voter-turnout figures. These pages measure a pattern; they make no claim about intent, fraud or cause.

This 4-page PDF covers all 67 Florida counties, 2022 vs 2026, governor race. Same layout as the other state wikis: two tables, statewide totals row at the bottom of each. A CSV with every value at full precision accompanies it.

**[Download the Florida 67-County PDF](https://raw.githubusercontent.com/mbenson8989/Florida-Election-Analysis/main/pdf/Florida_67_County_Democratic_Registration_and_Vote_Change.pdf)** · [CSV](https://raw.githubusercontent.com/mbenson8989/Florida-Election-Analysis/main/data/florida_governor_2022_2026_by_county.csv)

## Sort order

Counties are sorted by **2026 Democratic share of registration** (Democratic active registered voters ÷ all active registered voters, DOS book closing Oct 5, 2026), highest first. Gadsden is first (65.06%); Walton is last (12.22%). The last row of each table is the statewide total.

## Table 1 columns (pages 1–2)

| Column | Meaning |
|---|---|
| County | County name |
| Dem Reg Share 2022 % / 2026 % | Democratic registered ÷ all active registered, DOS book closing Oct 11, 2022 / Oct 5, 2026 |
| Dem Reg 2022 / 2026 | Registered Democrats, same reports |
| Reg Change # / % | 2026 minus 2022, and that change as a percent of 2022 |
| Dem Gov Votes 2022 / 2026 | Votes for the Democratic governor ticket (Crist 2022; Jolly 2026) |
| Vote Change # / % | 2026 minus 2022, and as a percent of 2022 |
| Ballots Cast 2022 / 2026 | Total ballots cast in the county (DOS county turnout) |
| Ballot Change # / % | 2026 minus 2022, and as a percent of 2022 |

## Table 2 columns (pages 3–4)

| Column | Meaning |
|---|---|
| Dem Share of Ballots 2022 % / 2026 % | Democratic governor votes ÷ total ballots cast |
| Change (pts) | 2026 share minus 2022 share, percentage points |
| Dem Reg Share 2022 % / 2026 % | as above, and the point change |
| G 2022 / G 2026 / ΔG | G = Dem share of ballots − Dem registration share; ΔG = G 2026 − G 2022 |
| Total Reg 2022 / 2026 | All active registered voters, all parties |

Percents and point changes are rounded half-up to two decimals from exact values.

## Statewide totals row

| Dem Reg Share 2022 → 2026 | Dem Reg 2022 → 2026 | Reg Change | Dem Gov Votes 2022 → 2026 | Vote Change | Ballots 2022 → 2026 | Ballot Change |
|---|---|---|---|---|---|---|
| 34.28% → 30.25% | 4,971,444 → 4,146,172 | −825,272 (−16.60%) | 3,106,313 → 4,030,579 | +924,266 (+29.75%) | 7,796,916 → 8,345,654 | +548,738 (+7.04%) |

## Verification

Every number in the PDF was re-checked against the Pass 2 values (re-parsed from the raw DOS files with a separate parser) by extracting the text of the PDF and comparing each cell to the independently rounded value; see the PDF check in [VERIFY_LOG.txt](https://github.com/mbenson8989/Florida-Election-Analysis/blob/main/VERIFY_LOG.txt).

## Sources

DOS results.elections.myflorida.com (2022 official), DOS Florida Election Watch and its download files (2026, certified Nov 17, 2026), DOS book-closing registration reports for each general election. Full list: [MANIFEST.md](https://github.com/mbenson8989/Florida-Election-Analysis/blob/main/MANIFEST.md).

---
**Related:** [Home](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Home) · [README](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/README) · [Floor and Ceiling](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Floor-and-Ceiling) · [Reverse Math](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Reverse-Math) · [Graphs](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Graphs) · [Locked Florida Formula](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Locked-Florida-Formula) · [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
