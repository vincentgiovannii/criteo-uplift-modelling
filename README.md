# Who Should See the Ad? Uplift Modelling on 14M Users (Criteo)

An end-to-end uplift modelling project: from data cleansing and experiment validation to model comparison and a targeting recommendation.

**Question:** which users should be targeted so that advertising spend creates the most *additional* conversions?

A response model finds users who are likely to buy. An uplift model looks for users whose behaviour changes *because of* the ad. This project compares three uplift models with a response model and reports honestly when the extra complexity is not justified.

## Summary for decision makers

- **Targeting 20% of users** with the response model gives about 4.7x the incremental conversions of choosing the same number of users at random (hold-out estimate, adjusted for group imbalance).
- **Advertising works, but less than the raw numbers suggest.** The effect is about +0.10 pp after adjustment, not +0.115 pp, because the treatment group already contained slightly more likely buyers.
- **The simpler response model is enough for now.** After adjustment both rankings perform the same overall. The uplift model may help when only a small share of users (up to about 10%) is targeted, but this is not confirmed.
- **Next step:** confirm the effect in the selected group with an A/B test before scaling.

![Qini curve on the test set](images/qini_curve.png)

![Observed uplift by decile](images/uplift_by_decile.png)

## Glossary

| Term | Meaning |
|---|---|
| Uplift | How much the ad changes the chance that a user converts |
| Treatment / control | Users targeted by the ad / users held out for comparison |
| Response model | Predicts who will convert, without looking at the effect of the ad |
| S-, T-, X-Learner | Three ways to estimate uplift: one model with treatment as a feature; two separate models; two models plus extra models trained on the estimated effect |
| pp | Percentage points: from 0.2% to 0.3% is +0.1 pp |
| ITT (Intent-to-Treat) | Effect on everyone targeted, whether or not they saw the ad |
| Qini curve / normalized Qini | Shows how many extra conversions a ranking finds as more users are targeted, summarized as one score; higher is better |
| Hold-out / CV | Testing on data kept aside / repeating the test over several splits (cross-validation) |
| 95% CI | Confidence interval: a range of plausible values. If the CI of a difference contains zero, the difference is not significant |
| Bootstrap | Repeating a calculation on many resampled versions of the data to see how much the result varies |
| SRM | Sample ratio mismatch: checks whether the group sizes match the planned ratio |
| SMD | Standardized mean difference: how far apart the groups are on a feature; 0 means balanced |
| AUC | How well a model separates two groups; 0.5 is no better than guessing |
| Propensity | The chance that a user is in the treatment group, given their features |
| AIPW | Augmented inverse probability weighting: corrects the effect for differences between the groups by combining outcome predictions with propensity weights |
| Power | The chance that a test detects an effect that really exists |

## Why does the response model do so well?

Observed values per S-Learner decile (test set, not adjusted for group imbalance):

| Decile | Control | Treatment | Absolute uplift | Relative lift |
|---|---|---|---|---|
| 1 | 1.86% | 2.66% | 0.80 pp | 43% |
| 2 | 0.148% | 0.194% | 0.047 pp | 32% |
| 3 | 0.040% | 0.064% | 0.024 pp | 61% |
| All users | 0.194% | 0.309% | 0.115 pp | 59% |

The largest absolute uplift sits with users who already convert most, while their relative lift is not above average. A likely explanation is that ranking by baseline probability therefore captures much of the same ordering as ranking by uplift. This is a hypothesis: the deciles have no confidence intervals, lower deciles have very few conversions, and the overlap between the two rankings was not measured.

## Key results

| | |
|---|---|
| Users | 13,979,592 (85% treatment, 15% control) |
| Conversion rate | 0.194% (control) to 0.309% (treatment) |
| Average effect (ITT), raw | +0.115 pp, 95% CI 0.108 to 0.122, relative lift 59% |
| Average effect (ITT), **adjusted** | **+0.102 pp**, 95% CI 0.091 to 0.113, relative lift 50% (validation and test users) |
| Effect among users who actually saw the ad | about +2.8 pp adjusted, +3.2 pp raw (ITT / 3.6% exposure rate; requires the exclusion restriction) |
| Experiment checks | SRM p = 0.999, max abs. SMD = 0.049, treatment-prediction AUC = 0.512 |

### Group imbalance

