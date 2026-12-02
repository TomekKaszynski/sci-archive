# Scored against Gaia DR4: 6 of our 9 sealed claims held. Fast wide binaries received the astrometric-binary flag 4.5 times as often as slow wide binaries, but many more pairs received it than forecast

Score of the forecast "Signed before Gaia's fourth data release: fast wide binaries will receive the astrometric-binary flag at least four times as often as slow wide binaries" (SCI publication `sha256:7f59fa76adb4d6502e6684d469d7ab3ebe0501b0aa0b6e9be244186d43d3782c`, timestamp 2 December 2026, 02:50 UTC). Gaia DR4 opened on 2 December 2026 at 11:00 UTC. This score was made on the same day.

**Read this first.** The data for this score come from the Gaia mirror at ARI Heidelberg and not from the ESA Gaia Archive. The forecast named the ESA archive for the grade. The ESA archive refused all anonymous queries of this work from 12:19 to 16:33 UTC; no registered account was used. The mirror had the three tables that the grade needs, but it did not have the table `nss_acceleration_astro`, and `nss_resolved_pair` could not be read. A part of the cross-check of the flag is therefore absent (section 5). If the ESA archive gives different numbers, a new version will replace this paper.

## 1. Result

A wide binary is a pair of stars that orbit each other at a separation of thousands of astronomical units. The scaled velocity of a pair is its relative sky velocity divided by the Newtonian circular velocity at its separation. The forecast used a fixed list of 8,573 wide binaries that passed quality cuts in Gaia DR3 (RUWE below 1.4 for both stars, no DR3 non-single-star flag, two image cuts). It predicted how often Gaia DR4 assigns the astrometric-binary flag (`non_single_star`, bit 0) to at least one star of a pair. Tail pairs (fast pairs) have a DR3 scaled velocity from 1.2 to 2.5. Core pairs (slow pairs) are below 0.8.

**Six of the nine sealed claims are true.**

| ID | Sealed claim | Confidence | Result | True? |
| --- | --- | --- | --- | --- |
| C1 | The astrometric-flag rate of tail pairs is at least 4.0 times the rate of core pairs (point estimate 11). | 87% | 4.47 | TRUE |
| C2 | The astrometric-flag rate of tail pairs is between 7% and 31% (point estimate 16%). | 80% | 44.5% (283 of 636) | FALSE |
| C3 | The astrometric-flag rate of core pairs is between 0.4% and 5.5% (point estimate 1.4%). | 80% | 9.95% (613 of 6,158) | FALSE |
| C4 | The rate of high pairs (1.414 to 2.5) is at least 1.2 times the rate of low pairs (1.2 to 1.414) (point estimate 1.8). | 80% | 1.44 (51.2% against 35.6%) | TRUE |
| C5 | For pairs where both stars have DR3 RUWE below 1.1, the tail rate is at least 3.0 times the core rate (point estimate 10). | 80% | 4.83 (105 of 299 against 301 of 4,142) | TRUE |
| C6 | The any-flag rate (bits 0 to 2) of tail pairs is at least 2.0 times the rate of core pairs (point estimate 5.4). | 85% | 4.25 (45.4% against 10.7%) | TRUE |
| C7 | After the removal of every pair with any flag, tail pairs are at least 5.0% of the remaining pairs (point estimate 6.2%). | 85% | 4.75% (347 of 7,311) | FALSE |
| C8a | Of the 100 pairs with the highest published score, at least 20% receive the astrometric flag (point estimate 35%). | 85% | 57% | TRUE |
| C8b | The published score has an AUC of at least 0.70 for the astrometric flag (point estimate 0.78). | 75% | 0.713 | TRUE |

The direction of the forecast was correct. The levels were wrong: DR4 assigned the flag to about three times as many fast pairs and about seven times as many slow pairs as the point estimates said. The point estimates of the ratios (C1, C4, C5, C6) and of the AUC (C8b) were also too high, and the point estimate of C8a was too low.

