# Locked Florida Formula

> **2026 figures are certified (Nov 17, 2026).** The Florida Elections Canvassing Commission certified the Nov 3, 2026 general election on Nov 17, 2026. This label follows Morissa Benson's decision, based on the Florida Division of Elections' Election Watch site labeling the county returns "Official Election Results" and news reports of the Nov 17 certification. 2022 figures are DOS official results.
>
> **Race: Governor.** 2022: Charlie Crist (D) vs. Ron DeSantis (R); 2026: David Jolly (D) vs. Byron Donalds (R). Votes are votes for the Democratic governor ticket, not a count of registered Democrats who voted. Registration is the DOS book-closing count of active registered voters by party (Oct 11, 2022; Oct 5, 2026). Ballots cast are the DOS county voter-turnout figures. These pages measure a pattern; they make no claim about intent, fraud or cause.

## Florida's equation in final form

### Surplus Equation (Florida, fitted from Florida's own 67 counties)

**2022: S = -12.80 × (D/100) + 2.31**

**2026: S = 24.64 × (D/100) + 4.87**

Where:
- S = Surplus, in percentage points: Democratic governor votes ÷ total ballots cast × 100, minus D
- D = Democratic registration share, as a percent of total active registration (0–100 scale, DOS book closing), not a headcount of registered Democrats
- m = Multiplier coefficient (the first number): how much S changes per 100 points of D, i.e. per one whole unit of D/100
- b = Constant offset (the second number), in percentage points: the S the line gives at D = 0

Each state fits its own multiplier and offset by graphing that state's counties. These are ordinary least squares fits, each of the 67 counties weighted equally, fitted separately for each year (the statewide total row is not part of the fit). No other state's numbers are used.

| Year | Counties | Equation | Multiplier m (SE) | 95% CI for m | p-value for m | Offset b (SE) | R² | Mean absolute residual (pts) | Residual SD (pts) | Largest residual |
|---|---|---|---|---|---|---|---|---|---|---|
| 2022 (official) | 67 | **S = -12.80 × (D/100) + 2.31** | -12.803668 (12.20) | -37.16 to +11.55 | 0.298 | 2.314994 (3.93) | 0.016674 | 8.177086 | 9.61 | Liberty (−28.32) |
| 2026 (certified) | 67 | **S = 24.64 × (D/100) + 4.87** | 24.639168 (9.62) | +5.43 to +43.84 | 0.013 | 4.868901 (2.61) | 0.091735 | 6.082773 | 7.24 | Gadsden (−17.54) |

Exact values (from exact fractions of the raw counts): 2022 m = -12.803667505711288, b = 2.314994117851932, R² = 0.016673871480510; 2026 m = 24.639167852297390, b = 4.868900808682543, R² = 0.091734920977286.

## Is the fit tight enough to lock?

**Plain verdict: no, not as a predictive constant.** The numbers above are Florida's correctly fitted surplus-form values, and they are verified to the decimal, but registration share explains very little of the county-to-county surplus in Florida:

- **R² is 0.017 in 2022 and 0.092 in 2026.** D explains about 2% and 9% of the spread in S.
- **The typical miss is large:** the average county sits 8.18 points (2022) and 6.08 points (2026) off the line; the largest misses are Liberty (−28.32, 2022) and Gadsden (−17.54, 2026).
- **The multiplier is not stable.** In 2022 it is negative and not distinguishable from zero (p = 0.30; 95% CI -37.2 to +11.6). In 2026 it is positive (p = 0.013; 95% CI +5.4 to +43.8). The sign flips between the two years.
- **Compared with the other state wikis:** surplus-form R² was 0.880 / 0.808 in South Carolina and 0.65 / 0.63 in Texas (both use a primary-vote proxy because they have no party registration), 0.304 / 0.681 in Kansas, and 0.15 / 0.04 in North Carolina (2022 / 2026), where the North Carolina page also called the forward fit too weak to be a stable constant. Florida sits at the North Carolina end. The Pennsylvania page publishes no surplus-form fit. Florida's descriptive ΔG-versus-registration-drop relationship (on other pages, not part of this formula) is much tighter, R² 0.5146.