The experiment checks pass the usual rules of thumb, but the groups are not perfectly balanced. With 14 million users, an SMD of 0.049 is far larger than chance would produce. Without the ad, treated users would already convert slightly more often (predicted 0.208% vs 0.195% in control), so the raw effect is too high.

The adjusted figures use a doubly robust (AIPW) estimate that combines the conversion models with a propensity model. Weighting by that propensity model lowers the largest SMD from 0.049 to 0.005. The adjustment covers only the observed features.

### Model comparison (normalized Qini, higher is better)

| Model | Validation | CV mean | CV std | Test (hold-out) | Test (CV ensemble) |
|---|---|---|---|---|---|
| Response model (benchmark) | 0.1842 | 0.1896 | 0.0023 | 0.1876 | 0.1880 |
| S-Learner | 0.1810 | 0.1838 | 0.0031 | 0.1812 | 0.1848 |
| X-Learner | 0.1806 | 0.1745 | 0.0083 | 0.1802 | 0.1798 |
| T-Learner | 0.1531 | 0.1392 | 0.0061 | 0.1298 | 0.1352 |

- Hold-out and 5-fold cross-validation select the same uplift model (S-Learner), and their test differences are not significant.
- The S-Learner is significantly better than the T-Learner but **not significantly different** from the X-Learner or the response model. The response model scored higher in all 5 folds, but folds share training data and these scores are not adjusted for group imbalance.
- After adjustment, the top 10% of users captures about 89% of incremental conversions with the S-Learner ranking and 85% with the response model.
- With a budget for 20% of users, both rankings deliver about 2,590 incremental conversions (adjusted), 4.7 times random targeting.
- In the cost simulation, targeting a selected share beats targeting everyone at every tested cost level.

**Adjusted for group imbalance**, the small lead of the response model disappears. The adjusted score is the area above random targeting divided by the total effect (0 = random, 0.5 = upper reference), so it is not on the same scale as normalized Qini.

| Model | Test | Difference from response model (95% CI) | Validation | Difference from response model (95% CI) |
|---|---|---|---|---|
| Response model (benchmark) | 0.4448 | | 0.4351 | |
| S-Learner | 0.4437 | -0.0011 (-0.0170 to +0.0148) | 0.4362 | +0.0011 (-0.0149 to +0.0171) |
| X-Learner | 0.4395 | -0.0053 (-0.0167 to +0.0060) | 0.4374 | +0.0023 (-0.0098 to +0.0144) |
| T-Learner | 0.3227 | -0.1221 (-0.1802 to -0.0640) | 0.3573 | -0.0777 (-0.1345 to -0.0210) |

### Why the S-Learner was compared further with the response model

The S-Learner was selected as the uplift model because it scored highest among the three uplift models on validation, both in the hold-out split and in cross-validation. The X-Learner is often recommended for unequal groups such as 85:15, but it showed no advantage here:

| | S-Learner | X-Learner |
|---|---|---|
| Validation, normalized Qini | 0.1810 | 0.1806 |
| CV mean, normalized Qini | 0.1838 | 0.1745 |
| CV standard deviation | 0.0031 | 0.0083 |
| Adjusted score, validation | 0.4362 | 0.4374 |
| Adjusted score, test | 0.4437 | 0.4395 |
| Models to train | 1 | 4 |

- **Performance is a tie.** The two do not differ significantly on test. After adjustment the X-Learner is marginally ahead on validation and the S-Learner on test.
- **The S-Learner is more stable.** It scored higher than the X-Learner in all 5 folds and varied less between folds (scores not adjusted for group imbalance).
- **The S-Learner is simpler.** With similar performance, one model is easier to maintain than four.

A likely explanation is that the control group, although only 15% of users, is still large (about 2.1 million), so the X-Learner gains little from its design. Conversions are also rare (4,063 in control), which makes the per-user effects it learns from noisy. This explanation was not tested.

This does not show that the X-Learner is worse in general. All scores above use the original parameters, and tuning was tried only for the S-Learner and the response model, so a tuned X-Learner might do better.

### Recommendation
Start with the simpler response model and confirm the effect in an A/B test before investing in a more complex pipeline. If the budget covers only 5% to 10% of users, the S-Learner is worth a closer look.

## A/B test design

**Goal:** confirm that advertising adds conversions among the top 20% of users.