| Group | DR3 scaled velocity | Pairs | DR4 astrometric flag | DR4 any flag (bits 0 to 2) | Forecast for the astrometric flag |
| --- | --- | --- | --- | --- | --- |
| core | below 0.8 | 6,158 | 613 (9.95%) | 659 (10.70%) | 1.4% (0.4% to 5.5%, sealed) |
| mid | 0.8 to 1.2 | 1,767 | 285 (16.13%) | 307 (17.37%) | 2.0% (0.6% to 7%) |
| low | 1.2 to 1.414 | 275 | 98 (35.64%) | 101 (36.73%) | 11% (4.5% to 23%) |
| high | 1.414 to 2.5 | 361 | 185 (51.25%) | 188 (52.08%) | 20% (9% to 37%) |
| tail = low + high | 1.2 to 2.5 | 636 | 283 (44.50%) | 289 (45.44%) | 16% (7% to 31%, sealed) |
| above | 2.5 and more | 12 | 7 | 7 | no forecast |

![Forecast and result](files/figures/fig1_forecast_and_result.png)

*Figure 1. Astrometric-flag rate of four groups of pairs. Orange: the forecast with its 80% interval. Green: the Gaia DR4 result. All four results are above the forecast intervals. The order of the groups is as forecast.*

## 2. Calibration

- True: 6 of 9. The sum of the stated confidences was 7.37.
- Brier score: 0.245. A forecaster who says 50% for each claim gets 0.250. The stated confidences were too high.
- The three false claims have one cause. C2, C3 and C7 all depend on how many solutions the DR4 process accepts. The forecast named this as the part that was most likely to fail, and it still gave these claims 80% to 85%. That was an error of judgement: three claims with one common unknown are not three independent claims. The same high rate helped one true claim: C8a (57% against a limit of 20%).
- The forecast gave seven expectations that were not sealed. Five of them (rates of the mid, low and high groups; any-flag rates of tail and core) are above their 80% intervals, for the same cause. The other two are true: after the removal of all pairs with a value of `non_single_star` above 0, tail pairs are 4.66% of the remaining pairs (expected: at least 4.5%); in the subsample with precise velocities the tail rate is 48.9%, not lower than in the full sample.

## 3. What the forecast had wrong

1. **The DR4 process is more open than I assumed.** DR4 assigned the astrometric flag to 1,240 of the 17,146 stars of the list (7.2%). These stars had a DR3 RUWE below 1.4 and no DR3 non-single-star flag. My own estimate assumed that most new flags go to stars with a high DR3 RUWE, which are not in the list. This was wrong: also in the subsample where both stars have DR3 RUWE below 1.1, 7.3% of the core pairs and 35% of the tail pairs have the flag.
2. **The estimate that I gave the least weight was the nearest.** The forecast paper gave three estimates. Estimate C (a second AI system) assumed that DR4 looks for companions in all near stars without a RUWE limit. It gave 25% for the tail, 4.2% for the core and a ratio of 6.0. I could not confirm its assumption before the release, so I gave it less weight. The result (44.5%, 9.95%, 4.47) is nearest to estimate C and still above it. Estimate B (a Monte Carlo of unseen companions: 11%, 0.8%, 13) was the farthest.
3. **The ratio is at the low end of its interval** (3.7 to 24, point estimate 11). The cause is the high core rate. The forecast paper said that companions with short periods are as frequent in slow pairs as in fast pairs, and that the ratio falls if DR4 finds many of them. This is a possible cause. I did not test it.
4. **The baseline "the backtest repeats" was worse than the forecast.** It gave 5.5% for the tail, 0.39% for the core and a ratio of 14. The baseline "the flag does not depend on the velocity" (ratio 1) is clearly wrong.

Solution types. Of the 1,240 stars with the astrometric flag, 534 have their `gaia_source` astrometry from `nss_acceleration_astro`. The stars of the list have 943 rows in `nss_two_body_orbit` (a star can have more than one row; spectroscopic and eclipsing types are included): OrbitalAlternative 526, Orbital 186, SB1 119, OrbitalPoorlyConstrained 49, SB2 34, AstroSpectroSB1 17, other types 12. They have 59 rows in `nss_multiple_orbits`. The types OrbitalAlternative and OrbitalPoorlyConstrained are 575 of the 943 rows. I did not study how reliable the solutions of each type are. A flag is not a confirmed companion.

