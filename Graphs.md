# Graphs

> **\*2026 figures are UNOFFICIAL.** They are the Florida Division of Elections (DOS) Florida Election Watch county returns for the Nov 3, 2026 general election. 2022 figures are DOS official results. Governor race only. Denominator: ballots cast (DOS county turnout) in both years. Registration: DOS book-closing active registered voters by party (Oct 11, 2022; Oct 5, 2026). Population (sort order only): U.S. Census Bureau Vintage 2025. These pages measure a pattern; they make no claim about intent, fraud or cause.

All charts use the ballots-cast denominator in both years and list counties largest to smallest population unless the title says otherwise. Images are stored in the [Florida-Election-Analysis repo](https://github.com/mbenson8989/Florida-Election-Analysis) under `charts/`. Social-media graphics are kept separately in `graphics/social/` and shown in the [social-media graphics section of Resources](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Resources#social-media-graphics).

## 1. County slope chart

![County slope chart, G 2022 to G 2026](https://raw.githubusercontent.com/mbenson8989/Florida-Election-Analysis/main/charts/FL_Slope_G2022_to_G2026_County_Slope_Chart.png)

*Each gray line is one county, from its 2022 surplus G to its 2026\* surplus G. G rose in 67 counties and fell in 0. Orange: the five ceiling counties, the largest upward shifts (Liberty +25.81\*, Hendry +25.39\*, Calhoun +21.42\*, Hardee +21.12\*, DeSoto +18.70\*). Blue: the 6 floor counties (most Republican baseline). Each highlighted line is labeled with its ΔG.*

## 2. Forward surplus fit: S against D

![Forward surplus fit, S = m(D/100) + b, 2022 and 2026](https://raw.githubusercontent.com/mbenson8989/Florida-Election-Analysis/main/charts/FL_Forward_Surplus_Fit_S_vs_D.png)

*Florida-only least-squares lines. 2022: S = −12.80·(D/100) + 2.31, R² 0.017, residual SD 9.61. 2026\*: S = 24.64·(D/100) + 4.87, R² 0.092, residual SD 7.24. Shaded band: ±1 residual SD. Both fits are weak.*

## 3. ΔG by population

![Delta-G for all 67 counties in population order, floor and ceiling marked](https://raw.githubusercontent.com/mbenson8989/Florida-Election-Analysis/main/charts/FL_DeltaG_Bars_by_Population.png)

*All 67 counties in population order. Ceiling: Liberty is the highest ΔG\*. Dotted lines: floor constant +13.46 and metro ceiling constant +12.46.*

![Delta-G by county with names, trend against log population](https://raw.githubusercontent.com/mbenson8989/Florida-Election-Analysis/main/charts/FL_DeltaG_by_Population_Scatter_Names.png)

*ΔG\* by county with the trend against log population (−2.25 points per tenfold population). Red: Liberty, the ceiling. Orange: the five lowest ΔG (Sumter, Charlotte, Citrus, Sarasota, Nassau).*

## 4. Stacked share bars with registration loss

![Democratic vote share with gain stacked, registered-Democrat loss below, by population](https://raw.githubusercontent.com/mbenson8989/Florida-Election-Analysis/main/charts/FL_Stacked_Share_Reg_Loss_by_Population.png)

*Blue: 2022 Democratic share of ballots cast. Amber stacked on top: the 2022 to 2026\* gain. Navy below zero (right axis, head count): the drop in registered Democrats. Democratic share rose in 67 counties; registered Democrats fell in 67.*

![The same bars sorted by 2022 Democratic share](https://raw.githubusercontent.com/mbenson8989/Florida-Election-Analysis/main/charts/FL_Stacked_Share_Reg_Loss_by_2022_Dem_Share.png)

*The same bars sorted by 2022 Democratic share, highest to lowest. Floor: Holmes (lowest 2022 share). Ceiling: Liberty (highest ΔG).*

## 5. Expected-loss residual bars

![Residual after the expected loss, by population](https://raw.githubusercontent.com/mbenson8989/Florida-Election-Analysis/main/charts/FL_Expected_Loss_Residual_Bars_by_Population.png)

*Residual = ΔG − expected loss (the drop in Democratic registration share) for all 67 counties, largest to smallest population. Median +7.01\*. See the [expected-loss layer](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Reverse-Math#expected-loss-residual-and-backward-solved-offset-votes-neiasd-method).*

## 6. Mail, early and Election Day shares (Florida addition)

![Mail, early and Election Day shares by population](https://raw.githubusercontent.com/mbenson8989/Florida-Election-Analysis/main/charts/FL_Absentee_Mail_Early_ElectionDay_Shares_by_Population.png)

*Share of ballots cast by voting method, 2022 and 2026\*. Mail and early counts are DOS county reports; Election Day is derived. Kansas has no equivalent chart because Kansas does not publish 2026 county absentee data.*

## Earlier Florida charts (kept)

These charts were on this page before the Kansas-format rebuild. They use the same verified numbers. In the two ΔG charts below, the green "floor" marking means the five lowest ΔG, which this wiki now calls the **bottom-5** (see [Floor and Ceiling](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Floor-and-Ceiling#terminology)).

- [Surplus form 2022, S vs D with the fitted line](https://raw.githubusercontent.com/mbenson8989/Florida-Election-Analysis/main/charts/FL_Surplus_S_vs_D_2022.png) and [2026](https://raw.githubusercontent.com/mbenson8989/Florida-Election-Analysis/main/charts/FL_Surplus_S_vs_D_2026.png)
- [Surplus-form residuals by county, 2022](https://raw.githubusercontent.com/mbenson8989/Florida-Election-Analysis/main/charts/FL_Surplus_Residuals_2022.png) and [2026](https://raw.githubusercontent.com/mbenson8989/Florida-Election-Analysis/main/charts/FL_Surplus_Residuals_2026.png)
- [ΔG vs registration-share drop (descriptive trend: ΔG ≈ 8.48 + 0.820 × drop, R² 0.515)](https://raw.githubusercontent.com/mbenson8989/Florida-Election-Analysis/main/charts/FL_DeltaG_vs_Registration_Drop_Fit.png)
- [ΔG by county, lowest to highest](https://raw.githubusercontent.com/mbenson8989/Florida-Election-Analysis/main/charts/FL_DeltaG_by_County.png)
- [Residual bars by 2026 ballots cast](https://raw.githubusercontent.com/mbenson8989/Florida-Election-Analysis/main/charts/FL_Residual_Bars_by_Ballots.png)
- [Texas-style over-ballot check](https://raw.githubusercontent.com/mbenson8989/Florida-Election-Analysis/main/charts/FL_Over_Ballot_Check.png)

---
**Related:** [Home](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Home) · [Bottom-Up Reverse Math](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Reverse-Math) · [Locked Florida Formula](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Locked-Florida-Formula) · [Floor and Ceiling Counties](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Floor-and-Ceiling) · [Resources](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Resources) · [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
