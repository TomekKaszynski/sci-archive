# Signed before Gaia's fourth data release: fast wide binaries will receive the astrometric-binary flag at least four times as often as slow wide binaries

Signed on 2 December 2026, before the Gaia DR4 archive opened at 11:00 UTC. No DR4 data was used.

## 1. Summary

A wide binary is a pair of stars that orbit each other at a separation of thousands of astronomical units (AU). Gaia measures how each star moves across the sky. The difference between the two motions gives the relative velocity of the pair.

The scaled velocity $\tilde v$ is this relative velocity divided by the velocity of a circular Newtonian orbit at the measured separation. For Newtonian gravity and correct masses, a bound pair of two stars cannot have $\tilde v$ above the square root of 2 (1.414), and it is rarely above 1.2.

In Gaia DR3 (34 months of data), 7.4% of 8,573 selected wide binaries within 200 parsecs have $\tilde v$ from 1.2 to 2.5. This paper calls them **fast pairs**. Pittordis and Sutherland (2019) found this tail of fast pairs in Gaia DR2. The usual explanation is an unseen companion: one star of the pair has a close third star that Gaia did not resolve, and the pull of this third star changes the measured motion. All tests of gravity with wide binaries depend on the number of such unseen companions. Until now this number was a model parameter. Gaia DR4 (66 months) can show a large part of the companions star by star.

DR4 assigns a flag to each star that shows the signs of an unseen companion (`gaia_source.non_single_star`; bit 0, decimal value 1, is the astrometric flag). This paper predicts how often the fast pairs and the slow pairs of a fixed list receive this flag.

**Groups of the fixed list (8,573 pairs, 17,146 stars), by DR3 scaled velocity:**

| Group | Scaled velocity | Pairs |
| --- | --- | --- |
| core (slow pairs) | below 0.8 | 6,158 |
| mid | 0.8 to 1.2 | 1,767 |
| low | 1.2 to 1.414 | 275 |
| high | 1.414 to 2.5 | 361 |
| tail (fast pairs) = low + high | 1.2 to 2.5 | 636 |
| above (in no group) | 2.5 and more | 12 |

**Sealed claims.** "Astrometric flag" means: bit 0 of `non_single_star` is set in DR4 for at least one star of the pair. "Any flag" means: one of bits 0, 1, 2 (astrometric, spectroscopic, eclipsing) is set for at least one star of the pair. The exact rules are in section 6.

| ID | Claim | Confidence | Point estimate |
| --- | --- | --- | --- |
| C1 | The astrometric-flag rate of tail pairs is at least 4.0 times the rate of core pairs. | 87% | ratio 11 (80% interval 3.7 to 24) |
| C2 | The astrometric-flag rate of tail pairs is between 7% and 31%. | 80% | 16% |
| C3 | The astrometric-flag rate of core pairs is between 0.4% and 5.5%. | 80% | 1.4% |
| C4 | The astrometric-flag rate of high pairs is at least 1.2 times the rate of low pairs. | 80% | ratio 1.8 |
| C5 | For pairs where both stars have DR3 RUWE below 1.1 (no sign of a companion in DR3; 299 tail pairs, 4,142 core pairs), the tail rate is at least 3.0 times the core rate. | 80% | ratio 10 |
| C6 | The any-flag rate of tail pairs is at least 2.0 times the rate of core pairs. | 85% | ratio 5.4 (tail 20%, core 3.7%) |
| C7 | After the removal of every pair with any flag, tail pairs are still at least 5.0% of the remaining pairs. The value before removal is 7.42%. | 85% | 6.2% |
| C8a | Of the 100 pairs with the highest published score, at least 20% receive the astrometric flag. | 85% | 35% |
| C8b | The published score has an area under the ROC curve (AUC) of at least 0.70 for the astrometric flag. | 75% | 0.78 |

Two baselines for the scoring: B0, the flag does not depend on the velocity (ratio 1); B1, the backtest repeats without change (tail 5.5%, core 0.39%, ratio 14).

![Backtest and forecast](files/figures/fig1_backtest_and_forecast.png)

