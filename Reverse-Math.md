# Bottom-Up Reverse Math

> **\*2026 figures are UNOFFICIAL.** They are the Florida Division of Elections (DOS) Florida Election Watch county returns for the Nov 3, 2026 general election. 2022 figures are DOS official results. Governor race only. Denominator: ballots cast (DOS county turnout) in both years. Registration: DOS book-closing active registered voters by party (Oct 11, 2022; Oct 5, 2026). Population (sort order only): U.S. Census Bureau Vintage 2025. These pages measure a pattern; they make no claim about intent, fraud or cause.

The same arithmetic at three levels, from one county up to the whole state, then the Florida-only constants fitted across all 67 counties. Denominator: ballots cast, both years. The method comes from the [Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit) in Nebraska.

## Step 1: Miami-Dade County (the largest county)

| Step | Value |
|---|---|
| Democratic share of ballots cast | 43.69% (2022: 312,972 of 716,322) → 52.24%\* (2026: 415,328 of 794,998\*): **+8.55 points\*** |
| Democratic registration share | 37.69% (576,406 of 1,529,401) → 31.81% (417,773 of 1,313,264): **−5.88 points** |
| G 2022 = vote share − registration share | 43.69 − 37.69 = **+6.00** |
| G 2026\* | 52.24 − 31.81 = **+20.43\*** |
| ΔG = G 2026 − G 2022 | **+14.43 points\*** (state median +12.19) |
| Registered Democrats | 576,406 → 417,773 (−158,633): Miami-Dade is a **loss county** (see the expected-loss layer below) |

## Step 2: the ten largest counties

Largest to smallest population.

| County | Population | Dem reg 2022 → 2026 | Dem gov votes 2022 → 2026\* | Ballots cast 2022 → 2026\* | G 2022 | G 2026\* | ΔG\* |
|---|---|---|---|---|---|---|---|
| Miami-Dade | 2,802,029 | 576,406 → 417,773 | 312,972 → 415,328 | 716,322 → 794,998 | +6.00 | +20.43 | +14.43 |
| Broward | 2,013,317 | 597,454 → 475,393 | 343,286 → 433,259 | 600,976 → 666,848 | +9.43 | +21.89 | +12.46 |
| Palm Beach | 1,575,726 | 398,918 → 314,235 | 262,655 → 318,232 | 545,550 → 577,333 | +8.40 | +19.79 | +11.40 |
| Hillsborough | 1,574,115 | 342,601 → 277,164 | 217,349 → 284,513 | 484,916 → 520,523 | +7.78 | +21.01 | +13.23 |
| Orange | 1,528,002 | 361,100 → 320,375 | 216,221 → 302,303 | 408,617 → 474,541 | +11.42 | +24.66 | +13.23 |
| Duval | 1,062,963 | 261,803 → 247,559 | 143,837 → 196,311 | 330,303 → 361,095 | +3.63 | +16.58 | +12.96 |
| Pinellas | 948,563 | 237,734 → 193,296 | 189,563 → 208,295 | 424,549 → 406,905 | +10.48 | +19.70 | +9.21 |
| Lee | 875,607 | 128,652 → 109,202 | 84,739 → 117,626 | 276,081 → 306,271 | +5.86 | +16.77 | +10.91 |
| Polk | 874,790 | 148,736 → 134,366 | 80,172 → 120,458 | 230,726 → 259,903 | +2.69 | +17.13 | +14.45 |
| Pasco | 674,516 | 114,747 → 101,948 | 75,342 → 103,404 | 225,549 → 241,921 | +5.55 | +17.74 | +12.19 |

None of the ten largest counties is among the five ceiling counties. The ten largest counties' median ΔG (+12.71\*) is above the state median (+12.19\*); across all 67 counties ΔG falls with county size (the size slope below).

## Step 3: all 67 counties

| Group | Counties | Dem share of ballots | Dem registration share | Vote-share change\* | Reg-share change | Pooled ΔG\* | County median ΔG\* (range) |
|---|---|---|---|---|---|---|---|
| Ten largest counties | 10 | 45.39% → 54.22%\* | 38.05% → 34.13% | +8.83 | −3.92 | +12.75 | +12.71 (+9.21 to +14.45) |
| Other counties | 57 | 33.21% → 40.98%\* | 29.19% → 25.44% | +7.77 | −3.76 | +11.53 | +11.68 (+6.10 to +25.81) |
| All Florida counties | 67 | 39.84% → 48.30%\* | 34.28% → 30.25% | +8.46 | −4.02 | +12.48 | +12.19 (+6.10 to +25.81) |

- ΔG rose in 67 of 67 counties and fell in 0. County-level SD of ΔG: 3.73 points.
- **Size slope:** ΔG = 24.21 − 2.25 × log10(population). That is −2.25 points per tenfold population (r = −0.41, R² = 0.169, p = 5.5e-04). Smaller Florida counties moved more toward the Democratic candidate than large ones (the opposite of Kansas), but county size explains under a fifth of the spread.

## Florida-only constants (forward surplus fit)

Florida's own constants are fitted from Florida data only; no other state's constant is reused. For each county, S = G (Democratic share of ballots − Democratic registration share, in points) and D = Democratic registration share (%). Ordinary least squares across the 67 counties fits **S = m × (D/100) + b**.

| Fit | n | m (multiplier) | b (offset, pts) | R² | Residual SD (pts) | Counties within ±2 / ±5 pts of the line |
|---|---|---|---|---|---|---|
| 2022 (official) | 67 | −12.80 (95% CI −37.16 to 11.55) | 2.31 (−5.53 to 10.16) | 0.017 | 9.61 | 4 / 16 |
| 2026\* (unofficial) | 67 | 24.64 (5.43 to 43.84) | 4.87 (−0.34 to 10.08) | 0.092 | 7.24 | 9 / 27 |
| Pooled, both years | 134 | −12.82 (−31.53 to 5.89) | 8.37 (2.80 to 13.95) | 0.014 | 10.70 | 25 / 52 |