Use the equations to place a county against Florida's own line, not to predict a county's surplus.

## The worksheet (surplus terms)

| Line | Item | 2022 | 2026 |
|---|---|---|---|
| 1 | Democratic governor votes | ______ | ______ |
| 2 | Total ballots cast (DOS county turnout) | ______ | ______ |
| 3 | Democratic share of ballots = line 1 ÷ line 2 × 100 | ______ | ______ |
| 4 | Democratic registered voters (DOS book closing) | ______ | ______ |
| 5 | Total active registered voters, all parties (same report) | ______ | ______ |
| 6 | D = line 4 ÷ line 5 × 100 | ______ | ______ |
| 7 | S (surplus) = line 3 − line 6 | ______ | ______ |
| 8 | Fitted S = m × (line 6 ÷ 100) + b (2022: m -12.80, b 2.31; 2026: m 24.64, b 4.87) | ______ | ______ |
| 9 | Residual = line 7 − line 8 (above the line if positive) | ______ | ______ |

## Worked example: Miami-Dade (largest county by ballots cast)

| Line | Item | 2022 | 2026 |
|---|---|---|---|
| 1 | Democratic governor votes | 312,972 | 415,328 |
| 2 | Total ballots cast | 716,322 | 794,998 |
| 3 | Democratic share of ballots | 43.69 | 52.24 |
| 4 | Democratic registered | 576,406 | 417,773 |
| 5 | Total registered | 1,529,401 | 1,313,264 |
| 6 | D | 37.69 | 31.81 |
| 7 | S | +6.00 | +20.43 |
| 8 | Fitted S | −2.51 | +12.71 |
| 9 | Residual | +8.51 | +7.72 |

Computed at full precision, then rounded for display.

## All 67 counties against the line

Largest to smallest by 2026 ballots cast.