*Figure 1. Left: the backtest. Pairs with no sign of a companion in DR2, and the share to which DR3 assigned the astrometric flag, for four ranges of the scaled velocity. Right: the forecast for DR4 with 80% intervals. The interval of the first group is sealed (C3). The values of the other three groups are expectations and are not sealed; C2 seals the rate of the last two groups together.*

## 2. Why this forecast is useful

Tests that find Newtonian gravity (Pittordis and Sutherland 2023; Banik et al. 2024; Pittordis, Sutherland and Shepherd 2025) and tests that find an anomaly at low acceleration (Chae 2023, 2024; Hernandez 2023; Chae and Yoon 2026) use almost the same Gaia data. They disagree about how many unseen companions remain in a selected sample and about the model for them. Clarke (2020) and Belokurov et al. (2020) showed that unseen companions can cause the fast pairs. Manchanda, Sutherland and Pittordis (2023) simulated how future data can find them.

The forecast separates two cases:

- If unseen companions cause most fast pairs, the DR4 flag rate must rise steeply with the scaled velocity (C1, C4, C5).
- If most fast pairs have another cause (pairs that are not bound, measurement errors, or dynamics that are not Newtonian), the flag rate depends only weakly on the velocity, and the ratio in C1 is near 1 to 2.

Claim C7 is a second statement: the DR4 flags will find only a part of the companions. In a Monte Carlo model made for this paper, about half of the fast pairs have a companion with an orbital period above 40 years. A data span of 66 months shows few of these. An analyst who removes only the flagged stars will keep a sample in which fast pairs are at least five times as frequent as two-body Newtonian orbits permit (0.5% to 0.9%, section 4).

## 3. The fixed sample

Source: the catalogue of El-Badry, Rix and Heintz (2021), made from Gaia EDR3 (Gaia Collaboration, Brown et al. 2021), 1,817,594 candidate pairs (Zenodo record 4435257, file `all_columns_catalog.fits.gz`). Script: `files/code/step2_wb_build.py`.

Selection of the base sample (11,874 pairs):

- both stars on the main sequence (`binary_type = MSMS`), chance-alignment value `R_chance_align` below 0.1;
- both parallaxes above 5 mas (distance below 200 pc);
- projected separation 2,000 to 30,000 AU and angular separation of 5 arcseconds or more;
- both stars with G magnitude 5 to 17 and absolute magnitude $M_G$ 2.0 to 15.5.

Scaled velocity. The relative velocity comes from the proper-motion difference and the weighted mean parallax of the two stars. A correction for perspective (El-Badry 2019) uses the Gaia DR2 radial velocity when the catalogue has one (60% of pairs). The circular velocity is $29.78\ \mathrm{km\,s^{-1}} \sqrt{(m_1+m_2)/s}$, with masses in solar masses and the projected separation $s$ in AU. Each mass comes from $M_G$ through the main-sequence table of E. Mamajek (version 2022.04.16; Pecaut and Mamajek 2013). The error $\sigma$ of the scaled velocity comes from the proper-motion errors and a term for the radial velocity that is not known.

The same calculation was done two times: with EDR3/DR3 astrometry ($\tilde v_3$) and with DR2 astrometry ($\tilde v_2$, from the DR2 columns of the catalogue).

RUWE (renormalised unit weight error; Lindegren et al. 2021) shows how badly the model of a single star fits the Gaia positions. A value near 1.0 is a good fit. A value above 1.4 is the usual sign of an unseen companion (Belokurov et al. 2020).

**Forecast sample (no sign of a companion in DR3): 8,573 pairs.** Both stars have DR3 RUWE below 1.4, DR3 `non_single_star` = 0, `ipd_frac_multi_peak` of 2 or less and `ipd_gof_harmonic_amplitude` below 0.1, and $\sigma(\tilde v_3)$ is below 0.25. Medians: distance 148 pc, separation 4,175 AU, G = 14.1. The list is `files/data/forecast_pairs.csv` with the group, the score and the score rank of each pair.

**Backtest sample (no sign of a companion in DR2): 7,389 pairs.** Both stars have DR2 RUWE below 1.4 and $\sigma(\tilde v_2)$ is below 0.25. The list is `files/data/backtest_pairs.csv`.