**How to read it.** A county with D = 30% registered Democrats is expected to have S = m × 0.30 + b: in 2022 about −1.53 points, in 2026\* about 12.26 points. In 2022 the line slopes slightly down (not distinguishable from zero, p = 0.30); in 2026 it slopes up (p = 0.013).

**Tightness.** The residual SD (the typical distance of a county from the fitted line) narrowed from 9.61 points in 2022 to 7.24 in 2026\*, and R² rose from 0.017 to 0.092. Both are weak: registration share explains about 2% and 9% of the county-to-county spread in surplus. These are Florida's correctly fitted values, verified to the decimal, but they are **not tight enough to lock** as predictive constants (see [Locked Florida Formula](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Locked-Florida-Formula#is-the-fit-tight-enough-to-lock)).

### Compared with other states

Neighbor values are the published fits on the [Kansas wiki's Reverse Math page](https://github.com/mbenson8989/Kansas-Election-Analysis/wiki/Reverse-Math#compared-with-neighboring-states) (recomputed there from each state's saved county files), shown as m / b. "Ballots" divides by ballots cast, as Florida does; "governor votes" divides by all governor votes, as Kansas does. Florida is shown on both bases.

| State | 2022, governor votes | 2026, governor votes | 2022, ballots | 2026, ballots |
|---|---|---|---|---|
| Nebraska (93) | -11.32 / 3.12 | 29.85 / 3.26 | -13.08 / 3.02 | 27.25 / 3.19 |
| Iowa (99) | 21.98 / -0.91 | 34.20 / 16.44 | 21.26 / -0.95 | 33.49 / 16.14 |
| South Dakota (66) | -5.28 / 4.63 | 5.13 / 6.98 | -6.75 / 4.61 | 3.70 / 6.88 |
| Kansas (105) | 40.16 / 11.10 | 67.60 / 6.30 | not computed | not computed |
| **Florida (67)** | **−12.43 / 2.29** | **25.47 / 5.01\*** | **−12.80 / 2.31** | **24.64 / 4.87\*** |