- **Population:** new users scored in the top 20% by the response model. Freeze the model and threshold before the test.
- **Arms:** 50% targeted, 50% held out, randomized by user.
- **Primary metric:** conversion rate per assigned user (Intent-to-Treat) in a fixed window after assignment.
- **Guardrails:** sample ratio mismatch, ad spend per user, cost per incremental conversion.
- **Sample size:** 41,621 users per arm to detect +0.20 pp (see the table below).
- **Duration:** required users divided by daily eligible users, rounded up to whole weeks, plus the conversion window.
- **Decision:** scale if the 95% CI of the effect is above zero and the value of the incremental conversions exceeds the ad cost.

Sample size per arm (two-sided z-test for two proportions, alpha 0.05, baseline 0.97%):

| Scenario | Effect to detect | Power 80% | Power 90% |
|---|---|---|---|
| Offline estimate (adjusted) | +0.46 pp | 8,681 | 11,621 |
| Lower end of its 95% CI | +0.39 pp | 11,864 | 15,882 |
| **Cautious (recommended)** | **+0.20 pp** | **41,621** | 55,718 |
| Very cautious | +0.10 pp | 158,803 | 212,591 |

Plan with the cautious scenario, because the offline estimate may not carry over to new users. The calculation is in section 7.4 of the notebook.

This test does **not** show which model is better. Comparing the two rankings would need about 10 million users per arm at a 5% budget and about 29 million at 10%. At 20% the gap is too close to zero to test in practice.

## Targeting policy (hold-out test set)

Incremental conversions when the budget covers only part of the users, adjusted for group imbalance:

| Budget (share of users) | Response model | S-Learner | Random | S-Learner minus response (95% CI) | Same difference on validation (95% CI) |
|---|---|---|---|---|---|
| 5% | 2,104 | 2,289 | 139 | +184 (+81 to +287) | +87 (-19 to +193) |
| 10% | 2,348 | 2,460 | 278 | +112 (+8 to +215) | +20 (-85 to +124) |
| 20% | 2,593 | 2,593 | 555 | 0 (-81 to +80) | +6 (-77 to +89) |
| 30% | 2,692 | 2,663 | 833 | -29 (-91 to +32) | -24 (-95 to +46) |

At 5% and 10% the S-Learner is ahead on test, but the lead shrinks on validation and its interval includes zero there. The intervals are not corrected for looking at several budgets. Treat this as a hint, not a confirmed result. The unadjusted version is in section 7.1 of the notebook.

Simulated profit, in units of conversion value, adjusted for group imbalance. `c/v` is the cost of targeting one user divided by the value of one conversion. The target share is chosen on validation and the profit is measured on test.

| c/v | Response model: target share / profit | S-Learner: target share / profit | Target everyone | S-Learner minus response (95% CI) |
|---|---|---|---|---|
| 0.0005 | 18.3% / 2,295 | 18.4% / 2,294 | 1,378 | -2 (-84 to +82) |
| 0.0010 | 12.2% / 2,059 | 12.4% / 2,101 | -20 | +42 (-60 to +144) |
| 0.0015 | 9.6% / 1,953 | 11.7% / 1,989 | -1,418 | +36 (-70 to +141) |
| 0.0020 | 5.9% / 1,859 | 7.4% / 2,014 | -2,816 | +155 (+50 to +261) |
| 0.0030 | 5.9% / 1,694 | 4.8% / 1,835 | -5,612 | +141 (+34 to +248) |

Higher costs generally mean a smaller share worth targeting. At the two highest cost levels the S-Learner earns more on test, in line with the small-budget result above. This is also a hint rather than a confirmed result: the intervals treat the chosen shares as fixed and are not corrected for several comparisons. The unadjusted simulation is at the start of section 7 of the notebook.

### Cost assumption

The simulation charges a cost for every **targeted** user, although only 3.6% of the treatment group saw an ad. If cost is paid per impression, the real cost per targeted user is different and the profit and optimal share would change.

## Hyperparameter tuning

A random search (current setting plus 15 candidates) was run on a 2 million row sample of the training set. Early stopping decides the number of trees, with a limit of 5,000 that no reported model reached. The best setting of each model was then retrained on the full training set.

| Model (validation normalized Qini) | Original | Tuned |
|---|---|---|
| Response model | 0.1842 | 0.1850 |
| S-Learner | 0.1810 | 0.1819 |