| County | D 2022 | S 2022 | Fitted S 2022 | Residual 2022 | D 2026 | S 2026 | Fitted S 2026 | Residual 2026 |
|---|---|---|---|---|---|---|---|---|
| Miami-Dade | 37.69 | +6.00 | −2.51 | +8.51 | 31.81 | +20.43 | +12.71 | +7.72 |
| Broward | 47.69 | +9.43 | −3.79 | +13.22 | 43.08 | +21.89 | +15.48 | +6.41 |
| Palm Beach | 39.75 | +8.40 | −2.77 | +11.17 | 35.33 | +19.79 | +13.57 | +6.22 |
| Hillsborough | 37.04 | +7.78 | −2.43 | +10.21 | 33.65 | +21.01 | +13.16 | +7.85 |
| Orange | 41.49 | +11.42 | −3.00 | +14.42 | 39.05 | +24.66 | +14.49 | +10.17 |
| Pinellas | 34.17 | +10.48 | −2.06 | +12.54 | 31.49 | +19.70 | +12.63 | +7.07 |
| Duval | 39.92 | +3.63 | −2.80 | +6.42 | 37.78 | +16.58 | +14.18 | +2.40 |
| Lee | 24.83 | +5.86 | −0.86 | +6.72 | 21.64 | +16.77 | +10.20 | +6.57 |
| Brevard | 28.42 | +7.03 | −1.32 | +8.36 | 25.18 | +18.09 | +11.07 | +7.02 |
| Polk | 32.06 | +2.69 | −1.79 | +4.48 | 29.22 | +17.13 | +12.07 | +5.06 |
| Pasco | 27.85 | +5.55 | −1.25 | +6.80 | 25.01 | +17.74 | +11.03 | +6.71 |
| Volusia | 30.46 | +4.77 | −1.58 | +6.36 | 26.65 | +16.06 | +11.44 | +4.62 |
| Sarasota | 28.71 | +9.83 | −1.36 | +11.19 | 24.50 | +18.07 | +10.91 | +7.16 |
| Seminole | 33.53 | +9.81 | −1.98 | +11.79 | 31.66 | +22.03 | +12.67 | +9.36 |
| Manatee | 28.36 | +6.37 | −1.32 | +7.68 | 23.87 | +17.01 | +10.75 | +6.26 |
| Lake | 27.75 | +4.99 | −1.24 | +6.23 | 24.80 | +16.37 | +10.98 | +5.39 |
| Collier | 22.10 | +5.79 | −0.51 | +6.30 | 19.41 | +16.26 | +9.65 | +6.61 |
| Marion | 29.03 | +1.10 | −1.40 | +2.50 | 25.11 | +11.85 | +11.06 | +0.79 |
| St. Johns | 22.75 | +6.81 | −0.60 | +7.41 | 20.19 | +17.17 | +9.84 | +7.32 |
| St. Lucie | 36.70 | +3.35 | −2.38 | +5.74 | 33.06 | +17.33 | +13.02 | +4.32 |
| Osceola | 38.49 | +7.44 | −2.61 | +10.05 | 35.42 | +22.16 | +13.60 | +8.57 |
| Leon | 51.69 | +5.44 | −4.30 | +9.74 | 47.82 | +18.71 | +16.65 | +2.06 |
| Escambia | 32.06 | +2.47 | −1.79 | +4.26 | 28.97 | +15.20 | +12.01 | +3.20 |
| Alachua | 47.72 | +9.25 | −3.79 | +13.04 | 44.62 | +20.93 | +15.86 | +5.06 |
| Charlotte | 23.16 | +5.89 | −0.65 | +6.55 | 19.14 | +13.21 | +9.58 | +3.63 |
| Sumter | 21.27 | +5.18 | −0.41 | +5.59 | 18.19 | +11.28 | +9.35 | +1.93 |
| Clay | 21.34 | +3.22 | −0.42 | +3.64 | 20.23 | +14.17 | +9.85 | +4.32 |
| Hernando | 26.69 | +2.72 | −1.10 | +3.82 | 22.21 | +13.25 | +10.34 | +2.91 |
| Indian River | 25.53 | +6.35 | −0.95 | +7.30 | 22.18 | +16.69 | +10.33 | +6.35 |
| Okaloosa | 17.88 | +5.00 | +0.03 | +4.97 | 16.64 | +14.81 | +8.97 | +5.85 |
| Martin | 23.62 | +6.86 | −0.71 | +7.57 | 20.64 | +16.85 | +9.96 | +6.90 |
| Citrus | 21.52 | +3.62 | −0.44 | +4.06 | 17.24 | +11.59 | +9.12 | +2.47 |
| Santa Rosa | 16.80 | +3.10 | +0.16 | +2.94 | 14.56 | +13.21 | +8.46 | +4.75 |
| Bay | 21.42 | −0.47 | −0.43 | −0.04 | 18.68 | +10.62 | +9.47 | +1.15 |
| Flagler | 27.53 | +5.03 | −1.21 | +6.24 | 23.59 | +14.11 | +10.68 | +3.43 |
| Nassau | 19.02 | +3.89 | −0.12 | +4.01 | 16.81 | +12.64 | +9.01 | +3.63 |
| Highlands | 25.75 | −0.72 | −0.98 | +0.26 | 21.57 | +11.17 | +10.18 | +0.98 |
| Walton | 15.78 | +1.70 | +0.29 | +1.40 | 12.22 | +10.71 | +7.88 | +2.84 |
| Monroe | 30.16 | +8.87 | −1.55 | +10.42 | 26.97 | +18.46 | +11.51 | +6.95 |
| Putnam | 30.26 | −7.02 | −1.56 | −5.46 | 23.52 | +6.57 | +10.66 | −4.10 |
| Columbia | 28.10 | −7.95 | −1.28 | −6.67 | 22.84 | +5.89 | +10.50 | −4.61 |
| Levy | 25.33 | −4.40 | −0.93 | −3.47 | 20.20 | +6.84 | +9.85 | −3.01 |
| Gadsden | 69.74 | −7.87 | −6.61 | −1.25 | 65.06 | +3.36 | +20.90 | −17.54 |
| Suwannee | 26.15 | −9.99 | −1.03 | −8.96 | 19.01 | +3.62 | +9.55 | −5.93 |
| Jackson | 37.66 | −14.21 | −2.51 | −11.71 | 28.46 | +1.72 | +11.88 | −10.16 |
| Wakulla | 30.18 | −4.24 | −1.55 | −2.69 | 24.41 | +9.06 | +10.88 | −1.83 |
| Okeechobee | 26.97 | −7.96 | −1.14 | −6.82 | 20.81 | +9.12 | +10.00 | −0.87 |
| Hendry | 36.52 | −11.78 | −2.36 | −9.42 | 28.99 | +13.61 | +12.01 | +1.60 |
| Baker | 22.39 | −12.22 | −0.55 | −11.67 | 15.72 | +0.87 | +8.74 | −7.87 |
| Bradford | 27.45 | −9.45 | −1.20 | −8.25 | 20.52 | +4.27 | +9.93 | −5.66 |
| DeSoto | 32.62 | −9.41 | −1.86 | −7.54 | 25.66 | +9.30 | +11.19 | −1.89 |
| Washington | 23.92 | −9.87 | −0.75 | −9.12 | 17.29 | +2.39 | +9.13 | −6.74 |
| Gilchrist | 18.17 | −5.27 | −0.01 | −5.26 | 13.05 | +4.95 | +8.08 | −3.14 |
| Madison | 47.58 | −14.92 | −3.78 | −11.14 | 36.77 | +1.25 | +13.93 | −12.68 |
| Jefferson | 45.20 | −6.39 | −3.47 | −2.92 | 38.29 | +4.43 | +14.30 | −9.87 |
| Taylor | 33.32 | −16.63 | −1.95 | −14.68 | 24.05 | −0.23 | +10.80 | −11.02 |
| Gulf | 26.52 | −7.15 | −1.08 | −6.07 | 20.02 | +2.27 | +9.80 | −7.53 |
| Holmes | 19.17 | −11.32 | −0.14 | −11.18 | 12.84 | −0.47 | +8.03 | −8.50 |
| Hardee | 27.87 | −10.78 | −1.25 | −9.53 | 21.57 | +10.34 | +10.18 | +0.16 |
| Dixie | 24.04 | −12.17 | −0.76 | −11.41 | 15.74 | +0.68 | +8.75 | −8.07 |
| Franklin | 37.14 | −11.41 | −2.44 | −8.97 | 27.87 | +3.72 | +11.73 | −8.01 |
| Calhoun | 39.99 | −26.49 | −2.80 | −23.69 | 24.35 | −5.07 | +10.87 | −15.94 |
| Union | 28.50 | −16.59 | −1.33 | −15.25 | 20.26 | −1.39 | +9.86 | −11.25 |
| Hamilton | 42.00 | −16.07 | −3.06 | −13.01 | 32.41 | +1.14 | +12.85 | −11.71 |
| Glades | 27.92 | −9.14 | −1.26 | −7.88 | 20.71 | +7.79 | +9.97 | −2.18 |
| Liberty | 46.05 | −31.90 | −3.58 | −28.32 | 25.02 | −6.08 | +11.03 | −17.12 |
| Lafayette | 22.14 | −12.07 | −0.52 | −11.55 | 13.88 | +1.75 | +8.29 | −6.54 |

## Rules for using this formula

1. **Use Florida's own line.** The starting point is different in every state; compare Florida counties with Florida's equation and range, not another state's.
2. **Read the residual, not the prediction.** With R² this low, the line says where a typical Florida county sits; the residual says how far a county sits from it.
3. **Always pull out the ceiling and floor counties** (see [Floor and Ceiling](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Floor-and-Ceiling)).

![Surplus form 2022](https://raw.githubusercontent.com/mbenson8989/Florida-Election-Analysis/main/charts/FL_Surplus_S_vs_D_2022.png)

![Surplus form 2026](https://raw.githubusercontent.com/mbenson8989/Florida-Election-Analysis/main/charts/FL_Surplus_S_vs_D_2026.png)

*S against D for all 67 counties, with the fitted line for each year. Residual bars for each year are on [Graphs](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Graphs).*

---
**Related:** [Home](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Home) · [README](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/README) · [Floor and Ceiling](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Floor-and-Ceiling) · [Reverse Math](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Reverse-Math) · [Graphs](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Graphs) · [Florida County PDF Information](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Florida-County-PDF-Information) · [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