**Florida sits inside the neighbor band in both years on the ballots basis.** The 2022 ballots band for m is −13.08 to 21.26 and Florida's −12.80 is near its bottom, close to Nebraska; the 2026 band is 3.70 to 33.49 and Florida's 24.64 is inside it. Florida's fits are much looser than Kansas's (R² 0.017 / 0.092 against 0.304 / 0.681). Registration definitions differ by state (Florida's is active registration at book closing), and several states' 2026 figures are unofficial, so the comparison is descriptive.

## What the arithmetic cannot tell you

- **Registered Democrats are not the only people who vote for Democrats.** Voters not registered as Democrats (Republicans, NPA and minor parties) were 65.72% of active registrants in 2022 and 69.75% in 2026, and crossover voting by any of them moves the Democratic share.
- **Registration changed a great deal.** Registered Democrats fell 825,272 (−16.60%) between book closings while total active registration fell 799,483. List maintenance (inactive voters dropped from the active rolls) and party switching both reduce D without any change in how people vote.
- **Candidates changed.** 2022 was Crist vs DeSantis; 2026 was Jolly vs Donalds, with six minor candidates. Candidate choice alone can move every county.

## All 67 counties

Largest to smallest population. G = 100 × Dem governor votes ÷ ballots cast − 100 × Dem registered ÷ total active registered.

**Part A: 2022 (official).** Votes, registration and G.

| County | Population | Dem gov votes 2022 | Ballots cast 2022 | Dem reg 2022 | Total reg 2022 | G 2022 |
|---|---|---|---|---|---|---|
| Miami-Dade | 2,802,029 | 312,972 | 716,322 | 576,406 | 1,529,401 | +6.00 |
| Broward | 2,013,317 | 343,286 | 600,976 | 597,454 | 1,252,774 | +9.43 |
| Palm Beach | 1,575,726 | 262,655 | 545,550 | 398,918 | 1,003,667 | +8.40 |
| Hillsborough | 1,574,115 | 217,349 | 484,916 | 342,601 | 924,891 | +7.78 |
| Orange | 1,528,002 | 216,221 | 408,617 | 361,100 | 870,296 | +11.42 |
| Duval | 1,062,963 | 143,837 | 330,303 | 261,803 | 655,820 | +3.63 |
| Pinellas | 948,563 | 189,563 | 424,549 | 237,734 | 695,798 | +10.48 |
| Lee | 875,607 | 84,739 | 276,081 | 128,652 | 518,031 | +5.86 |
| Polk | 874,790 | 80,172 | 230,726 | 148,736 | 463,894 | +2.69 |
| Pasco | 674,516 | 75,342 | 225,549 | 114,747 | 411,946 | +5.55 |
| Brevard | 663,982 | 95,131 | 268,335 | 130,832 | 460,371 | +7.03 |
| Volusia | 606,573 | 79,965 | 226,962 | 125,612 | 412,402 | +4.77 |
| Seminole | 491,884 | 79,664 | 183,816 | 114,519 | 341,548 | +9.81 |
| Osceola | 481,718 | 47,387 | 103,173 | 98,107 | 254,867 | +7.44 |
| Sarasota | 479,958 | 84,614 | 219,514 | 101,504 | 353,493 | +9.83 |
| Manatee | 468,200 | 59,801 | 172,183 | 79,588 | 280,604 | +6.37 |
| Lake | 456,068 | 52,579 | 160,572 | 76,646 | 276,189 | +4.99 |
| Marion | 442,660 | 47,129 | 156,427 | 78,682 | 271,032 | +1.10 |
| Collier | 417,131 | 45,815 | 164,265 | 56,104 | 253,830 | +5.79 |
| St. Lucie | 402,449 | 49,009 | 122,361 | 87,579 | 238,645 | +3.35 |
| St. Johns | 346,328 | 42,873 | 145,011 | 50,915 | 223,775 | +6.81 |
| Escambia | 333,834 | 40,076 | 116,090 | 71,835 | 224,099 | +2.47 |
| Leon | 299,048 | 67,535 | 118,216 | 105,576 | 204,259 | +5.44 |
| Alachua | 290,028 | 54,796 | 96,195 | 86,379 | 181,018 | +9.25 |
| Clay | 239,593 | 22,187 | 90,333 | 34,901 | 163,573 | +3.22 |
| Okaloosa | 221,810 | 18,569 | 81,166 | 25,748 | 144,013 | +5.00 |
| Hernando | 221,701 | 23,700 | 80,598 | 39,626 | 148,486 | +2.72 |
| Charlotte | 217,212 | 27,005 | 92,933 | 35,384 | 152,755 | +5.89 |
| Santa Rosa | 211,115 | 15,096 | 75,855 | 24,476 | 145,720 | +3.10 |
| Bay | 204,479 | 14,091 | 67,243 | 26,636 | 124,338 | −0.47 |
| Indian River | 172,799 | 24,744 | 77,624 | 30,489 | 119,433 | +6.35 |
| Citrus | 171,666 | 19,100 | 75,985 | 26,291 | 122,182 | +3.62 |
| Martin | 166,272 | 23,748 | 77,907 | 28,129 | 119,067 | +6.86 |
| Sumter | 157,772 | 23,718 | 89,668 | 25,120 | 118,110 | +5.18 |
| Flagler | 140,360 | 19,177 | 58,886 | 26,242 | 95,306 | +5.03 |
| Highlands | 111,122 | 9,994 | 39,922 | 17,775 | 69,023 | −0.72 |
| Nassau | 106,879 | 10,973 | 47,891 | 14,409 | 75,750 | +3.89 |
| Walton | 93,288 | 6,112 | 34,975 | 9,573 | 60,674 | +1.70 |
| Monroe | 80,406 | 13,314 | 34,116 | 16,641 | 55,183 | +8.87 |
| Putnam | 77,734 | 6,196 | 26,656 | 15,331 | 50,658 | −7.02 |
| Columbia | 74,094 | 4,789 | 23,769 | 11,995 | 42,683 | −7.95 |
| Jackson | 49,629 | 3,835 | 16,355 | 10,826 | 28,745 | −14.21 |
| Levy | 48,520 | 3,758 | 17,954 | 7,832 | 30,920 | −4.40 |
| Hendry | 48,276 | 2,052 | 8,293 | 7,161 | 19,608 | −11.78 |
| Suwannee | 48,149 | 2,650 | 16,400 | 7,529 | 28,788 | −9.99 |
| Gadsden | 44,298 | 10,805 | 17,463 | 20,737 | 29,735 | −7.87 |
| Okeechobee | 42,608 | 2,079 | 10,934 | 6,138 | 22,757 | −7.96 |
| Wakulla | 38,089 | 3,920 | 15,113 | 7,129 | 23,620 | −4.24 |
| DeSoto | 37,078 | 2,023 | 8,714 | 5,965 | 18,285 | −9.41 |
| Baker | 29,737 | 1,092 | 10,736 | 3,921 | 17,512 | −12.22 |
| Bradford | 28,307 | 1,852 | 10,290 | 4,937 | 17,986 | −9.45 |
| Washington | 26,695 | 1,285 | 9,147 | 3,830 | 16,011 | −9.87 |
| Hardee | 25,932 | 949 | 5,552 | 3,740 | 13,418 | −10.78 |
| Taylor | 21,210 | 1,276 | 7,645 | 4,304 | 12,916 | −16.63 |
| Gilchrist | 20,488 | 1,017 | 7,889 | 2,189 | 12,050 | −5.27 |
| Holmes | 20,119 | 533 | 6,790 | 2,198 | 11,468 | −11.32 |
| Madison | 18,759 | 2,293 | 7,020 | 5,811 | 12,213 | −14.92 |
| Dixie | 18,038 | 735 | 6,193 | 2,552 | 10,615 | −12.17 |
| Union | 16,250 | 544 | 4,567 | 2,178 | 7,643 | −16.59 |
| Jefferson | 16,007 | 2,776 | 7,152 | 4,348 | 9,619 | −6.39 |
| Gulf | 15,943 | 1,247 | 6,438 | 2,768 | 10,436 | −7.15 |
| Hamilton | 14,180 | 1,120 | 4,320 | 3,295 | 7,846 | −16.07 |
| Calhoun | 13,289 | 657 | 4,868 | 3,301 | 8,255 | −26.49 |
| Glades | 13,270 | 721 | 3,839 | 1,943 | 6,959 | −9.14 |
| Franklin | 13,029 | 1,406 | 5,465 | 2,961 | 7,973 | −11.41 |
| Lafayette | 8,792 | 294 | 2,921 | 1,006 | 4,544 | −12.07 |
| Liberty | 8,035 | 371 | 2,622 | 2,050 | 4,452 | −31.90 |

**Part B: 2026\* (unofficial) and the change.** Votes, registration, G and ΔG = G 2026 − G 2022 (Part A). Same 67 counties, same order.

| County | Population | Dem gov votes 2026\* | Ballots cast 2026\* | Dem reg 2026 | Total reg 2026 | G 2026\* | ΔG\* |
|---|---|---|---|---|---|---|---|
| Miami-Dade | 2,802,029 | 415,328 | 794,998 | 417,773 | 1,313,264 | +20.43 | +14.43 |
| Broward | 2,013,317 | 433,259 | 666,848 | 475,393 | 1,103,545 | +21.89 | +12.46 |
| Palm Beach | 1,575,726 | 318,232 | 577,333 | 314,235 | 889,521 | +19.79 | +11.40 |
| Hillsborough | 1,574,115 | 284,513 | 520,523 | 277,164 | 823,694 | +21.01 | +13.23 |
| Orange | 1,528,002 | 302,303 | 474,541 | 320,375 | 820,504 | +24.66 | +13.23 |
| Duval | 1,062,963 | 196,311 | 361,095 | 247,559 | 655,212 | +16.58 | +12.96 |
| Pinellas | 948,563 | 208,295 | 406,905 | 193,296 | 613,797 | +19.70 | +9.21 |
| Lee | 875,607 | 117,626 | 306,271 | 109,202 | 504,633 | +16.77 | +10.91 |
| Polk | 874,790 | 120,458 | 259,903 | 134,366 | 459,892 | +17.13 | +14.45 |
| Pasco | 674,516 | 103,404 | 241,921 | 101,948 | 407,676 | +17.74 | +12.19 |
| Brevard | 663,982 | 117,755 | 272,104 | 112,631 | 447,257 | +18.09 | +11.06 |
| Volusia | 606,573 | 101,857 | 238,474 | 107,063 | 401,708 | +16.06 | +11.29 |
| Seminole | 491,884 | 105,719 | 196,907 | 108,684 | 343,307 | +22.03 | +12.22 |
| Osceola | 481,718 | 76,418 | 132,701 | 84,326 | 238,063 | +22.16 | +14.73 |
| Sarasota | 479,958 | 95,922 | 225,315 | 81,896 | 334,228 | +18.07 | +8.24 |
| Manatee | 468,200 | 74,983 | 183,429 | 68,705 | 287,882 | +17.01 | +10.64 |
| Lake | 456,068 | 73,755 | 179,137 | 70,389 | 283,780 | +16.37 | +11.37 |
| Marion | 442,660 | 60,989 | 165,024 | 68,109 | 271,268 | +11.85 | +10.75 |
| Collier | 417,131 | 61,734 | 173,087 | 51,563 | 265,678 | +16.26 | +10.47 |
| St. Lucie | 402,449 | 70,709 | 140,304 | 81,398 | 246,187 | +17.33 | +13.98 |
| St. Johns | 346,328 | 58,703 | 157,134 | 49,243 | 243,887 | +17.17 | +10.36 |
| Escambia | 333,834 | 51,667 | 116,968 | 60,093 | 207,445 | +15.20 | +12.74 |
| Leon | 299,048 | 84,204 | 126,564 | 88,235 | 184,523 | +18.71 | +13.27 |
| Alachua | 290,028 | 69,596 | 106,175 | 74,582 | 167,143 | +20.93 | +11.68 |
| Clay | 239,593 | 32,263 | 93,789 | 31,609 | 156,247 | +14.17 | +10.94 |
| Okaloosa | 221,810 | 24,551 | 78,059 | 24,681 | 148,349 | +14.81 | +9.82 |
| Hernando | 221,701 | 28,632 | 80,734 | 30,673 | 138,084 | +13.25 | +10.53 |
| Charlotte | 217,212 | 32,759 | 101,270 | 29,822 | 155,843 | +13.21 | +7.32 |
| Santa Rosa | 211,115 | 20,805 | 74,931 | 21,000 | 144,230 | +13.21 | +10.10 |
| Bay | 204,479 | 20,712 | 70,706 | 24,029 | 128,668 | +10.62 | +11.08 |
| Indian River | 172,799 | 30,346 | 78,084 | 26,553 | 119,740 | +16.69 | +10.34 |
| Citrus | 171,666 | 21,789 | 75,589 | 20,927 | 121,391 | +11.59 | +7.97 |
| Martin | 166,272 | 28,835 | 76,904 | 24,200 | 117,229 | +16.85 | +9.99 |
| Sumter | 157,772 | 28,211 | 95,737 | 23,655 | 130,072 | +11.28 | +6.10 |
| Flagler | 140,360 | 24,288 | 64,425 | 23,719 | 100,550 | +14.11 | +9.08 |
| Highlands | 111,122 | 13,097 | 40,008 | 13,671 | 63,379 | +11.17 | +11.88 |
| Nassau | 106,879 | 14,967 | 50,827 | 13,792 | 82,056 | +12.64 | +8.75 |
| Walton | 93,288 | 8,131 | 35,453 | 7,814 | 63,946 | +10.71 | +9.02 |
| Monroe | 80,406 | 14,810 | 32,597 | 14,753 | 54,704 | +18.46 | +9.60 |
| Putnam | 77,734 | 8,018 | 26,649 | 10,671 | 45,370 | +6.57 | +13.59 |
| Columbia | 74,094 | 6,642 | 23,119 | 9,505 | 41,610 | +5.89 | +13.84 |
| Jackson | 49,629 | 4,763 | 15,780 | 7,832 | 27,516 | +1.72 | +15.93 |
| Levy | 48,520 | 4,933 | 18,247 | 6,150 | 30,448 | +6.84 | +11.23 |
| Hendry | 48,276 | 4,335 | 10,176 | 5,635 | 19,438 | +13.61 | +25.39 |
| Suwannee | 48,149 | 3,606 | 15,932 | 5,132 | 26,996 | +3.62 | +13.62 |
| Gadsden | 44,298 | 12,265 | 17,926 | 17,482 | 26,870 | +3.36 | +11.22 |
| Okeechobee | 42,608 | 3,354 | 11,207 | 4,343 | 20,874 | +9.12 | +17.08 |
| Wakulla | 38,089 | 5,089 | 15,207 | 6,329 | 25,929 | +9.06 | +13.30 |
| DeSoto | 37,078 | 3,210 | 9,183 | 4,126 | 16,080 | +9.30 | +18.70 |
| Baker | 29,737 | 1,637 | 9,864 | 2,814 | 17,899 | +0.87 | +13.09 |
| Bradford | 28,307 | 2,422 | 9,770 | 3,470 | 16,909 | +4.27 | +13.72 |
| Washington | 26,695 | 1,788 | 9,083 | 2,587 | 14,960 | +2.39 | +12.27 |
| Hardee | 25,932 | 1,934 | 6,060 | 2,487 | 11,530 | +10.34 | +21.12 |
| Taylor | 21,210 | 1,672 | 7,018 | 2,826 | 11,749 | −0.23 | +16.40 |
| Gilchrist | 20,488 | 1,414 | 7,858 | 1,696 | 12,999 | +4.95 | +10.22 |
| Holmes | 20,119 | 773 | 6,245 | 1,471 | 11,453 | −0.47 | +10.85 |
| Madison | 18,759 | 2,679 | 7,047 | 3,878 | 10,547 | +1.25 | +16.16 |
| Dixie | 18,038 | 928 | 5,652 | 1,583 | 10,055 | +0.68 | +12.85 |
| Union | 16,250 | 812 | 4,303 | 1,482 | 7,316 | −1.39 | +15.20 |
| Jefferson | 16,007 | 3,005 | 7,034 | 3,840 | 10,029 | +4.43 | +10.82 |
| Gulf | 15,943 | 1,505 | 6,752 | 2,241 | 11,194 | +2.27 | +9.42 |
| Hamilton | 14,180 | 1,402 | 4,179 | 2,323 | 7,168 | +1.14 | +17.21 |
| Calhoun | 13,289 | 835 | 4,331 | 1,851 | 7,601 | −5.07 | +21.42 |
| Glades | 13,270 | 1,095 | 3,843 | 1,424 | 6,877 | +7.79 | +16.93 |
| Franklin | 13,029 | 1,603 | 5,075 | 2,120 | 7,608 | +3.72 | +15.13 |
| Lafayette | 8,792 | 413 | 2,641 | 593 | 4,271 | +1.75 | +13.83 |
| Liberty | 8,035 | 511 | 2,699 | 1,155 | 4,617 | −6.08 | +25.81 |

## Expected-Loss Residual and Backward-Solved Offset Votes (NE/IA/SD method)

> **Separate layer.** This section applies the reverse-factoring step used on the Nebraska, Iowa and South Dakota wikis (and added to the Kansas wiki on Nov 19, 2026). It sits on top of G and ΔG above and does not change them. It is also separate from the [Locked Florida Formula](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Locked-Florida-Formula), which is surplus form only. \*2026 figures are unofficial.

### The formulas, exactly as the other states define them

- **Nebraska** (`nebraska-elections/statewide/scripts/analyze.py`): `regdrop = RD_2022 − RD_2026`; `resid = dG − regdrop` ("= change in D share of ballots"); `unexpl_votes = resid / 100 × ballots_2026`.
- **Iowa** (`iowa-wiki/repo/scripts/resolve.py`): `reg_share_loss = R22 − R26`; `residual = dG − reg_share_loss`; `residual_votes = D26 − S22 / 100 × ballots26`. The statewide offset need is "switched votes = s × N; added votes = s × N ÷ (1 − p + s)", where s is the registration-share decline (plus any cushion), N is 2026 ballots and p is the 2026 Democratic share.
- **South Dakota** (`south-dakota-elections/github_wiki_build_sd.py`): "Residual = ΔG − registration-share drop"; "Implied extra (offset) votes = residual × 2026 ballots cast ÷ 100".

All three are the same arithmetic. Applied to Florida:

- **Expected loss** (points) = Dem registration share 2022 − Dem registration share 2026
- **Residual** (points) = ΔG − expected loss = Dem share of ballots 2026 − Dem share of ballots 2022
- **Backward-solved offset votes** = residual ÷ 100 × 2026 ballots cast = 2026 Dem votes − (2022 Dem share × 2026 ballots cast)

### Where Florida differs from Kansas

1. **Denominator.** Florida uses **ballots cast**, as Nebraska's script, Iowa and South Dakota do. Kansas had to use governor votes because its ballots data was unusable; Florida's is complete in both years (see the over-ballot check on [Floor and Ceiling](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Floor-and-Ceiling#ballots-cast-check-texas-style)). N in every formula here is 2026 ballots cast, 8,345,654\* statewide.
2. **Registration snapshot.** Registration is DOS book-closing active registration (Oct 11, 2022; Oct 5, 2026).
3. **Non-loss counties.** Florida has none: registered Democrats fell in all 67 counties, so every county gets the residual step (Kansas had 12 non-loss counties).
4. **Sign.** In Florida the residual is positive in 67 of 67 counties: the Democratic share of ballots rose everywhere. Values are reported as computed.

### Florida-only constants for this layer

Computed from Florida data only; no other state's constant is used.

- **Statewide pooled:** expected loss +4.02 points (registration share 34.28% → 30.25%), ΔG +12.48\*, residual +8.46\*.
- **County residual:** median +7.01\*, mean +7.54\*, SD 2.66. Positive in 67 counties, negative in 0.
- **Registration constant** (South Dakota's check, fitted on Florida): ΔG = 8.48 + 0.820 × expected loss across 67 counties (slope SE 0.099, R² 0.515). In Florida the registration-share decline explains about half of the county-to-county spread in ΔG; this is the descriptive ΔG trend shown on the Graphs page, not the locked formula.

### Statewide backward solve

| Measure | Votes\* |
|---|---|
| Statewide, pooled: residual +8.46 pts × 8,345,654 2026 ballots ÷ 100 | +705,647 |
| Sum of the 67 county figures (all are loss counties) | +685,707 |
| Raw rise in Democratic governor votes | +924,266 = 705,647 share gain + 218,619 from more ballots at the 2022 share |
| Offset need for the 4.02-point registration-share decline: switched / added votes | 335,688 / 602,383 |
| Same, with a 1-point cushion | 419,145 / 738,884 |
| Same, with a 2-point cushion | 502,602 / 870,656 |
| Comparison, Nebraska wiki "gap in votes" (2026 Dem votes − 2022 Dem votes × registration ratio), county sum | +1,429,150 |
| Comparison, Nebraska wiki "residual votes" (ballots × ΔG ÷ 100), county sum | +992,651 |

The pooled figure and the county sum differ because pooling also counts where the ballots were cast. The offset need uses Iowa's formula with s = the statewide registration-share decline and p = the 2026 Democratic share of ballots (48.30%\*).

### Worked example: Miami-Dade

Registration share 37.69% → 31.81%: expected loss 5.88 points. ΔG +14.43\*. Residual +14.43 − 5.88 = **+8.55\*** (Democratic share of ballots 43.69% → 52.24%\*; computed from unrounded shares). Backward-solved offset votes +8.55 × 794,998 ÷ 100 = **+67,981\***, the same as 415,328 − 43.69% × 794,998.

### Top and bottom counties

Five highest residuals (population order):

| County | Population | Dem reg share 2022 → 2026 | Expected loss (pts) | ΔG\* | Residual\* (pts) | Ballots cast 2026\* | Backward-solved offset votes\* |
|---|---|---|---|---|---|---|---|
| Polk | 874,790 | 32.06% → 29.22% | +2.85 | +14.45 | +11.60 | 259,903 | +30,148 |
| Osceola | 481,718 | 38.49% → 35.42% | +3.07 | +14.73 | +11.66 | 132,701 | +15,469 |
| Hendry | 48,276 | 36.52% → 28.99% | +7.53 | +25.39 | +17.86 | 10,176 | +1,817 |
| DeSoto | 37,078 | 32.62% → 25.66% | +6.96 | +18.70 | +11.74 | 9,183 | +1,078 |
| Hardee | 25,932 | 27.87% → 21.57% | +6.30 | +21.12 | +14.82 | 6,060 | +898 |

Five lowest residuals (population order):

| County | Population | Dem reg share 2022 → 2026 | Expected loss (pts) | ΔG\* | Residual\* (pts) | Ballots cast 2026\* | Backward-solved offset votes\* |
|---|---|---|---|---|---|---|---|
| Charlotte | 217,212 | 23.16% → 19.14% | +4.03 | +7.32 | +3.29 | 101,270 | +3,331 |
| Citrus | 171,666 | 21.52% → 17.24% | +4.28 | +7.97 | +3.69 | 75,589 | +2,789 |
| Sumter | 157,772 | 21.27% → 18.19% | +3.08 | +6.10 | +3.02 | 95,737 | +2,888 |
| Jefferson | 16,007 | 45.20% → 38.29% | +6.91 | +10.82 | +3.91 | 7,034 | +275 |
| Gulf | 15,943 | 26.52% → 20.02% | +6.50 | +9.42 | +2.92 | 6,752 | +197 |

By backward-solved votes, the largest figures are Miami-Dade +67,981\*, Broward +52,346\*, Hillsborough +51,204\*, Orange +51,198\*, Palm Beach +40,275\*. The smallest are Liberty +129\*, Lafayette +147\*, Gulf +197\*, Calhoun +250\*, Dixie +257\*. Large counties dominate the vote figures because the residual is multiplied by each county's ballots.

![Residual after the expected loss, by population](https://raw.githubusercontent.com/mbenson8989/Florida-Election-Analysis/main/charts/FL_Expected_Loss_Residual_Bars_by_Population.png)

*Residual (ΔG minus expected loss) for all 67 counties, largest to smallest population. Orange: ceiling counties. Blue: floor counties. All 67 are loss counties.*

> **Hypothesis label.** Turning the residual into "backward-solved offset votes" and calling them injected, switched or offset votes is Morissa Benson's hypothesis, which the arithmetic cannot test. The same number reflects candidate choice, crossover voting, turnout changes, list maintenance and any other cause. Candidate votes are not turnout, and registered Democrats are not the only people who vote for Democrats.

### All 67 counties, expected-loss layer

Largest to smallest population. "Gap in votes" is the Nebraska wiki's comparison line: 2026 Dem votes − 2022 Dem votes × (Dem reg 2026 ÷ Dem reg 2022).

**Part A: registration and the expected loss.** Same 67 counties, same order.

| County | Population | Dem reg 2022 → 2026 | Dem reg share 2022 → 2026 | Expected loss (pts) |
|---|---|---|---|---|
| Miami-Dade | 2,802,029 | 576,406 → 417,773 | 37.69% → 31.81% | +5.88 |
| Broward | 2,013,317 | 597,454 → 475,393 | 47.69% → 43.08% | +4.61 |
| Palm Beach | 1,575,726 | 398,918 → 314,235 | 39.75% → 35.33% | +4.42 |
| Hillsborough | 1,574,115 | 342,601 → 277,164 | 37.04% → 33.65% | +3.39 |
| Orange | 1,528,002 | 361,100 → 320,375 | 41.49% → 39.05% | +2.45 |
| Duval | 1,062,963 | 261,803 → 247,559 | 39.92% → 37.78% | +2.14 |
| Pinellas | 948,563 | 237,734 → 193,296 | 34.17% → 31.49% | +2.68 |
| Lee | 875,607 | 128,652 → 109,202 | 24.83% → 21.64% | +3.19 |
| Polk | 874,790 | 148,736 → 134,366 | 32.06% → 29.22% | +2.85 |
| Pasco | 674,516 | 114,747 → 101,948 | 27.85% → 25.01% | +2.85 |
| Brevard | 663,982 | 130,832 → 112,631 | 28.42% → 25.18% | +3.24 |
| Volusia | 606,573 | 125,612 → 107,063 | 30.46% → 26.65% | +3.81 |
| Seminole | 491,884 | 114,519 → 108,684 | 33.53% → 31.66% | +1.87 |
| Osceola | 481,718 | 98,107 → 84,326 | 38.49% → 35.42% | +3.07 |
| Sarasota | 479,958 | 101,504 → 81,896 | 28.71% → 24.50% | +4.21 |
| Manatee | 468,200 | 79,588 → 68,705 | 28.36% → 23.87% | +4.50 |
| Lake | 456,068 | 76,646 → 70,389 | 27.75% → 24.80% | +2.95 |
| Marion | 442,660 | 78,682 → 68,109 | 29.03% → 25.11% | +3.92 |
| Collier | 417,131 | 56,104 → 51,563 | 22.10% → 19.41% | +2.69 |
| St. Lucie | 402,449 | 87,579 → 81,398 | 36.70% → 33.06% | +3.63 |
| St. Johns | 346,328 | 50,915 → 49,243 | 22.75% → 20.19% | +2.56 |
| Escambia | 333,834 | 71,835 → 60,093 | 32.06% → 28.97% | +3.09 |
| Leon | 299,048 | 105,576 → 88,235 | 51.69% → 47.82% | +3.87 |
| Alachua | 290,028 | 86,379 → 74,582 | 47.72% → 44.62% | +3.10 |
| Clay | 239,593 | 34,901 → 31,609 | 21.34% → 20.23% | +1.11 |
| Okaloosa | 221,810 | 25,748 → 24,681 | 17.88% → 16.64% | +1.24 |
| Hernando | 221,701 | 39,626 → 30,673 | 26.69% → 22.21% | +4.47 |
| Charlotte | 217,212 | 35,384 → 29,822 | 23.16% → 19.14% | +4.03 |
| Santa Rosa | 211,115 | 24,476 → 21,000 | 16.80% → 14.56% | +2.24 |
| Bay | 204,479 | 26,636 → 24,029 | 21.42% → 18.68% | +2.75 |
| Indian River | 172,799 | 30,489 → 26,553 | 25.53% → 22.18% | +3.35 |
| Citrus | 171,666 | 26,291 → 20,927 | 21.52% → 17.24% | +4.28 |
| Martin | 166,272 | 28,129 → 24,200 | 23.62% → 20.64% | +2.98 |
| Sumter | 157,772 | 25,120 → 23,655 | 21.27% → 18.19% | +3.08 |
| Flagler | 140,360 | 26,242 → 23,719 | 27.53% → 23.59% | +3.95 |
| Highlands | 111,122 | 17,775 → 13,671 | 25.75% → 21.57% | +4.18 |
| Nassau | 106,879 | 14,409 → 13,792 | 19.02% → 16.81% | +2.21 |
| Walton | 93,288 | 9,573 → 7,814 | 15.78% → 12.22% | +3.56 |
| Monroe | 80,406 | 16,641 → 14,753 | 30.16% → 26.97% | +3.19 |
| Putnam | 77,734 | 15,331 → 10,671 | 30.26% → 23.52% | +6.74 |
| Columbia | 74,094 | 11,995 → 9,505 | 28.10% → 22.84% | +5.26 |
| Jackson | 49,629 | 10,826 → 7,832 | 37.66% → 28.46% | +9.20 |
| Levy | 48,520 | 7,832 → 6,150 | 25.33% → 20.20% | +5.13 |
| Hendry | 48,276 | 7,161 → 5,635 | 36.52% → 28.99% | +7.53 |
| Suwannee | 48,149 | 7,529 → 5,132 | 26.15% → 19.01% | +7.14 |
| Gadsden | 44,298 | 20,737 → 17,482 | 69.74% → 65.06% | +4.68 |
| Okeechobee | 42,608 | 6,138 → 4,343 | 26.97% → 20.81% | +6.17 |
| Wakulla | 38,089 | 7,129 → 6,329 | 30.18% → 24.41% | +5.77 |
| DeSoto | 37,078 | 5,965 → 4,126 | 32.62% → 25.66% | +6.96 |
| Baker | 29,737 | 3,921 → 2,814 | 22.39% → 15.72% | +6.67 |
| Bradford | 28,307 | 4,937 → 3,470 | 27.45% → 20.52% | +6.93 |
| Washington | 26,695 | 3,830 → 2,587 | 23.92% → 17.29% | +6.63 |
| Hardee | 25,932 | 3,740 → 2,487 | 27.87% → 21.57% | +6.30 |
| Taylor | 21,210 | 4,304 → 2,826 | 33.32% → 24.05% | +9.27 |
| Gilchrist | 20,488 | 2,189 → 1,696 | 18.17% → 13.05% | +5.12 |
| Holmes | 20,119 | 2,198 → 1,471 | 19.17% → 12.84% | +6.32 |
| Madison | 18,759 | 5,811 → 3,878 | 47.58% → 36.77% | +10.81 |
| Dixie | 18,038 | 2,552 → 1,583 | 24.04% → 15.74% | +8.30 |
| Union | 16,250 | 2,178 → 1,482 | 28.50% → 20.26% | +8.24 |
| Jefferson | 16,007 | 4,348 → 3,840 | 45.20% → 38.29% | +6.91 |
| Gulf | 15,943 | 2,768 → 2,241 | 26.52% → 20.02% | +6.50 |
| Hamilton | 14,180 | 3,295 → 2,323 | 42.00% → 32.41% | +9.59 |
| Calhoun | 13,289 | 3,301 → 1,851 | 39.99% → 24.35% | +15.64 |
| Glades | 13,270 | 1,943 → 1,424 | 27.92% → 20.71% | +7.21 |
| Franklin | 13,029 | 2,961 → 2,120 | 37.14% → 27.87% | +9.27 |
| Lafayette | 8,792 | 1,006 → 593 | 22.14% → 13.88% | +8.25 |
| Liberty | 8,035 | 2,050 → 1,155 | 46.05% → 25.02% | +21.03 |

**Part B: residual and backward-solved votes.** Residual = ΔG − expected loss (Part A). Same 67 counties, same order.

| County | Population | ΔG\* | Residual\* (pts) | Ballots cast 2026\* | Backward-solved offset votes\* | Gap in votes\* (NE comparison) |
|---|---|---|---|---|---|---|
| Miami-Dade | 2,802,029 | +14.43 | +8.55 | 794,998 | +67,981 | +188,489 |
| Broward | 2,013,317 | +12.46 | +7.85 | 666,848 | +52,346 | +160,107 |
| Palm Beach | 1,575,726 | +11.40 | +6.98 | 577,333 | +40,275 | +111,334 |
| Hillsborough | 1,574,115 | +13.23 | +9.84 | 520,523 | +51,204 | +108,678 |
| Orange | 1,528,002 | +13.23 | +10.79 | 474,541 | +51,198 | +110,467 |
| Duval | 1,062,963 | +12.96 | +10.82 | 361,095 | +39,065 | +60,300 |
| Pinellas | 948,563 | +9.21 | +6.54 | 406,905 | +26,610 | +54,166 |
| Lee | 875,607 | +10.91 | +7.71 | 306,271 | +23,621 | +45,698 |
| Polk | 874,790 | +14.45 | +11.60 | 259,903 | +30,148 | +48,032 |
| Pasco | 674,516 | +12.19 | +9.34 | 241,921 | +22,593 | +36,466 |
| Brevard | 663,982 | +11.06 | +7.82 | 272,104 | +21,288 | +35,858 |
| Volusia | 606,573 | +11.29 | +7.48 | 238,474 | +17,836 | +33,700 |
| Seminole | 491,884 | +12.22 | +10.35 | 196,907 | +20,381 | +30,114 |
| Osceola | 481,718 | +14.73 | +11.66 | 132,701 | +15,469 | +35,687 |
| Sarasota | 479,958 | +8.24 | +4.03 | 225,315 | +9,072 | +27,653 |
| Manatee | 468,200 | +10.64 | +6.15 | 183,429 | +11,276 | +23,359 |
| Lake | 456,068 | +11.37 | +8.43 | 179,137 | +15,097 | +25,468 |
| Marion | 442,660 | +10.75 | +6.83 | 165,024 | +11,270 | +20,193 |
| Collier | 417,131 | +10.47 | +7.78 | 173,087 | +13,458 | +19,627 |
| St. Lucie | 402,449 | +13.98 | +10.34 | 140,304 | +14,513 | +25,159 |
| St. Johns | 346,328 | +10.36 | +7.79 | 157,134 | +12,246 | +17,238 |
| Escambia | 333,834 | +12.74 | +9.65 | 116,968 | +11,288 | +18,142 |
| Leon | 299,048 | +13.27 | +9.40 | 126,564 | +11,900 | +27,762 |
| Alachua | 290,028 | +11.68 | +8.58 | 106,175 | +9,115 | +22,284 |
| Clay | 239,593 | +10.94 | +9.84 | 93,789 | +9,227 | +12,169 |
| Okaloosa | 221,810 | +9.82 | +8.57 | 78,059 | +6,693 | +6,752 |
| Hernando | 221,701 | +10.53 | +6.06 | 80,734 | +4,892 | +10,287 |
| Charlotte | 217,212 | +7.32 | +3.29 | 101,270 | +3,331 | +9,999 |
| Santa Rosa | 211,115 | +10.10 | +7.86 | 74,931 | +5,893 | +7,853 |
| Bay | 204,479 | +11.08 | +8.34 | 70,706 | +5,895 | +8,000 |
| Indian River | 172,799 | +10.34 | +6.99 | 78,084 | +5,455 | +8,796 |
| Citrus | 171,666 | +7.97 | +3.69 | 75,589 | +2,789 | +6,586 |
| Martin | 166,272 | +9.99 | +7.01 | 76,904 | +5,393 | +8,404 |
| Sumter | 157,772 | +6.10 | +3.02 | 95,737 | +2,888 | +5,876 |
| Flagler | 140,360 | +9.08 | +5.13 | 64,425 | +3,307 | +6,955 |
| Highlands | 111,122 | +11.88 | +7.70 | 40,008 | +3,081 | +5,410 |
| Nassau | 106,879 | +8.75 | +6.53 | 50,827 | +3,321 | +4,464 |
| Walton | 93,288 | +9.02 | +5.46 | 35,453 | +1,935 | +3,142 |
| Monroe | 80,406 | +9.60 | +6.41 | 32,597 | +2,089 | +3,007 |
| Putnam | 77,734 | +13.59 | +6.84 | 26,649 | +1,824 | +3,705 |
| Columbia | 74,094 | +13.84 | +8.58 | 23,119 | +1,984 | +2,847 |
| Jackson | 49,629 | +15.93 | +6.74 | 15,780 | +1,063 | +1,989 |
| Levy | 48,520 | +11.23 | +6.10 | 18,247 | +1,114 | +1,982 |
| Hendry | 48,276 | +25.39 | +17.86 | 10,176 | +1,817 | +2,720 |
| Suwannee | 48,149 | +13.62 | +6.48 | 15,932 | +1,032 | +1,800 |
| Gadsden | 44,298 | +11.22 | +6.55 | 17,926 | +1,174 | +3,156 |
| Okeechobee | 42,608 | +17.08 | +10.91 | 11,207 | +1,223 | +1,883 |
| Wakulla | 38,089 | +13.30 | +7.53 | 15,207 | +1,145 | +1,609 |
| DeSoto | 37,078 | +18.70 | +11.74 | 9,183 | +1,078 | +1,811 |
| Baker | 29,737 | +13.09 | +6.42 | 9,864 | +634 | +853 |
| Bradford | 28,307 | +13.72 | +6.79 | 9,770 | +664 | +1,120 |
| Washington | 26,695 | +12.27 | +5.64 | 9,083 | +512 | +920 |
| Hardee | 25,932 | +21.12 | +14.82 | 6,060 | +898 | +1,303 |
| Taylor | 21,210 | +16.40 | +7.13 | 7,018 | +501 | +834 |
| Gilchrist | 20,488 | +10.22 | +5.10 | 7,858 | +401 | +626 |
| Holmes | 20,119 | +10.85 | +4.53 | 6,245 | +283 | +416 |
| Madison | 18,759 | +16.16 | +5.35 | 7,047 | +377 | +1,149 |
| Dixie | 18,038 | +12.85 | +4.55 | 5,652 | +257 | +472 |
| Union | 16,250 | +15.20 | +6.96 | 4,303 | +299 | +442 |
| Jefferson | 16,007 | +10.82 | +3.91 | 7,034 | +275 | +553 |
| Gulf | 15,943 | +9.42 | +2.92 | 6,752 | +197 | +495 |
| Hamilton | 14,180 | +17.21 | +7.62 | 4,179 | +319 | +612 |
| Calhoun | 13,289 | +21.42 | +5.78 | 4,331 | +250 | +467 |
| Glades | 13,270 | +16.93 | +9.71 | 3,843 | +373 | +567 |
| Franklin | 13,029 | +15.13 | +5.86 | 5,075 | +297 | +596 |
| Lafayette | 8,792 | +13.83 | +5.57 | 2,641 | +147 | +240 |
| Liberty | 8,035 | +25.81 | +4.78 | 2,699 | +129 | +302 |

**Verification of this layer:** two independent passes (pandas floats, and exact fractions from separately parsed raw DOS files), each computing every figure, compared with 0 mismatches (part of the 4,508-figure comparison). Data: [FL_Expected_Loss_Residual_Offset_Votes_by_County.csv](https://github.com/mbenson8989/Florida-Election-Analysis/blob/main/data/FL_Expected_Loss_Residual_Offset_Votes_by_County.csv).

---
**Related:** [Home](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Home) · [Locked Florida Formula](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Locked-Florida-Formula) · [Floor and Ceiling Counties](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Floor-and-Ceiling) · [Graphs](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Graphs) · [Resources](https://github.com/mbenson8989/Florida-Election-Analysis/wiki/Resources) · [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