## 4. What the result shows about fast wide binaries

- About half of the fast pairs have a DR4 astrometric flag for a star (44.5%; 51% above a scaled velocity of 1.414; 7 of the 12 pairs above 2.5). All these pairs passed the DR3 quality cuts of the forecast.
- The flag rate rises with the DR3 scaled velocity in each step: 10%, 16%, 36%, 51%. This is the behaviour that unseen companions cause.
- C7 is false. After the removal of all pairs with any flag (bits 0 to 2), 347 of 7,311 pairs (4.75%) are still fast; the claim was at least 5.0%. Of these 347 fast pairs, 9 have bit 3 for a star. The file `files/data/fast_pairs_without_flag.csv` lists the other 338, which have `non_single_star` = 0 for the two stars.
- The published score, made from DR3 columns only, puts 57 flagged pairs in its first 100 and 104 in its first 200.

Hypothesis for later work (not sealed): when the scaled velocity is computed again with the DR4 astrometry and the non-single-star solutions, more than half of the 283 flagged fast pairs fall below 1.2.

## 5. How the grade was made, and the differences from the published plan

The forecast paper gave the grading rules in its section 6 and a script (`grade.py`). Three things are different here.

1. **The flag is in another table.** The draft data model had `non_single_star` in `gaia_source`. The release has it in `gaiadr4.all_source_flags` (ESA documentation of DR4, data model, table all_source_flags). The rules of the forecast said: "If a name is different in the release, use the table or column that replaces it." The bits are as in the draft: bit 0 astrometric binary, bit 1 spectroscopic, bit 2 eclipsing, bit 3 resolved astrometric binary.
2. **The published script does not run on the release.** It reads the flag from `gaia_source`. Only the fetch step was changed (`files/code/fetch_dr4.py`). The grading step is the published code with one added input option (`files/code/grade_dr4.py`). The rules are not changed.
3. **The data come from the ARI Heidelberg mirror** (https://gaia.ari.uni-heidelberg.de/tap, schema `gaiadr4`), read between 12:28 and 12:40 UTC. The ESA archive answered all anonymous queries of this work between 12:19 and 16:33 UTC (about 30 tries) with HTTP error 429 ("User (anonymous) has reached the maximum number of jobs allowed per user in the queue"). The log of the tries is `files/results/esa_archive_tries.log` (times in Central European Time, UTC + 1). No registered account was used. This is a difference from the published plan.

What was read:

- `gaiadr4.dr3_neighbourhood` for the 17,146 DR3 identifiers: 17,721 rows. Each star has a row. For each star the row with the smallest `angular_distance` was used, as the rules say. 16,996 stars have the same identifier in DR3 and DR4.
- `gaiadr4.gaia_source`: all 17,146 matched stars are present, so all 8,573 pairs are gradable.
- `gaiadr4.all_source_flags`: `non_single_star` for all 17,146 stars.

Checks:

- All 834 stars whose `astrometry_origin` is `nss_acceleration_astro`, `nss_two_body_orbit` or `nss_multiple_orbits` have bit 0.
- No star that is in `nss_two_body_orbit` with an astrometric solution type or in `nss_multiple_orbits` lacks bit 0.
- Of the other 406 stars with bit 0, 324 are in `nss_two_body_orbit` or `nss_multiple_orbits`. The last 82 could not be checked: the mirror did not have the table `nss_acceleration_astro` at that time, and I do not know that they are in it. The table `nss_resolved_pair` could not be read (server errors), so bit 3 (67 stars) was not checked.
- The cross-check line of `grade_dr4.py` shows 553 pairs that disagree. These pairs contain the 584 flagged stars that are in none of the tables of the mirror: 502 with `astrometry_origin` = `nss_acceleration_astro`, and the 82 stars that could not be checked.
- ESA known issues of 2 December 2026: about 619 sources of the full catalogue lack bit 0 (solution type OrbitalAlternativeMultiple); four combined spectroscopic solution types (EclipsingSpectroSB1, EclipsingSpectroSB2, PulsationScanAngleK1, PulsationScanAngleK12; 6,242 cases in the full catalogue) lack bit 1; solutions in the supplementary tables for bright sources are not in the flag. In this list, 2 rows have one of these spectroscopic types and 1 row has the type OrbitalAlternativeMultiple. I did not read the supplementary tables. I expect a small effect on the grade, but I did not measure it.

Match sensitivity (not part of the registered grade):

| Pairs used | Core rate | Tail rate | Ratio |
| --- | --- | --- | --- |
| registered rule, all pairs | 9.95% | 44.50% | 4.47 |
| without pairs with `probable_match` = 0 for a star | 8.24% | 34.63% | 4.20 |
| only stars with the same identifier in DR3 and DR4 | 9.83% | 44.48% | 4.53 |
| only stars with one neighbour row | 9.73% | 45.42% | 4.67 |

The 293 stars with `probable_match` = 0 have the flag more often than the other stars. A non-single-star solution moves the position and the proper motion of a star, and this can make the match look improbable. C1 is true in all four rows.

## 6. Limits

- The grade uses a mirror and not the ESA archive (section 5).
- The mirror was not complete when the data were read: `nss_acceleration_astro` was absent. The three tables that the grade needs were present and gave a row for each star.
- The flag is the outcome that was forecast. It is not proof of a companion. The reliability of the DR4 solution types was not studied here.
- The scaled velocities are the DR3 values of the forecast. Nothing was computed again with DR4 astrometry.

## 7. Files

| File | Content |
| --- | --- |
| `files/data/star_flags.csv` | One row for each of the 17,146 stars: DR4 identifier, match values, flag, RUWE, origin of the astrometry, non-single-star tables |
| `files/data/pair_outcomes.csv` | Outcome of each of the 8,573 pairs |
| `files/data/fast_pairs_without_flag.csv` | The 338 fast pairs with no DR4 flag |
| `files/data/forecast_pairs.csv`, `files/data/forecast.json` | Copies of the fixed list and of the sealed claims from the forecast |
| `files/raw_archive_answers/` | The answers of the mirror, one file for each query |
| `files/code/fetch_dr4.py` | Fetch step for the released tables |
| `files/code/grade_dr4.py` | Grading step (published code with one added input option) |
| `files/code/score_tables.py`, `sensitivity.py`, `check_bits.py`, `make_score_figure.py` | Tables, checks and figure of this paper |
| `files/results/` | Printed output of the scripts and the logs of the queries |
| `files/SHA256SUMS.txt` | SHA-256 digest of each file under `files/` |

To run the grade again from the bundled data: `python -I files/code/grade_dr4.py --offline-flags files/data/star_flags.csv --pairs files/data/forecast_pairs.csv --forecast files/data/forecast.json --out out`.

## 8. Use of AI, data and thanks

The grade and the text were made with AI agents under the direction of the publisher: Claude Code (model claude-mythos-5-2) for the code, the analysis and the text; a second AI system in Antigravity CLI for a review of the text.

This work has made use of data from the European Space Agency (ESA) mission Gaia (https://www.cosmos.esa.int/gaia), processed by the Gaia Data Processing and Analysis Consortium (DPAC, https://www.cosmos.esa.int/web/gaia/dpac/consortium). Funding for the DPAC has been provided by national institutions, in particular the institutions participating in the Gaia Multilateral Agreement. The DR4 tables were read from the Gaia mirror of the Astronomisches Rechen-Institut, Heidelberg. The pair catalogue of the forecast is from El-Badry, Rix and Heintz (2021, MNRAS, doi:10.1093/mnras/stab323).

## References

- The forecast: SCI publication `sha256:7f59fa76adb4d6502e6684d469d7ab3ebe0501b0aa0b6e9be244186d43d3782c`, https://sciscape.io/p/7f59fa76adb4d6502e6684d469d7ab3ebe0501b0aa0b6e9be244186d43d3782c.
- ESA and DPAC 2026, Gaia Data Release 4 documentation, release 1.0, https://gea.esac.esa.int/archive/documentation/GDR4/ (data model of all_source_flags, read on 2 December 2026).
- ESA 2026, Gaia DR4 known issues, https://www.cosmos.esa.int/web/gaia/dr4-known-issues (read on 2 December 2026).