Tuning brings only small gains (+0.001 for both models), although the tuned S-Learner uses 4,021 trees instead of 441. After adjusting for group imbalance, neither tuned model differs significantly from the original response model on validation. Scores from the search itself (up to 0.197) come from a smaller, different subset and are not comparable with this table. All other results in this README use the original parameters.

## Calibration (validation set)

![Calibration of predicted conversion probabilities](images/calibration.png)

| Arm | Observed rate | S-Learner mean prediction | T-Learner mean prediction |
|---|---|---|---|
| Control | 0.194% | 0.199% | 0.198% |
| Treatment | 0.309% | 0.307% | 0.307% |

Predictions follow the diagonal closely where conversion probability is higher. In the low-probability groups, especially in control, observed rates are noisy because there are very few conversions. Validation data was also used for early stopping, so this check may be somewhat optimistic.

## Approach

1. **Data understanding and cleansing:** types, missing values, duplicates, ranges and skewness, memory optimization.
2. **EDA:** treatment groups, feature distributions, correlations, uplift by feature segment, sanity checks.
3. **Experiment validation:** sample ratio mismatch, covariate balance (SMD), classifier two-sample test.
4. **Modelling:** S-, T- and X-Learner with LightGBM, plus a response model trained on control only.
5. **Evaluation:** Qini curve, normalized Qini, random-ranking noise band, paired bootstrap, uplift by decile, calibration, a random hyperparameter search, and an adjustment for group imbalance (AIPW).
6. **Validation schemes:** hold-out 60/20/20 and 5-fold cross-validation, judged on the same test set.
7. **Targeting policy:** simulated profit (share chosen on validation, measured on test), a fixed-budget scenario, and the A/B test sample size.

### Design decisions
- `visit` and `exposure` are used only for EDA. They happen after treatment, so they are removed before modelling to avoid leakage.
- Duplicated rows are kept: there is no user ID, so identical rows may be different users.
- No resampling: conversion is rare, and resampling would distort predicted probabilities.
- The test set is used only for final reporting. Model selection and the targeting share use validation or cross-validation.

## Repository structure

```
.
├── Uplift_Modelling.ipynb      # full analysis
├── README.md
├── requirements.txt
├── images/                     # figures used in this README
├── criteo-uplift-v2.1.csv      # dataset, 3.2 GB; download it yourself, do not commit
└── artifacts/                  # created by the notebook (uplift models, results.md)
```

## How to run

1. Download **Criteo Uplift Modeling Dataset (v2.1)** from Kaggle and save it as `criteo-uplift-v2.1.csv` in the project root, next to the notebook.
2. Create an environment and install the dependencies:
   ```bash
   python -m venv .venv
   source .venv/bin/activate        # Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```
3. Open `Uplift_Modelling.ipynb` and choose **Restart & Run All**.

Notes:
- The dataset has about 14 million rows, so the notebook needs a lot of memory (16 GB of RAM or more is recommended).
- The cross-validation section trains every model five more times and takes much longer than the hold-out part.
- Seeds are fixed (`SEED = 42`), so results are reproducible on the same library versions.

## Limitations

- Effects are **Intent-to-Treat**: only 3.6% of the treatment group was actually exposed to the ad.
- The groups are slightly imbalanced. The adjustment covers only the observed features, and the normalized Qini scores, Qini curve and decile table are unadjusted.
- Features are anonymized, so results cannot be translated into customer profiles.
- Ad cost and conversion value are assumptions; Criteo provides neither.
- There is no user ID or timestamp: duplicates cannot be traced, and no time-based split is possible. 14.6% of test rows are identical to a training row.
- Validation is reused for early stopping, model selection and choosing the targeting share.
- The bootstrap reflects test-sampling noise only, not retraining variability.
- The effect among exposed users assumes that targeted-but-unexposed users are unaffected, and exposure is not randomized.

## Possible next steps
- Tune the X- and T-Learner too, and repeat the search with more candidates.
- Use `visit` as a second outcome, since it is far more frequent than conversion.
- Add cross-fitting.
- Test the S-Learner against the response model for small budgets on new data.

## Data source
Criteo Uplift Modeling Dataset (Diemert et al., 2018, *A Large Scale Benchmark for Uplift Modeling*). Check the license on the dataset's source page before redistributing any data.