## 4. Backtest: from DR2 (22 months) to DR3 (34 months)

Question of the backtest: for pairs with no sign of a companion in DR2, did DR3 assign the flag to the fast pairs more often? The velocity uses only DR2 astrometry. The outcome is the DR3 flag. Script: `files/code/step5_final.py`; full output: `files/results/step5_output.txt`.

| DR2 scaled velocity | Pairs | DR3 astrometric flag (bit 0) | DR3 any flag (bits 0 to 2) |
| --- | --- | --- | --- |
| core, below 0.8 | 4,893 | 19 (0.39%) | 87 (1.78%) |
| mid, 0.8 to 1.2 | 1,671 | 8 (0.48%) | 46 (2.75%) |
| low, 1.2 to 1.414 | 347 | 9 (2.59%) | 26 (7.49%) |
| high, 1.414 to 2.5 | 439 | 34 (7.74%) | 44 (10.02%) |
| above, 2.5 and more | 39 | 14 (35.9%) | 17 (43.6%) |
| all | 7,389 | 84 (1.14%) | 220 (2.98%) |
| tail = low + high | 786 | 43 (5.47%) | 70 (8.91%) |

Ratio tail to core: 14.1 for the astrometric flag (80% interval 10.0 to 20.2) and 5.0 for any flag (4.1 to 6.1). The intervals come from Jeffreys posteriors of the two rates.

Checks:

1. **Reproduction from the public archive.** The grading script (`files/code/grade.py`) was run on this step. It mapped the DR2 identifiers to DR3 through `gaiadr3.dr2_neighbourhood` and read `gaiadr3.gaia_source.non_single_star` from the mirror at ARI Heidelberg. All 14,778 stars were found. The counts of the groups core, mid, low, high and tail are the same as in the table (`files/results/grade_dr3_test_output.txt`).
2. **Precise velocities only** ($\sigma(\tilde v_2)$ below 0.10): tail 19 of 222 (8.6%), core 9 of 1,838 (0.49%), ratio 17.5 (80% interval 10.5 to 29).
3. **Brightness and distance.** The forecast sample is fainter than the backtest sample. The median G of the brighter star is 12.1 against 11.5 for core pairs and 12.3 against 11.2 for tail pairs. A logistic model with the group, the G magnitude of the two stars and the distance gives a ratio of 13.6 for the brightness and distance mix of the forecast sample.
4. **Look-ahead in the catalogue.** The catalogue keeps only pairs whose EDR3 proper motions are consistent with a bound orbit. A pair that was fast in DR2 and stayed very fast in EDR3 is therefore absent, and this can raise the backtest rate for the fastest pairs. Without the pairs at $\tilde v_2$ of 2.0 to 2.5 the tail rate is 27 of 691 (3.9%) and the ratio is 10.1 (6.9 to 14.8). For pairs that are fast in the two releases against pairs that are slow in the two releases, the rates are 26 of 497 (5.2%) and 13 of 4,572 (0.28%).
5. **Partly resolved pairs.** Without the pairs that fail the DR3 image cuts of the forecast sample, the rates are 41 of 694 (5.9%) and 18 of 4,689 (0.38%), ratio 15.4.
6. **No sign in the earlier release.** For pairs where both stars had DR2 RUWE below 1.1: tail 12 of 322 (3.7%), core 4 of 2,544 (0.16%), ratio 23.7 (11.7 to 50).
7. **Chance alignments.** With `R_chance_align` below 0.01: tail 40 of 761 (5.3%), core 19 of 4,840 (0.39%).
8. **Newtonian expectation.** A Monte Carlo of two-body orbits with random orientation and phase gives 0.5% to 0.9% of pairs above 1.2 and none above 1.414, for three eccentricity laws (`files/code/step6_newton_mc.py`). The forecast sample has 7.42% from 1.2 to 2.5 and 4.2% from 1.414 to 2.5.
9. **RUWE and the DR3 solutions.** All 313 stars of the base sample that have the DR3 astrometric flag have DR3 RUWE of 1.4 or more. The DR3 astrometric processing selected its input stars with RUWE above 1.4 (Halbwachs et al. 2023; Gaia Collaboration, Arenou et al. 2023). Of the backtest pairs in which a star reached DR3 RUWE of 1.4 or more, DR3 assigned the astrometric flag to 23% in the tail (43 of 185) and to 9% in the core (19 of 216).

**Pair score.** A logistic model was fitted to the backtest sample. Its outcome is "any DR3 flag or DR3 RUWE of 1.4 or more for a star", because this outcome has more events than the astrometric flag. Inputs: the scaled velocity (limited to 2.5) and its square, the rank of the larger RUWE of the two stars inside the sample, the G magnitude of the two stars and the separation. In a 5-fold test on held-out pairs the score has an AUC of 0.87 for the DR3 astrometric flag (the velocity alone: 0.82). Of the 100 held-out pairs with the highest score, 22% have the flag (all backtest pairs: 1.14%). The same model with DR3 inputs gives the score in `forecast_pairs.csv`.

## 5. From the backtest to DR4 numbers

The backtest gives the direction and the size of the ratio. It does not give the DR4 rates, for three reasons.

1. The step in data span is larger (34 to 66 months, against 22 to 34 months). The signal of a constant acceleration in the positions grows with about the square of the span. Penoyre, Belokurov and Evans (2022) show that the astrometric sign of a binary grows or stays constant when the span becomes longer.
2. The forecast sample is selected more strictly than the backtest sample, so the companions that remain are harder to find.
3. The DR4 rules that accept a companion solution are not public. ESA expects 3,365,947 rows in `nss_acceleration_astro` (DR3: 338,215) and 5,901,111 rows in `nss_two_body_orbit` (DR3: 443,205). I could not confirm from a primary source whether the DR4 astrometric processing still selects its input stars by RUWE. The claims are written to hold in the two cases.

Three estimates were made for the astrometric flag. They are not independent measurements. Estimates B and C come from AI systems. Each system received the same backtest tables and my first scaling argument (a factor of 1.52 from the logarithm of the data span, which both rejected). It did not receive the numbers of the other estimates. I use the three estimates to set the centres and the widths of the sealed intervals.

| Estimate | Tail pairs | Core pairs | Ratio |
| --- | --- | --- | --- |
| B1: the backtest repeats without change | 5.5% | 0.39% | 14 |
| A: star budget (this paper, see below) | 16% (8% to 30%) | 1.5% (0.5% to 4.5%) | about 10 |
| B: Monte Carlo of unseen companions with line fits over 22, 34 and 66 months (Claude sub-agent) | 11% (5% to 25%); 9%, 13%, 19% for a strict, a middle and an open pipeline | 0.8% (0.3% to 2.0%) | 13 (5 to 38) |
| C: review by a second AI system (Antigravity CLI) | 25% (15% to 37%); after a second look 18% | 4.2% (2.0% to 8.0%); after a second look 2.0% | 6.0 (3.8 to 9.5); after a second look 9 |
| **Sealed (C1 to C3)** | **16% (7% to 31%)** | **1.4% (0.4% to 5.5%)** | **11 (3.7 to 24); at least 4** |

Estimate A in short. In DR3, 10.8% of the 23,748 stars of the base sample have RUWE of 1.4 or more and 1.32% have the astrometric flag. I assume that DR4 assigns the flag to 3% to 6% of these stars. Most new flags then go to stars that had a high RUWE in DR3, and these stars are not in the forecast sample. This leaves new flags for about 0.5% to 4.5% of the core pairs. For the tail, the backtest shows that 26% of the pairs received a DR3 flag or a DR3 RUWE of 1.4 or more (34% for precise velocities). I assume that DR4 turns 45% to 75% of such cases into an astrometric solution (DR3: 23%).

Notes. The Monte Carlo of estimate B gives the backtest rates at about 0.8 of the measured values, so its tail value was moved up for the sealed point. The bundle contains the description and the results of this Monte Carlo (`files/reviews/independent_estimates.md`). It does not contain its code. Estimate C assumes that DR4 processes all nearby stars without a RUWE gate. I could not confirm this. The three estimates agree on the direction. They disagree most on the core rate, and this is why the interval of the ratio is wide. Short-period companions with a small astrometric signal do not change the measured velocity, so they are as frequent in core pairs as in tail pairs. If DR4 finds many of them, the core rate rises and the ratio falls.

For C7, the same Monte Carlo gives these periods for the companions of the fast pairs of the forecast sample: 4% of the fast pairs have a companion with a period below 3 years, 7% with 3 to 10 years, 10% with 10 to 20 years, 13% with 20 to 40 years, 17% with 40 to 100 years, 31% with more than 100 years, and 18% have no companion (measurement error or pairs that are not bound). The DR4 data span reaches the periods of 3 to 40 years well and the longer periods badly.

## 6. How to grade

The archive for the grade is the ESA Gaia Archive (https://gea.esac.esa.int/archive/). Tables and columns have the names of the ESA draft data model for DR4 (June 2026). If a name is different in the release, use the table or column that replaces it.

**Step 1. Find each star in DR4.** Upload the 17,146 DR3 identifiers of `files/data/forecast_pairs.csv` as a user table `stars` with one column `dr3_source_id`.

```sql
SELECT s.dr3_source_id, n.source_id AS dr4_source_id, n.angular_distance, n.magnitude_difference
FROM tap_upload.stars AS s
JOIN gaiadr4.dr3_neighbourhood AS n ON n.dr3_source_id = s.dr3_source_id
```

For each `dr3_source_id` keep the row with the smallest `angular_distance`. There is no upper limit for the distance. If two rows are equal, keep the row with the smallest absolute `magnitude_difference` (an empty value loses), then the row with the smallest DR4 `source_id`. Do not use the DR3 identifier directly as a DR4 identifier.

**Step 2. Read the flag.**

```sql
SELECT source_id, non_single_star, ruwe, astrometry_origin
FROM gaiadr4.gaia_source
WHERE source_id IN ( ...the dr4_source_id values of step 1... )
```

**Step 3. Rules.**

1. A pair is gradable if both stars have a row in step 1 and a row in step 2. All rates use gradable pairs only. Report the number of gradable pairs.
2. Astrometric flag of a pair: `MOD(non_single_star, 2) = 1` for at least one star (bit 0, decimal value 1). Any flag of a pair: `MOD(non_single_star, 8) > 0` for at least one star (bits 0, 1, 2; decimal values 1, 2, 4). An empty value counts as 0. Bit 3 (decimal value 8, resolved astrometric binaries) is in no sealed claim.
3. The group of a pair is the value of the column `group` of the fixed file: `core`, `mid`, `low`, `high`. The tail is `low` plus `high`. Pairs with `above` are in no group. (The limits are 0.8, 1.2, 1.41421 and 2.5 of `scaled_velocity_dr3` before rounding; the lower limit is included.)
4. Rate of a group = flagged gradable pairs divided by gradable pairs of the group.
5. Ratio = rate of the first group divided by rate of the second group. If the second group has 0 flagged pairs, its rate is 0.5 divided by its number of gradable pairs. If the first group has 0 flagged pairs, the ratio is 0.
6. The limits of all intervals and thresholds are included (C2 is true for a rate of exactly 7%).
7. C5 uses the pairs with `no_hint_subsample` = 1 in the fixed file (5,555 pairs).
8. C7: remove all gradable pairs with any flag, in all groups and also in `above`. The value is the number of tail pairs that remain divided by the number of all pairs that remain.
9. C8a uses the gradable pairs with `score_rank` 1 to 100. A pair that is not gradable is not replaced by the pair with rank 101. C8b is the probability that a gradable pair with the astrometric flag has a smaller `score_rank` than a gradable pair without it (the AUC; all ranks are different).
10. If the release defines the astrometric bit differently from the draft data model, use the bit that the release documentation defines for astrometric binaries. If the column does not exist, C1 to C5 and C8 use this rule in its place: a star has the astrometric flag if it is in `nss_acceleration_astro`, `nss_vim_fl` or `nss_multiple_orbits`, or in `nss_two_body_orbit` with a solution type that contains "Orbital" or "Astro" (capital or small letters); C6 and C7 are then not gradable. The bright-star supplement tables are not used.
11. The grade uses the first public version of the DR4 tables. If this text leaves a case open, the behaviour of `grade.py` decides.

The script `files/code/grade.py` does steps 1 to 3 and prints TRUE or FALSE for each claim. It sends the identifiers in blocks of 400 and needs no upload. It was tested on the DR2 to DR3 step (section 4, check 1) and with random flags.

## 7. What shows that the forecast is wrong

- C1 is false if the ratio is below 4. A ratio below 2 also contradicts the statement that unseen companions with periods below about 40 years cause a large part of the fast pairs. I give a ratio below 2 a probability of 3%.
- A tail rate below 7% means that DR4 accepts fewer solutions than I assumed, or that the fast pairs of the forecast sample have mostly companions with very long periods. A tail rate above 31% means a more open DR4 pipeline than I assumed.
- C7 is false if the flags remove so many fast pairs that their share falls below 5.0%. This needs an any-flag rate of the tail of about 35% or more.
- Most likely to fail: the absolute rates (C2, C3), because the acceptance rules of DR4 are not public. Then the ratio claims can be true while a rate claim is false. Second most likely: C8b, if many core pairs receive flags that do not follow the DR3 RUWE.

## 8. What I did not seal, and why

- **A flag with the DR4 RUWE.** DR4 computes RUWE more accurately and for a model with six parameters. RUWE is empty for stars whose astrometry in `gaia_source` comes from a non-single-star table (for `nss_acceleration_astro` only when the solution is not a jerk solution). A fixed limit of 1.4 has no tested meaning in DR4. Guerriero, Penoyre and Brown (2025) predict that the limit for good single-star fits falls to 1.15.
- **New neighbours within 4 arcseconds.** Background stars would be counted, and this lowers every ratio.
- **A test with the change of proper motion from DR3 (epoch J2016.0) to DR4 (epoch J2017.5).** It does not depend on the DR4 acceptance rules. But I have no tested noise model for this change, and the DR4 proper motion of a star with a non-single-star solution comes from another model. The Monte Carlo expects that about three quarters of the fast pairs stay fast when the velocity is computed again with DR4 proper motions. This is not sealed.
- **Bit 3 (resolved astrometric binaries).** It is new and has no backtest. I expect that after the removal of all pairs with a value of `non_single_star` above 0, tail pairs are still at least 4.5% of the remaining pairs (confidence 70%, not sealed).
- **A scaling of the backtest rate with the logarithm of the data span.** Both AI reviews showed that it is not valid.

Expectations that are not sealed: mid pairs 2.0% (0.6% to 7%); low pairs 11% (4.5% to 23%); high pairs 20% (9% to 37%); any flag: tail 20% (10% to 36%), core 3.7% (1.2% to 9%); in the subsample with $\sigma(\tilde v_3)$ below 0.10 the tail rate is not lower than in the full sample.

## 9. What the result makes possible

1. A measured value, in place of a model parameter, for the share of fast pairs that have a companion with a period below about 40 years. Models of unseen companions in gravity tests can be compared with it.
2. A list of the fast pairs to which DR4 assigns no flag. These pairs are the best targets for high-resolution imaging and radial-velocity work.
3. A test of the score: if C8 is true, the DR3 columns alone can rank pairs by their risk of an unseen companion, also for samples that DR4 does not reach.

Hypothesis for later work (not sealed; it follows from the periods of the Monte Carlo in section 5): more than 40% of the fast pairs without a DR4 flag have a companion that high-resolution imaging can show at a separation of 0.05 to 1.5 arcseconds.

## 10. Limits

- The backtest step is not the same experiment as the forecast step. DR3 also improved the astrometry of bright stars, and the two samples are selected with different columns.
- An unseen companion adds mass and little light. The mass from the G magnitude is then too low and the scaled velocity too high, by a factor of up to about 1.3.
- DR3 radial velocities were not used for the perspective correction. Pairs without a radial velocity have a larger error term.
- The proper-motion frame of bright EDR3 stars has a small bias (Cantat-Gaudin and Brandt 2021). It was not corrected. Pairs with one star on each side of G = 13 have a tail share of 7.7%; the other pairs have 7.2%.
- The formal parallax errors of EDR3 are too small by up to 30% for isolated stars (El-Badry, Rix and Heintz 2021). The proper-motion errors can be too small in a similar way. They were not increased.
- The catalogue cut on bound orbits removes most pairs above $\tilde v_3$ of about 2 to 2.5. The 12 pairs above 2.5 are in the file but in no claim except C7 and C8.
- The sealed rates are a judgement from three estimates. The Monte Carlo of estimate B was tuned to the backtest tables with six parameters. Its code is not in the bundle, so a reader cannot run it again. The statements about companion periods (sections 2 and 5) and the size of C7 depend on it.

## 11. Files

| File | Content |
| --- | --- |
| `files/forecast.json` | The sealed claims in machine-readable form |
| `files/data/forecast_pairs.csv` | The 8,573 pairs of the forecast sample: DR3 identifiers, scaled velocity, group, subsamples, score, rank |
| `files/data/backtest_pairs.csv` | The 7,389 pairs of the backtest sample with the DR3 outcome |
| `files/data/pairs_sample.csv` | The 11,874 pairs of the base sample with all inputs |
| `files/data/dr3_source.csv` | DR3 flag and other DR3 columns for the 23,748 stars |
| `files/code/step2_wb_build.py` | Builds the base sample from the catalogue |
| `files/code/step3_fetch_dr3_flags.py` | Reads the DR3 columns from the ARI mirror |
| `files/code/step5_final.py` | Backtest tables, checks, score, and the two pair lists |
| `files/code/step6_newton_mc.py` | Newtonian expectation |
| `files/code/grade.py` | Grading script |
| `files/code/make_figure.py` | Figure 1 |
| `files/results/` | Printed output of the scripts |
| `files/reviews/independent_estimates.md` | The AI estimates and reviews (description and results, no code), and what was changed after them |
| `files/SHA256SUMS.txt` | SHA-256 digest of each file under `files/` |

To run again: `python -I files/code/step5_final.py files/data/pairs_sample.csv files/data/dr3_source.csv out` (Python 3 with numpy). This writes the two pair lists again, byte for byte. The script `step2_wb_build.py` needs the catalogue file (SHA-256 `6d67d12bf15f6c579e4072aecbb995e8ce13f057ba1dc83115e7046d9c13bacf` for the .gz file) and the Mamajek table.

## 12. Use of AI, data and thanks

The analysis and the text were made with AI agents under the direction of the publisher: Claude Code (model claude-mythos-5-2) for the code, the analysis, estimate A, estimate B (a separate sub-agent) and the text; a second AI system in Antigravity CLI for the choice of the target, for estimate C and for a last review of the text. For each reference below, the arXiv page or the DOI record was opened, and the title and the authors were compared.

This work has made use of data from the European Space Agency (ESA) mission Gaia (https://www.cosmos.esa.int/gaia), processed by the Gaia Data Processing and Analysis Consortium (DPAC, https://www.cosmos.esa.int/web/gaia/dpac/consortium). Funding for the DPAC has been provided by national institutions, in particular the institutions participating in the Gaia Multilateral Agreement. The DR3 tables were read from the Gaia mirror of the Astronomisches Rechen-Institut, Heidelberg (https://gaia.ari.uni-heidelberg.de/tap). The pair catalogue is from El-Badry, Rix and Heintz (2021).

## References

- Banik, I., et al. 2024, MNRAS, doi:10.1093/mnras/stad3393 (arXiv:2311.03436). Strong constraints on the gravitational law from Gaia DR3 wide binaries.
- Belokurov, V., et al. 2020, MNRAS, doi:10.1093/mnras/staa1522 (arXiv:2003.05467). Unresolved stellar companions with Gaia DR2 astrometry.
- Cantat-Gaudin, T., and Brandt, T. D. 2021, A&A, doi:10.1051/0004-6361/202140807. Characterizing and correcting the proper motion bias of the bright Gaia EDR3 sources.
- Chae, K.-H. 2023, ApJ, doi:10.3847/1538-4357/ace101 (arXiv:2305.04613). Breakdown of the Newton-Einstein standard gravity at low acceleration in internal dynamics of wide binary stars.
- Chae, K.-H. 2024, arXiv:2309.10404. Robust evidence for the breakdown of standard gravity at low acceleration from statistically pure binaries free of hidden companions.
- Chae, K.-H., and Yoon, Y. 2026, arXiv:2607.14450. Revisiting data quality control and multiple-star modeling in wide binary gravity tests: confirmation of MOND-type gravitational anomaly at low acceleration.
- Clarke, C. J. 2020, MNRAS Letters 491, L72, doi:10.1093/mnrasl/slz161. The distribution of relative proper motions of wide binaries in Gaia DR2: MOND or multiplicity?
- El-Badry, K. 2019, MNRAS, doi:10.1093/mnras/sty3109 (arXiv:1810.13397). The geometric challenge of testing gravity with wide binaries.
- El-Badry, K., Rix, H.-W., and Heintz, T. M. 2021, MNRAS, doi:10.1093/mnras/stab323 (arXiv:2101.05282). A million binaries from Gaia eDR3. Catalogue: Zenodo, doi:10.5281/zenodo.4435257.
- ESA 2026, Gaia Data Release 4: contents, expected table sizes and draft data model, https://www.cosmos.esa.int/web/gaia/dr4 (read on 1 and 2 December 2026).
- Gaia Collaboration, Arenou, F., et al. 2023, A&A, doi:10.1051/0004-6361/202243782. Gaia Data Release 3: Stellar multiplicity, a teaser for the hidden treasure.
- Gaia Collaboration, Brown, A. G. A., et al. 2021, A&A, doi:10.1051/0004-6361/202039657. Gaia Early Data Release 3: Summary of the contents and survey properties.
- Guerriero, F., Penoyre, Z., and Brown, A. G. A. 2025, arXiv:2511.02476. Nominal thresholds for good astrometric fits, and prospects for binary detectability, for the full extended Gaia mission.
- Halbwachs, J.-L., et al. 2023, A&A, doi:10.1051/0004-6361/202243969. Gaia Data Release 3: Astrometric binary star processing.
- Hernandez, X. 2023, MNRAS, doi:10.1093/mnras/stad2306 (arXiv:2304.07322). Internal kinematics of Gaia DR3 wide binaries: anomalous behaviour in the low acceleration regime.
- Lindegren, L., et al. 2021, A&A, doi:10.1051/0004-6361/202039709. Gaia Early Data Release 3: The astrometric solution.
- Manchanda, D., Sutherland, W., and Pittordis, C. 2023, Open Journal of Astrophysics, doi:10.21105/astro.2210.07781. Wide binaries as a modified gravity test: prospects for detecting triple-system contamination.
- Pecaut, M. J., and Mamajek, E. E. 2013, ApJS 208, 9, doi:10.1088/0067-0049/208/1/9; table "A Modern Mean Dwarf Stellar Color and Effective Temperature Sequence", version 2022.04.16, http://www.pas.rochester.edu/~emamajek/EEM_dwarf_UBVIJHK_colors_Teff.txt.
- Penoyre, Z., Belokurov, V., and Evans, N. W. 2022, MNRAS, doi:10.1093/mnras/stac959 (arXiv:2111.10380). Astrometric identification of nearby binary stars I: predicted astrometric signals.
- Pittordis, C., and Sutherland, W. 2019, MNRAS, doi:10.1093/mnras/stz1898. Testing modified gravity with wide binaries in Gaia DR2.
- Pittordis, C., and Sutherland, W. 2023, Open Journal of Astrophysics, doi:10.21105/astro.2205.02846. Wide binaries from Gaia EDR3: preference for GR over MOND?
- Pittordis, C., Sutherland, W., and Shepherd, P. 2025, Open Journal of Astrophysics, doi:10.33232/001c.142887. Wide binaries from Gaia DR3: testing GR vs MOND with realistic triple modelling.
