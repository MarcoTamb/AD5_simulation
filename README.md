# EPSO AD5 2026 Competition Simulator

An interactive, 100% client-side psychometric simulator for exploring pass rates, score distributions, selective Part 2 attrition, essay-marking cutoffs, and Reserve List probabilities for the **EPSO AD5 2026** generalists competition.

> **Simplest way to use the app:** Open the hosted GitHub Pages app directly in your browser at **[https://marcotamb.github.io/AD5_simulation/](https://marcotamb.github.io/AD5_simulation/)** — no installation, account, or setup required.

---

## Table of Contents

### For Candidates & Non-Coders
1. [How to Use the Simulator](#how-to-use-the-simulator)
2. [Official EPSO AD5 2026 Constants & Scoring Formulas](#official-epso-ad5-2026-constants--scoring-formulas)
3. [Built-In Scenario Presets](#built-in-scenario-presets)
4. [The Mathematics Behind the Model](#the-mathematics-behind-the-model)
   - [4.1 4PL Item Response Theory (IRT) & Bidimensional Num+Abs](#41-4pl-item-response-theory-irt--bidimensional-numabs)
   - [4.2 Exact Poisson-Binomial Conditional Score Distributions](#42-exact-poisson-binomial-conditional-score-distributions)
   - [4.3 EUFTE Constructed-Response Essay Model](#43-eufte-constructed-response-essay-model)
   - [4.4 Exact 2D Part 1 Selection & Bidirectional Pass-Rate Solver](#44-exact-2d-part-1-selection--bidirectional-pass-rate-solver)
   - [4.5 Selective Part 2 Attrition (Probit No-Show Model)](#45-selective-part-2-attrition-probit-no-show-model)
   - [4.6 5×5 Latent Correlation Model, Exact PIT & Hermite Copula](#46-55-latent-correlation-model-exact-pit--hermite-copula)
   - [4.7 Cutoffs, EPSO Ex Aequo Tie-Handling, Rao-Blackwellized Odds & Percentiles](#47-cutoffs-epso-ex-aequo-tie-handling-rao-blackwellized-odds--percentiles)
5. [Sharing Scenarios with Compact URLs](#sharing-scenarios-with-compact-urls)
6. [Model Limitations & Disclaimer](#model-limitations--disclaimer)

### For Developers & Technical Reviewers
7. [Running Locally, Self-Hosting & Development Commands](#running-locally-self-hosting--development-commands)
8. [Repository Structure & Single-File Architecture](#repository-structure--single-file-architecture)
9. [Step-by-Step Code Walkthrough: Simulation Engine (`<script id="irt-engine">`)](#step-by-step-code-walkthrough-simulation-engine-script-idirt-engine)
10. [Step-by-Step Code Walkthrough: UI & Canvas Layer (`<script id="app-ui">`)](#step-by-step-code-walkthrough-ui--canvas-layer-script-idapp-ui)
11. [Automated Verification & Test Suite](#automated-verification--test-suite)
12. [License](#license)

---

## How to Use the Simulator

The easiest way to run the simulator is via the live GitHub Pages site:

**[https://marcotamb.github.io/AD5_simulation/](https://marcotamb.github.io/AD5_simulation/)**

Everything executes locally inside your browser (desktop or mobile) with zero server calls or logins. Once open, you can:

1. **Start from a Scenario Preset** at the top of the page—mix and match any **Part 1 Scenario** (pass rate and relative difficulty of Verbal vs. Num+Abs) with any **Part 2 Scenario** (attrition and Part 2 difficulty/ceiling crunch).
2. **Fine-tune any assumption** with the sliders:
   - **Section 1 (Part 1 Reasoning):** Adjust Verbal and Num+Abs means/SDs, or drag the **Joint Part 1 Pass Rate** slider directly to solve for matching means automatically. Expand **Part 1 Advanced** to inspect or adjust the latent Verbal ↔ Num+Abs correlation.
   - **Section 2 (Part 2 Sitters & Test Calibration):** Set the Part 2 no-show rate, how strongly no-shows concentrate among lower Verbal scores, and the expected mean/SD of EU Knowledge, Digital Skills, and the EUFTE essay. Per-component pass rates and mini histograms update live.
3. **Inspect Reserve List Odds & Test Your Own Scores (Section 3):**
   - Read the **Reserve List Odds by Verbal Score** table (`10/20` to `20/20`), including each score's required **Min. EUK Target** (and percentile) assuming an 85th-percentile Digital Skills score and a `7.0/10` essay.
   - Click any row—or type your own Verbal, EU Knowledge, Digital Skills, and EUFTE scores into the **Personal Score Tester**—to see whether you clear the Top `2,235` essay-marking gate and the Top `1,490` Reserve List cutoff, along with your estimated rank and percentiles.
   - Toggle the **Part 2 Score Distribution** chart between **Preliminary Ranking** and **Final Ranking** to see both passing (ranked) candidates and candidates who did not reach a component pass mark.
4. **Share your exact scenario:** The browser address bar updates automatically as you change sliders or presets so you can copy the URL directly at any time, or click **Share Scenario** in the top bar for a compact link plus a formatted text summary.

---

## Official EPSO AD5 2026 Constants & Scoring Formulas

| Parameter | Official / Model Value | Code Constant |
| :--- | :--- | :--- |
| Registered applicants | `174,382` | `CONSTANTS.REGISTERED` |
| Part 1 sitters ($`N_{\text{sit}}`$) | `75,274` (`43.2%` participation) | `CONSTANTS.N_SIT` |
| Essay-marking gate ($`N_{\text{prelim}}`$) | Top `2,235` ($`1.5 \times 1{,}490`$) | `CONSTANTS.N_PRELIM` |
| Reserve List target ($`N_{\text{RL}}`$) | `1,490` places | `CONSTANTS.N_RL` |
| Verbal Reasoning (Part 1, L1) | `20` MCQs (4 options, $`c = 0.22`$, $`d = 0.98`$), pass $`\ge 10/20`$ | `TEST_SPECS.verbal` |
| Numerical + Abstract (Part 1, L1) | Bidimensional ($`\rho_{N,A} = 0.65`$): `10` Num ($`c = 0.18, d = 0.96`$) + `10` speeded Abs ($`c = 0.17, d = 0.95`$), pass $`\ge 10/20`$ | `TEST_SPECS.na` |
| EU Knowledge (Part 2, L2) | `30` MCQs (4 options, $`c = 0.23`$, $`d = 0.98`$), pass $`\ge 15/30`$ | `TEST_SPECS.euk` |
| Digital Skills (Part 2, L2) | `40` MCQs in 30 min (speeded, $`c = 0.22`$, $`d = 0.96`$), pass $`\ge 20/40`$ | `TEST_SPECS.dig` |
| EUFTE Essay (Part 2, L2) | `0.0–10.0` (`0.5` steps, censored to `[0, 10]`, $`r_E = 0.70`$), pass $`\ge 5.0/10`$ | `CONSTANTS.ESSAY_*` |

### Exact Scoring Formulas (`/100`)

#### Preliminary Combined Score (`calcPrelimScore`)
Computed for active Part 2 sitters who passed Part 1 ($`V \ge 10`$, $`\text{NA} \ge 10`$) and reached both Part 2 MCQ pass marks ($`\text{EUK} \ge 15`$ and $`\text{Dig} \ge 20`$):

```math
\text{Prelim} = 2.0\,V + 1.0\,\text{EUK} + 0.75\,\text{Dig} \quad (\text{weights: } 40\% \text{ Verbal} / 30\% \text{ EUK} / 30\% \text{ Digital})
```

- Theoretical minimum passing Preliminary score: $`2.0(10) + 1.0(15) + 0.75(20) = 50.00`$.
- The top `2,235` eligible candidates clear the Preliminary gate and have their EUFTE essay marked.

#### Final Combined Score (`calcFinalScore`)
Computed for candidates whose essay was marked (Top `2,235`) AND who pass the essay ($`\text{EUFTE} \ge 5.0/10`$):

```math
\text{Final} = 1.75\,V + \frac{5}{6}\,\text{EUK} + 0.625\,\text{Dig} + 1.5\,\text{EUFTE} \quad (\text{weights: } 35\% \text{ Verbal} / 25\% \text{ EUK} / 25\% \text{ Digital} / 15\% \text{ EUFTE})
```

- Theoretical minimum passing Final score: $`1.75(10) + \frac{5}{6}(15) + 0.625(20) + 1.5(5.0) = 50.00`$.
- The top `1,490` candidates with a passing marked essay enter the Reserve List.

#### Exact Point Exchange Rates
- **Both stages:** `3` EU Knowledge questions = `4` Digital Skills questions (`3.0` Prelim pts / `2.5` Final pts).
- **Preliminary stage:** `1` Verbal question (`2.0` pts) = `2.00` EUK questions = `2.67` Digital questions.
- **Final stage (once past the Top `2,235` gate):** `+1.0` EUFTE point (`1.5` pts) = `+1.80` EUK questions = `+2.40` Digital questions = `+0.86` Verbal questions.

---

## Built-In Scenario Presets

Presets are split into **Part 1** and **Part 2** scopes so you can combine them freely.

### Part 1 Scenarios
All Part 1 presets use equal Verbal and Num+Abs standard deviations ($`\sigma_V = \sigma_{\text{NA}} = 3.4`$) and update Part 1 only without altering Part 2. Click **EPSO AD5 2026 Simulator** in the top navigation bar at any time to reset all sliders to the default baseline.

| Preset | $`\mu_V`$ | $`\mu_{\text{NA}}`$ | $`\sigma_V = \sigma_{\text{NA}}`$ | $`\rho_{VN}^\theta`$ | Approx. Part 1 Pass Rate | What It Represents |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Baseline (JPP, same weighting)** | `10.5` | `10.5` | `3.4` | `0.65` | `~42.6%` | Balanced Part 1 calibrated to historical EPSO JPP ~42% pass rate |
| **JPP rate & Verbal easier** | `11.5` | `9.8` | `3.4` | `0.65` | `~42.8%` | Same ~42% pass rate, but Verbal scores run higher while Num+Abs filters harder |
| **JPP rate & NA easier** | `9.8` | `11.5` | `3.4` | `0.65` | `~42.4%` | Same ~42% pass rate, but Verbal is tougher (raising the value of each Verbal point) |
| **Low pass rate** | `9.8` | `9.8` | `3.4` | `0.62` | `~33.2%` | Tougher Part 1 shrinking the Part 2 pool |
| **High pass rate** | `11.8` | `11.8` | `3.4` | `0.65` | `~59.7%` | Lenient Part 1 expanding the Part 2 pool |

### Part 2 Scenarios
All Part 2 presets share $`\rho_{\text{NS},V} = -0.36`$, $`\rho_{\text{EUK,Dig}}^\theta = 0.45`$, $`\rho_{\text{EUK},E}^\theta = 0.42`$, $`\rho_{\text{Dig},E}^\theta = 0.28`$, and $`\rho_{V,\text{P2}}^\theta = 0.45`$.

| Preset | Part 2 Attrition | EUK ($`\mu`$ / $`\sigma`$) | Digital ($`\mu`$ / $`\sigma`$) | EUFTE ($`\mu`$ / $`\sigma`$) | What It Represents |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Part 2 Baseline** | `32%` | `15.9` / `5.3` (`g = 1.5`, `30%` prep) | `25.8` / `6.5` | `5.5` / `1.5` | Central calibration with mild EU Knowledge skewness and 32% no-show rate |
| **Ceiling Crunch** | `32%` | `17.7` / `5.3` (`g = 1.5`, `30%` prep) | `28.2` / `6.5` | `6.0` / `1.5` | High Part 2 scores compressing top candidates near the ceiling |
| **Harsh Calibration** | `32%` | `12.7` / `5.3` (`g = 1.5`, `30%` prep) | `23.9` / `6.5` | `5.2` / `1.5` | Tougher Part 2 calibration at baseline 32% attrition lowering raw cutoffs |
| **High-Variance EU Knowledge** | `32%` | `14.5` / `6.0` (`g = 3.0`, `30%` prep) | `25.8` / `6.5` | `5.5` / `1.5` | Sharply polarized EU Knowledge two-group mixture (institutional specialists vs. casual applicants) with realistic $`\sigma_b = 0.85`$ top drop-off; all other Part 2 tests at baseline |

---

## The Mathematics Behind the Model

Instead of approximating discrete test scores with clipped bell curves (which distort extreme percentiles, ignore multiple-choice guessing, and miscalculate pass-mark tails), the simulator models each candidate through an end-to-end **latent-trait psychometric pipeline**.

### 4.1 4PL Item Response Theory (IRT) & Bidimensional Num+Abs

Each candidate has an unobserved standardized latent ability $`\theta_k`$ (Gaussian $`\mathcal{N}(0, 1)`$ by default, or an optional standardized two-group Gaussian-copula mixture) on MCQ test $`k \in \{\text{Verbal}, \text{Num+Abs}, \text{EUK}, \text{Digital}\}`$.

#### Heterogeneous Item Difficulty Bank
Every test of $`N_k`$ questions has a spread of easy, medium, and hard items spaced across normal quantiles:

```math
b_{k,i} = \bar{b}_k + \sigma_{b,k}\,\Phi^{-1}\!\left(\frac{(i \bmod G_k) + 0.5}{G_k}\right), \quad i = 0, \dots, N_k - 1
```

where $`\Phi^{-1}`$ is the inverse standard normal CDF, $`\bar{b}_k`$ is the test's overall difficulty shift, and:
- For **Verbal** ($`N = 20`$), $`G_V = 20`$ and $`\sigma_{b,V} = 0.75`$.
- For **Numerical + Abstract** ($`N = 20`$): $`G_{\text{NA}} = 10`$ and $`\sigma_{b,\text{NA}} = 0.85`$, generating **two independent, centered 10-item difficulty grids**—one for the 10 Numerical items ($`c = 0.18, d = 0.96`$) and one for the 10 speeded Abstract items ($`c = 0.17, d = 0.95`$)—so guessing floors and slipping/speededness asymptotes are never confounded with item difficulty.
- For syllabus-based Part 2 knowledge tests: **EU Knowledge** ($`N = 30`$) uses $`G_{\text{EUK}} = 30, \sigma_{b,\text{EUK}} = 0.85`$ and **Digital Skills** ($`N = 40`$) uses $`G_{\text{Dig}} = 40, \sigma_{b,\text{Dig}} = 0.80`$, reflecting wider item difficulty dispersion across core vs. niche syllabus topics.

#### 4-Parameter Logistic (4PL) Item Response Function
The probability that a candidate with ability $`\theta`$ answers item $`i`$ correctly is given by the **4PL model**:

```math
P_{k,i}(\theta) = c_{k,i} + \frac{d_{k,i} - c_{k,i}}{1 + \exp\!\bigl(-D\,a_k\,(\theta - b_{k,i})\bigr)}, \quad D = 1.702
```

- $`c_{k,i} \in [0.17, 0.23]`$ is the **pseudo-guessing lower asymptote** (`0.22` Verbal, `0.18` Numerical, `0.17` Abstract, `0.23` EUK, `0.22` Digital), attenuated slightly below raw $`1/\text{options}`$ without double-counting speededness already modeled by $`d_{k,i}`$.
- $`d_{k,i} \in \{0.95, 0.96, 0.98\}`$ is the **upper slipping/speededness asymptote** (`0.98` Verbal and EU Knowledge, `0.96` Numerical and 30-minute Digital Skills, `0.95` 10-minute Abstract), reflecting realistic test-day pacing/slips, preventing artificial ceiling stacking, and setting $`\mu_{\max} = \sum d_{k,i} - 0.15`$.
- $`a_k \in [0.05, 1.80]`$ is the **discrimination parameter**, capped at a realistic psychometric ceiling `A_MAX = 1.80` (logistic slope $`D \cdot a_{\max} = 3.06`$).

#### Bidimensional Composite Structure for Numerical + Abstract
Because Numerical Reasoning and Abstract Reasoning are distinct subtests ($`\rho_{N,A} = 0.65`$), items `1–10` and `11–20` are driven by an exact orthogonal sum/difference decomposition around the composite Num+Abs factor $`\theta_{\text{NA}}`$:

```math
\theta_{\text{Num}} = \sqrt{\frac{1 + \rho_{N,A}}{2}}\,\theta_{\text{NA}} + \sqrt{\frac{1 - \rho_{N,A}}{2}}\,\delta, \qquad \theta_{\text{Abs}} = \sqrt{\frac{1 + \rho_{N,A}}{2}}\,\theta_{\text{NA}} - \sqrt{\frac{1 - \rho_{N,A}}{2}}\,\delta, \qquad \delta \sim \mathcal{N}(0, 1) \perp \theta_{\text{NA}}
```

This keeps $`\theta_{\text{Num}}, \theta_{\text{Abs}} \sim \mathcal{N}(0, 1)`$ with exact correlation `0.65` (consistent with the baseline Verbal ↔ Num+Abs correlation $`\rho_{VN}^\theta = 0.65`$), preserves the exact composite correlation $`\rho_{VN}^\theta`$, and integrates $`\delta`$ out via 15-node Gauss-Hermite quadrature—capping ceiling variance and requiring steeper calibrated item discrimination relative to a unidimensional 20-item test ($`\alpha_{\text{NA}} \approx 0.63`$ at baseline $`a = 0.60`$).

#### Law of Total Variance, Reliability, and Two-Stage High-SD Relief Valve
For any $`(\bar{b}_k, a_k)`$, exact observed mean and variance are computed via **41-node Gauss-Hermite quadrature** (`GH41`) using the Law of Total Variance:

```math
\text{Var}(X_k) = \underbrace{\text{Var}_\theta\!\left(\sum_{i=1}^{N_k} P_{k,i}(\theta)\right)}_{\text{True-score variance } \text{Var}_{\text{true}}} \;+\; \underbrace{\mathbb{E}_\theta\!\left(\sum_{i=1}^{N_k} P_{k,i}(\theta)\bigl(1 - P_{k,i}(\theta)\bigr)\right)}_{\text{Measurement error variance } \mathbb{E}[\text{SEM}(\theta)^2]}, \qquad \alpha_k = \frac{\text{Var}_{\text{true}}}{\text{Var}(X_k)}
```

- **Irreducible SD Floor ($`\sigma_{\min}`$):** Even as $`a_k \to 0.05`$, binomial noise prevents SD from dropping below $`\sigma_{\min} > 0`$.
- **Two-Stage High-SD Relief Valve:** If a requested SD exceeds what a unimodal Gaussian $`\theta`$ can reach at `A_MAX = 1.80` and default $`\sigma_b = 0.75 / 0.85 / 0.80`$:
  1. **Stage 1 (Latent Polarization First):** Keeps realistic item difficulties ($`\sigma_b = 0.75 / 0.85 / 0.80`$) while smoothly introducing a skew-matched two-group latent mixture gap $`g \in (0, 4.5]`$, so wide SDs come from a polarized candidate pool with realistic hard-item top drop-off rather than collapsing items into step functions. (For EU Knowledge and Digital Skills, the warning badge tooltip recommends configuring **Part 2 Advanced → Pool Polarization** directly before pushing SD this high.)
  2. **Stage 2 (Secondary $`\sigma_b`$ Narrowing):** Only if even $`g = 4.5`$ cannot reach the target SD does the engine narrow $`\sigma_b`$ down toward a hard floor of `SIGMA_B_MIN = 0.35`, clamping cleanly beyond that feasible ceiling.
- **Spearman Attenuation:** Observed cross-test correlations obey $`r_{12}^{\text{obs}} \approx \rho_{12}^\theta \sqrt{\alpha_1\,\alpha_2}`$ (roughly `r ≈ 0.41` in baseline Part 1).

#### Real-Time Moment Calibration
Whenever you move a Mean or SD slider, `solveBBarForMean` (safeguarded Newton-Raphson with dynamic brackets scaled by $`1 / (D a_k)`$) and `calibrate3PLParamsOnly` (safeguarded regula-falsi over $`a_k \in [0.05, 1.80]`$, followed by two-stage relief when needed) solve the exact 4PL moments in real time.

---

### 4.2 Exact Poisson-Binomial Conditional Score Distributions

Given a candidate's ability $`\theta`$, each question $`i`$ is an independent Bernoulli trial with its own probability $`p_i = P_{k,i}(\theta)`$. Because the $`p_i`$ differ across easy and hard items, the total score $`X_k \mid \theta`$ follows a **Poisson-Binomial distribution** (not a plain Binomial).

At each of **101 ability nodes** $`\theta \in [-4.2, +4.2]`$, the engine computes the **exact** discrete PMF $`P(X_k = s \mid \theta)`$ for every integer score $`s \in \{0, \dots, N_k\}`$ via exact dynamic programming:

```math
P(S_i = s \mid \theta) = (1 - p_i)\,P(S_{i-1} = s \mid \theta) + p_i\,P(S_{i-1} = s - 1 \mid \theta)
```

starting from $`P(S_0 = 0 \mid \theta) = 1`$.

This gives exact pass probabilities $`P(X_k \ge \text{pass} \mid \theta)`$, exact conditional CDFs for inverse-transform sampling, and realistic right-skewed or ceiling-compressed score histograms at every difficulty level.

---

### 4.3 EUFTE Constructed-Response Essay Model

Unlike the MCQs, the EUFTE essay is scored from `0.0` to `10.0` in `0.5`-point increments (`21` discrete bins) with a pass mark of `5.0/10`. Because essay marking involves human grader variance, the simulator models a latent continuous essay score with fixed reliability $`r_E = 0.70`$:

```math
S_E^* = \mu_E^* + \sigma_E^*\!\left(\sqrt{0.70}\,\theta_E + \sqrt{0.30}\,\varepsilon_E\right), \quad \varepsilon_E \sim \mathcal{N}(0, 1) \perp \theta_E
```

and maps $`S_E^*`$ to the observed discrete mark by clamping to $`[0, 10]`$ and rounding to the nearest `0.5`:

```math
X_E = \frac{\text{round}\!\left(2 \cdot \min(10, \max(0, S_E^*))\right)}{2}
```

Because the rounding boundaries lie at $`0.25, 0.75, \dots, 9.75`$, the exact marginal probability of every `0.5`-point score bin is evaluated analytically via the standard normal CDF $`\Phi`$:

```math
p_{0.0} = \Phi\!\left(\frac{0.25 - \mu_E^*}{\sigma_E^*}\right), \qquad p_{10.0} = 1 - \Phi\!\left(\frac{9.75 - \mu_E^*}{\sigma_E^*}\right)
```

```math
p_s = \Phi\!\left(\frac{s + 0.25 - \mu_E^*}{\sigma_E^*}\right) - \Phi\!\left(\frac{s - 0.25 - \mu_E^*}{\sigma_E^*}\right) \quad \text{for } s \in \{0.5, 1.0, \dots, 9.5\}
```

`calibrateEssay` iteratively solves for $`(\mu_E^*, \sigma_E^*)`$ (with $`\sigma_E^* \in [0.3, 6.5]`$) so the **censored (clamped) and discretized** distribution (where probability mass below `0.25` accumulates at `0.0` and mass above `9.75` accumulates at `10.0`) matches your EUFTE Mean and SD sliders. If an extreme mean/SD combination exceeds what a `[0, 10]` distribution can sustain, the UI reports the clamped effective SD.

---

### 4.4 Exact 2D Part 1 Selection & Bidirectional Pass-Rate Solver

Part 1 eliminates every candidate who fails either Verbal ($`X_V < 10`$) or Num+Abs ($`X_{\text{NA}} < 10`$). The two Part 1 latent abilities follow a bivariate standard normal distribution with correlation $`\rho_{VN}^\theta`$:

```math
\theta_{\text{NA}} = \rho_{VN}^\theta\,\theta_V + \sqrt{1 - (\rho_{VN}^\theta)^2}\,Z_1, \qquad (\theta_V, Z_1) \overset{\text{i.i.d.}}{\sim} \mathcal{N}(0, 1)
```

Because Part 1 depends only on $`(\theta_V, Z_1)`$, it is solved **without Monte Carlo noise** via exact 2D midpoint quadrature on a **101 × 61 grid** (`computePart1Exact`):

```math
P(X_V = v,\, X_{\text{NA}} \ge 10) = \iint \phi(\theta_V)\,\phi(z_1)\,P(X_V = v \mid \theta_V)\,P\Bigl(X_{\text{NA}} \ge 10 \;\Big\vert\; \rho_{VN}^\theta \theta_V + \sqrt{1 - (\rho_{VN}^\theta)^2}\,z_1\Bigr)\,d\theta_V\,dz_1
```

Summing over $`v = 10, \dots, 20`$ yields exact values for:
- **Joint Part 1 Pass Rate:** $`P(\text{pass}) = \sum_{v=10}^{20} P(X_V = v, X_{\text{NA}} \ge 10)`$, and projected Part 1 passers $`N_{\text{pass}} = 75{,}274 \times P(\text{pass})`$.
- **Conditional Num+Abs Pass Probability given Verbal score:** $`P(X_{\text{NA}} \ge 10 \mid V = v) = \frac{P(X_V = v, X_{\text{NA}} \ge 10)}{P(X_V = v)}`$.
- **Range-restricted Verbal moments among Part 1 passers:** $`\mu_{V,\text{pass}}`$ and $`\sigma_{V,\text{pass}}`$ (strictly higher mean and tighter spread than the unselected pool).
- **Exact attenuated observed correlation** $`r_{VN}^{\text{obs}}`$ across all sitters.

When you drag the **Joint Part 1 Pass Rate** slider directly, `solveMeansForPassRate` uses a fast **61 × 61** quadrature grid and shifts both means $`(\mu_V, \mu_{\text{NA}})`$ by an equal $`\Delta\mu`$ via safeguarded secant/bisection until the joint pass rate matches your target (if either mean reaches its `[6.5, 16.0]` slider limit, it clamps that mean and lets the other absorb the remaining shift).

---

### 4.5 Selective Part 2 Attrition (Probit No-Show Model)

Not everyone who passes Part 1 sits Part 2—and candidates who barely scraped through Part 1 with `10/20` on Verbal are much more likely to skip Part 2 (or be discouraged by their Part 1 performance) than candidates who scored `19/20` or `20/20`.

Let $`Z_V(v) = \frac{v - \mu_{V,\text{pass}}}{\sigma_{V,\text{pass}}}`$ be a Part 1 passer's standardized Verbal score. Each passer has a latent no-show liability:

```math
L = \rho_{\text{NS},V}\,Z_V(v) + \sqrt{1 - \rho_{\text{NS},V}^2}\,\varepsilon, \qquad \varepsilon \sim \mathcal{N}(0, 1)
```

where $`\rho_{\text{NS},V} \in [-0.80, 0.00]`$ controls how strongly higher Verbal scores suppress no-shows. A candidate skips Part 2 if $`L > \tau`$, which gives the exact smooth **probit conditional no-show probability**:

```math
p_{\text{noShow}}(v) = P(L > \tau \mid V = v) = \Phi\!\left(\frac{\rho_{\text{NS},V}\,Z_V(v) - \tau}{\sqrt{1 - \rho_{\text{NS},V}^2}}\right)
```

Given your overall **Part 2 Attrition** slider $`p_{\text{NS}}`$, 60-step bisection solves for the exact threshold $`\tau`$ such that the passer-weighted average matches $`p_{\text{NS}}`$ to `1e-9` precision:

```math
\sum_{v=10}^{20} w_v\,p_{\text{noShow}}(v) = p_{\text{NS}}, \qquad w_v = \frac{P(X_V = v, X_{\text{NA}} \ge 10)}{P(\text{pass})}
```

- When $`\rho_{\text{NS},V} = 0`$, every passer has the exact same no-show rate $`p_{\text{noShow}}(v) = p_{\text{NS}}`$ (uniform attrition).
- Under Baseline ($`\rho_{\text{NS},V} = -0.36`$, $`p_{\text{NS}} = 32\%`$), `10/20` passers skip at a much higher rate while `20/20` passers skip at only `~4.7%`—which concentrates high Verbal scores inside the active Part 2 pool and raises Part 2 cutoffs.

---

### 4.6 5×5 Latent Correlation Model, Exact PIT & Hermite Copula

To couple Part 1 reasoning to Part 2 performance realistically without distorting Gaussian-copula marginals or forcing uniform correlations across disparate tests, the simulator constructs a **5×5 latent Gaussian-copula correlation matrix** over $`(\theta_V, \theta_{\text{NA}}, Z_{\text{EUK}}, Z_{\text{Dig}}, \theta_E)`$:

- **Active Part 2 Sitters Anchoring via Exact PIT:** Active Part 2 sitters' post-selection Verbal ability $`\theta_V`$ is right-skewed. Rather than linearly standardizing $`\theta_V`$ (which would distort Gaussian-copula inputs), the engine applies an **exact Probability Integral Transform (PIT)** $`z_V = \Phi^{-1}(F_{\text{sitter}}(\theta_V))`$ (using stratified `normInv(uThV)` in Pass 1 and exact `normInv(interpCdfOnGrid(margThVCdf, zVDraw))` in Section 3) so $`z_V \sim \mathcal{N}(0, 1)`$ exactly before Cholesky multiplication—keeping realized active Part 2 sitter means and SDs pinned cleanly to your sliders.
- **Differentiated Verbal Couplings (derived from $`\rho_{V,\text{P2}}^\theta`$):**
  - $`\rho(V, \text{EUFTE}) = \min(0.85,\, 1.12\,\rho_{V,\text{P2}}^\theta)`$ (strongest link: verbal comprehension & formal drafting)
  - $`\rho(V, \text{EUK}) = \rho_{V,\text{P2}}^\theta`$
  - $`\rho(V, \text{Dig}) = 0.80\,\rho_{V,\text{P2}}^\theta`$ (lighter Verbal link), paired with a **direct partial $`\theta_{\text{NA}} \to \text{Digital}`$ loading** $`\rho_{\text{NA,Dig}} = \rho_{VN}\,\rho_{V,\text{Dig}} + \sqrt{1 - \rho_{VN}^2}\,\min(0.28, 0.35\,\rho_{V,\text{P2}}^\theta)`$
- **Exact 6-Term Hermite Copula Inversion (`invertCopulaCorr`):** Whenever two-group **Pool Polarization** mixtures are enabled on EUK and/or Digital Skills, `buildLatentMixture` precomputes the first 6 probabilists' Hermite coefficients $`a_m = \mathbb{E}[He_m(Z)\,g(Z)]`$ via `GH41`, and safeguarded Newton-Raphson solves $`\sum_{m=1}^{6} \frac{a_m b_m}{m!} c^m = \rho_{\text{target}}`$ for the exact underlying Gaussian correlation $`c`$. This eliminates the overshoot of a first-order $`\kappa_A \kappa_B`$ approximation when both mixtures are active.
- **Nearest-PSD Projection (`ensurePsdAndCholesky`):** If an extreme slider combination makes the 5×5 matrix non-PSD, Jacobi eigendecomposition floors eigenvalues at `1e-5`, rescales diagonals to `1`, and factorizes $`\Sigma = L L^\top`$.

---

### 4.7 Cutoffs, EPSO Ex Aequo Tie-Handling, Rao-Blackwellized Odds & Percentiles

#### Cutoffs, EPSO *Ex Aequo* Tie-Inclusion & Undersubscribed Floors
Each of the `40,000` simulated active Part 2 sitters represents $`w = N_{\text{sit,P2}} / 40{,}000`$ real candidates.

- **Preliminary Gate (Top `2,235` *ex aequo*):** Among sitters passing both Part 2 MCQs ($`\text{EUK} \ge 15`$, $`\text{Dig} \ge 20`$), sorting Preliminary scores yields `prelimCutoff`. Under EPSO's ***ex aequo*** rule, **all** eligible candidates with `prelimScore >= prelimCutoff - 1e-9` have their essays marked (`estMarkedEssaysExAequo >= 2,235`), floored at `50.00` when undersubscribed.
- **Final Reserve List Cutoff (Top `1,490` *ex aequo*):** Among marked candidates passing the essay ($`\text{EUFTE} \ge 5.0`$), sorting Final scores yields `finalCutoff`, and **all** passing marked candidates with `finalScore >= finalCutoff - 1e-9` are admitted (`estReserveListExAequo >= 1,490`), floored at `50.00` when undersubscribed. The KPI strip subtitles and sensitivity hover tooltips report expanded *ex aequo* counts whenever ties occur.

#### Unified Grids, Shared 6,000-Draw CRN & Rao-Blackwellized Essay Probabilities
Part 1 exact quadrature, Part 2 sitter sampling, and Section 3 per-Verbal Bayesian posteriors all share the identical **101 × 61 grid** across $`[-4.2, +4.2]`$, eliminating grid-support drift so `sum(estInReserveList)` tracks `estReserveListExAequo` within `±1.5%`.

For each integer Verbal score $`v \in \{10, \dots, 20\}`$, the simulator reuses a single **shared 6,000-draw 6D Halton QMC CRN bank** (`CRN.cond`) and **Rao-Blackwellizes the EUFTE essay step analytically**: given a draw clearing the Preliminary gate with conditional essay mean $`m_E`$ and residual SD $`s_E = \sigma_E^*\sqrt{r_E L_{44}^2 + (1 - r_E)}`$, it finds the minimum passing 0.5-point essay mark $`e_{\min} \in [5.0, 10.0]`$ clearing `finalCutoff` and adds the exact analytical pass probability:

```math
P\!\left(\text{discretize}(S_E^*) \ge e_{\min}\right) = 1 - \Phi\!\left(\frac{(e_{\min} - 0.25) - m_E}{s_E}\right)
```

This eliminates low-Verbal (`10–12/20`) Monte Carlo noise and guarantees smooth monotonicity across all rows `10/20`–`20/20` for both **Sitters Conditional RL Odds** (`condRlOdds`) and **Sitters RL Odds — No P1 Corr** (`uncorrRlOdds`).

#### Consistent Strictly-Below Percentile Convention
Every percentile in the app—including the 85th-percentile Digital Skills benchmark (`digBench85`), the **Min. EUK Target** percentile (`reqEukPct`), the **Personal Score Tester**, and all chart hover tooltips—uses the **strictly-below convention**: the share of active Part 2 sitters scoring strictly below score $`s`$.

#### Common Random Numbers (CRN)
All `40,000` main draws (Latin-Hypercube stratified across `[0, 1)`) and the shared `6,000`-draw 6D Cranley-Patterson Halton QMC conditional bank are generated once at startup from a deterministic seeded PRNG (`mulberry32(20260514)`) and reused on every slider update, eliminating frame-to-frame jitter.

---

## Sharing Scenarios with Compact URLs

The browser address bar stays synced automatically via `history.replaceState` as you adjust sliders or presets (encoding only non-default parameters so you can copy the URL directly at any time). Click **Share Scenario** in the top navigation bar to:
- Copy a **compact shareable link** pointing to `https://marcotamb.github.io/AD5_simulation/?...` that restores your exact slider configuration when opened by anyone.
- Copy a **plain-text summary** of all assumptions and key results (Part 1 pass rate, active Part 2 sitters, Preliminary & Final cutoffs, and Reserve List odds by Verbal score) to paste into forums, Telegram/WhatsApp groups, or notes.

Only parameters that differ from the default **Baseline** are included in the URL, keeping links short—for example:
```text
https://marcotamb.github.io/AD5_simulation/?vm=11.5&nm=9.8&at=41&em=14.3
```

### URL Parameter Reference (`SHARE_PARAM_SCHEMA`)

| Code | Parameter | Valid Range | Code | Parameter | Valid Range |
| :---: | :--- | :---: | :---: | :--- | :---: |
| `vm` | Verbal Mean ($`\mu_V`$) | `6.5–16.0` | `dm` | Digital Skills Mean ($`\mu_{\text{Dig}}`$) | `15.0–36.0` |
| `vs` | Verbal SD ($`\sigma_V`$) | `2.0–5.0` | `ds` | Digital Skills SD ($`\sigma_{\text{Dig}}`$) | `2.5–10.0` |
| `nm` | Num+Abs Mean ($`\mu_{\text{NA}}`$) | `6.5–16.0` | `fm` | EUFTE Mean ($`\mu_E`$) | `4.0–8.0` |
| `ns` | Num+Abs SD ($`\sigma_{\text{NA}}`$) | `2.0–5.0` | `fs` | EUFTE SD ($`\sigma_E`$) | `0.6–3.5` |
| `rvn` | Verbal ↔ Num+Abs ($`\rho_{VN}^\theta`$) | `0.00–0.90` | `red` | EUK ↔ Digital ($`\rho_{\text{EUK,Dig}}^\theta`$) | `0.00–0.85` |
| `at` | Part 2 Attrition (%) | `0–60` | `ref` | EUK ↔ EUFTE ($`\rho_{\text{EUK},E}^\theta`$) | `0.00–0.85` |
| `rns` | No-Show ↔ Verbal ($`\rho_{\text{NS},V}`$) | `-0.80–0.00` | `rdf` | Digital ↔ EUFTE ($`\rho_{\text{Dig},E}^\theta`$) | `0.00–0.85` |
| `em` | EUK Mean ($`\mu_{\text{EUK}}`$) | `10.0–25.0` | `rvp` | Verbal ↔ Part 2 ($`\rho_{V,\text{P2}}^\theta`$) | `0.00–0.75` |
| `ep` | EUK Pool Polarization Gap ($`g_{\text{EUK}}`$) | `0.0–4.5` | `ew` | EUK Prepared Share ($`w_{\text{EUK}}`$) | `10–90%` |
| `dp` | Digital Pool Polarization Gap ($`g_{\text{Dig}}`$) | `0.0–4.5` | `dw` | Digital Prepared Share ($`w_{\text{Dig}}`$) | `10–90%` |
| `es` | EUK SD ($`\sigma_{\text{EUK}}`$) | `2.5–10.0` | | | |

Links work with either query parameters (`?vm=...`) or hash parameters (`#vm=...`), and out-of-range or malformed values are safely clamped or ignored.

---

## Model Limitations & Disclaimer

### Key Modeling Assumptions
- **Structured Part 2 couplings:** Verbal ↔ Part 2 loadings scale proportionally from the main $`\rho_{V,\text{P2}}^\theta`$ slider inside the 5×5 matrix (`1.12×` Essay, `1.00×` EUK, `0.80×` Digital + partial $`\theta_{\text{NA}} \to \text{Digital}`$).
- **Attrition depends on Verbal score only:** No-show probability is modeled smoothly as a function of observed Part 1 Verbal score ($`\rho_{\text{NS},V}`$), rather than directly on Part 2 preparation or Language 2 confidence. (If lower-Verbal candidates who still sit Part 2 are disproportionately well-prepared, you can approximate that effect by lowering $`\rho_{V,\text{P2}}^\theta`$ slightly.)
- **Language-pair heterogeneity & administrative checks:** L1/L2 language-pair fluency variance and post-test administrative disqualifications (diploma, citizenship, language declarations) are omitted. Optional two-group Pool Polarization mixtures (enabled by default in *High-Variance EU Knowledge* and configurable in Part 2 Advanced) and EPSO *ex aequo* tie-inclusion at ranks `2,235` and `1,490` are modeled directly.

### Disclaimer
EPSO has **not** published official AD5 2026 score distributions, pass rates, item parameters, or competition cutoffs. Only the applicant count (`174,382`), Part 1 sitter count (`75,274`), `1.5×` essay-marking multiplier (`2,235`), Reserve List size (`1,490`), pass marks, and test weightings are fixed competition facts. Baseline Part 1 pass-rate calibration references [EPSO's Reply to the Common Front (14 July 2023, D7543288)](https://unionsyndicale.eu/wp-content/uploads/2023/10/Reply-to-the-Common-Front-14.07.2023-D7543288.pdf). All probabilities, ranks, and cutoffs displayed by this simulator are **statistical estimates strictly conditioned on your chosen parameters**.

---

## Running Locally, Self-Hosting & Development Commands

> If you only want to use the simulator, you do **not** need to install anything—just open **[https://marcotamb.github.io/AD5_simulation/](https://marcotamb.github.io/AD5_simulation/)**.

### Run Offline Without Any Build Step
Because the entire application lives inside a single [`index.html`](./index.html) file (inline CSS, semantic HTML, vanilla JavaScript, system fonts only, zero runtime npm/CDN dependencies):

1. **Open locally:** Clone or download the repository and open `index.html` directly in any browser.
2. **Self-host on GitHub Pages:**
   - Fork or push this repository to GitHub.
   - Open **Settings → Pages → Build and deployment**.
   - Select **Deploy from a branch**, choose `main` and `/ (root)`, and click **Save**.

### Optional Dev, Build, Lint & Test Commands
The repository includes Vite, TypeScript, ESLint, and a 28-test Node.js test suite for local development and verification:

```bash
npm install      # Install dev/test tooling
npm run dev      # Start local dev server on http://localhost:3000
npm test         # Run the 28-test psychometric & simulation test suite
npm run lint     # Run ESLint across the repository
npm run build    # Produce production static bundle in dist/
```

---

## Repository Structure & Single-File Architecture

```text
.
├── index.html                        # Complete self-contained app (CSS + HTML + Engine + UI)
├── og-preview.png                    # 1200×630 OpenGraph & X/Twitter social share card
├── robots.txt                        # Crawler directives pointing to sitemap.xml
├── sitemap.xml                       # Canonical URL sitemap for search indexing
├── src/
│   └── simulation/
│       └── ad5Engine.test.ts         # 28 automated unit & statistical tests (runs engine in Node VM)
├── vite.config.ts                    # Vite dev/build config (base: './', port 3000, copies SEO assets)
├── package.json                      # Scripts & dev dependencies
├── eslint.config.js                  # ESLint configuration
├── tsconfig.json                     # TypeScript config for test/tooling files
└── LICENSE                           # Project license
```

Inside [`index.html`](./index.html), the application is structured into five clean blocks:

1. **Styles (`<style>`)** — Design tokens (`:root`), responsive desktop/mobile layouts, accordion/table/modal styling, chart tooltip overlays, and accessibility focus styles.
2. **Semantic HTML (`<header>`, `<main>`, modals)** —
   - **Topbar & Hero:** Navigation anchors, **Share Scenario** button, Part 1 & Part 2 preset bars, and the 5-card live KPI strip (with *ex aequo* counts and hover cutoff sensitivity tooltips).
   - **Section 1 (`#part1`):** Verbal and bidimensional Num+Abs Mean/SD sliders, bidirectional **Joint Part 1 Pass Rate** slider, Part 1 Advanced diagnostics accordion, and the Part 1 Verbal distribution `<canvas>` chart.
   - **Section 2 (`#part2`):** Part 2 attrition & $`\rho_{\text{NS},V}`$ sliders, three side-by-side Part 2 test columns (EU Knowledge, Digital Skills, EUFTE Essay) with sliders, per-component pass-rate footers, and mini distribution `<canvas>` charts, plus the Part 2 Advanced **Pool Polarization & Latent Correlations** accordion.
   - **Section 3 (`#results`):** Reserve List Odds & Min. EUK Target table (`10/20`–`20/20`), interactive **Personal Score Tester**, and the **Part 2 Score Distribution** `<canvas>` histogram with **Preliminary Ranking** / **Final Ranking** stage toggle and cutoff-straddling bar split.
   - **Section 4 (`#faq`) & Section 5 (`#methodology`):** 18-item topic-grouped FAQ covering cutoffs, timelines, technical retests, Reserve List hiring, national quotas / `C(2025) 7357`, and disclaimers (matched verbatim to `FAQPage` JSON-LD), followed by expandable psychometric methodology accordions (starting with a collapsed Fixed Model Constants table with separate `c` and `d` tooltips) and disclaimer.
3. **Simulation Engine (`<script id="irt-engine">`)** — Pure, DOM-free mathematical engine attached to `window.AD5Engine`. Because it has zero DOM dependencies, `src/simulation/ad5Engine.test.ts` loads and tests this exact `<script>` directly in a Node.js `vm` sandbox.
4. **Application UI & Charts (`<script id="app-ui">`)** — State management, `requestAnimationFrame`-throttled render loop, high-DPI `<canvas>` renderers, hover/touch tooltips, Personal Score Tester bindings, automatic URL bar sync (`history.replaceState`), and Share Scenario URL/summary generator.
5. **Analytics (end of `<body>`)** — Lightweight Cloudflare Web Analytics and GoatCounter snippets.

---

## Step-by-Step Code Walkthrough: Simulation Engine (`<script id="irt-engine">`)

Inside `<script id="irt-engine">`, the engine is organized into sequential sections:

### 1. Constants, Presets & Scoring Helpers
- Freezes official EPSO parameters in `CONSTANTS` (including `NA_SUBTEST_RHO = 0.65`, `A_MAX = 1.80`, `SIGMA_B_MIN = 0.35`), separates `PART1_KEYS` and `PART2_KEYS` so presets can be mixed independently, and defines `PRESETS`, `calcPrelimScore`, and `calcFinalScore`.

### 2. Mathematical Primitives, Quadrature & Copula Helpers
- **Normal primitives:** `normInv`, `normPdf`, `erf`, and `normCdf`.
- **Jacobi eigendecomposition (`jacobiEigen`):** Powers `GH41`, `GH15`, `GH9` Gauss-Hermite quadrature tables and **nearest-PSD correlation projection + Cholesky** (`ensurePsdAndCholesky`).
- **Two-group Gaussian-copula mixtures & Hermite inversion:** `buildLatentMixture` precomputes 6 probabilists' Hermite coefficients via `GH41`, `mapNormalToMixture` inverts the mixture CDF smoothly, and `invertCopulaCorr` solves $`\sum_{m=1}^{6} (a_m b_m / m!) c^m = \rho`$ via safeguarded Newton-Raphson.
- **Unified ability grids (`THETA_GRID` & `Z1_GRID`):** 101 × 61 nodes across $`[-4.2, +4.2]`$ shared by Part 1 quadrature, Part 2 sampling, and Section 3 posteriors.

### 3. 4PL IRT Item Banks, Bidimensional Num+Abs, Moment Calibration & Exact Poisson-Binomial DP
- `buildItemSpec` creates `TEST_SPECS` (`verbal`, `na`, `euk`, `dig`) with realistic 4PL upper asymptotes (`d = 0.98` Verbal & EUK, `d = 0.96` Numerical & Digital, `d = 0.95` Abstract), difficulty spreads (`sigmaB = 0.75 / 0.85 / 0.85 / 0.80`), and bidimensional Num+Abs (`subtestRho = 0.65`).
- `calibrate3PLParamsOnly` solves for $`a \in [0.05, 1.80]`$, then applies the two-stage High-SD relief valve (Stage 1 skew-matched latent polarization $`g \le 4.5`$, Stage 2 $`\sigma_b \ge 0.35`$).
- `buildPoissonBinomialTable` runs exact Poisson-Binomial DP (integrating $`\delta`$ via `GH15` for Num+Abs) across all 101 `THETA_GRID` nodes, cached in `calibrationCache`.

### 4. EUFTE Essay Censored Latent Rater-Error Calibration
- `discretizeEssay`, `essayMoments` (exact normal-CDF bin probabilities for the `[0, 10]`-censored score), and `calibrateEssay`.

### 5. Exact 2D Part 1 Quadrature, Probit Attrition & Shared CRN
- `computePart1Exact` integrates on the unified **101 × 61** grid; `solveMeansForPassRate` solves equal mean shifts; `computeNoShowByVerbal` bisects the probit attrition threshold; `createCRNBank` initializes `40,000` Latin-Hypercube main draws (`CRN.main` with exact PIT `zVNorm`) and the single shared `6,000`-draw 6D Halton QMC conditional bank (`CRN.cond`).

### 6. End-to-End Simulation Runner (`runSimulation`)
1. Calibrates all 5 tests, runs `computePart1Exact`, computes `noShowByV` / `attendByV`, and builds exact `margThVCdf` on the unified `101 × 61` grid.
2. Constructs the **5×5 latent correlation matrix** with differentiated Verbal couplings + partial $`\theta_{\text{NA}} \to \text{Dig}`$ loading, inverted via `invertCopulaCorr` and factorized via `ensurePsdAndCholesky`.
3. Simulates `40,000` active Part 2 sitters anchored to the active sitter pool via exact PIT `(zVNorm, z1Norm)`.
4. Applies EPSO *ex aequo* (`>= cutoff - 1e-9`) to compute `prelimCutoff`, `estMarkedEssaysExAequo`, `finalCutoff`, `estReserveListExAequo`, and undersubscribed `50.00` floors.
5. Evaluates Section 3 `verbalBreakdown` (`v = 10..20`) via the shared `6,000`-draw `CRN.cond` bank and **Rao-Blackwellized analytical EUFTE essay probabilities** (`analyticalEssayPassProb`) for both `condRlOdds` and `uncorrRlOdds`.
6. Exposes `evaluatePersonalScore` (consistent with EPSO *ex aequo* and strictly-below percentiles) plus `encodeScenarioParams`, `buildShareUrl`, `decodeScenarioParams`, and `formatScenarioSummary`.

---

## Step-by-Step Code Walkthrough: UI & Canvas Layer (`<script id="app-ui">`)

Inside `<script id="app-ui">`:

1. **State & RAF Pipeline:** `state` holds all model parameters; `personal` holds the 4 Personal Score Tester inputs. Slider updates coalesce inside `requestAnimationFrame` (`scheduleUpdate` → `runAndRender`) for smooth 60fps interaction.
2. **KPIs, Sensitivity Tooltips & Diagnostics:** Updates all 5 top KPI cards (surfacing *ex aequo* counts and lazy-cached cutoff sensitivity tooltips per `±0.10` in $`\rho_{V,\text{P2}}`$ and `±0.5` in $`\sigma_{\text{EUK}}`$), 4PL `(a, b̄, g, σ_b, α)` diagnostics, and the 5×5 PSD matrix status indicator.
3. **Odds Table & Personal Score Tester (`renderOddsTable`, `renderPersonalTester`):** Renders rows `10/20`–`20/20` with clickable buttons and evaluates exact *ex aequo* Preliminary/Final verdicts.
4. **High-DPI `<canvas>` Visualizations (`prepCanvas`):**
   - **Chart 1 (`drawPart1Chart`):** Verbal `0–20` nested bars showing All Sitters, active Part 2 Sitters (emerald contender zone vs. slate), hatched amber No-Shows, and eliminated `0–9` sitters.
   - **Mini Subtest Charts (`drawMiniSubChart`):** Three histograms in Section 2 comparing All Part 2 Sitters vs. *ex aequo* Essay-Marked candidates with pass-mark lines and personal score markers.
   - **Chart 2 (`drawPart2Chart`):** Section 3 Preliminary vs. Final histogram with passed vs. failed nested bars, splitting the single cutoff-straddling 1-point bar precisely at `cutX` (left slate, right emerald).
5. **Accessible Tooltips & URL Sync/Hydration:** Plain-language hover/keyboard tooltips on all slider labels, 4PL parameters, KPI cutoff cells, High-SD relief badges (with Pool Polarization guidance for EUK and Digital Skills), and Section 3 headers, plus live `history.replaceState` URL bar syncing, one-click Share Scenario modal, and automatic URL/hash restoration.

---

## Automated Verification & Test Suite

Run `npm test` to execute all **28 tests** in [`src/simulation/ad5Engine.test.ts`](./src/simulation/ad5Engine.test.ts). The suite extracts `<script id="irt-engine">` directly from `index.html`, runs it inside a Node.js `vm` context, and verifies:

- Official EPSO constants, exact Preliminary/Final scoring equations, and strictly-below percentiles.
- 4PL upper asymptotes ($`d = 0.98`$ Verbal & EUK, $`d = 0.96`$ Numerical & Digital, $`d = 0.95`$ Abstract), difficulty spreads ($`\sigma_b = 0.75 / 0.85 / 0.85 / 0.80`$), bidimensional Num+Abs ($`\rho_{N,A} = 0.65`$), moment matching, and two-stage High-SD relief valve (`A_MAX = 1.80`, Stage 1 polarization before Stage 2 $`\sigma_b \ge 0.35`$).
- Exact PIT normality (`|mean| < 0.02`, `|sd - 1| < 0.02`, `|skew| < 0.05`) on skewed active Part 2 sitters.
- 6-term Hermite copula inversion (`invertCopulaCorr`) accurately matching target bivariate mixture correlations without $`\kappa_A \kappa_B`$ overshoot.
- 5×5 differentiated Verbal couplings ($`\rho(V, \text{Essay}) > \rho(V, \text{EUK}) > \rho(V, \text{Dig})`$), Active Sitters PIT anchoring, and backward-compatible URL decoding.
- Unified `101 × 61` grids, shared `6,000`-draw 6D Halton QMC `CRN.cond`, Rao-Blackwellized analytical essay probabilities yielding smooth monotonicity across `v = 10..20` and `±1.5%` Reserve List sum conservation.
- EPSO *ex aequo* tie consistency across `runSimulation`, `verbalBreakdown`, histograms, and `evaluatePersonalScore`, plus `PRESETS.highVarEuk` two-group polarization with top drop-off at `30/30`.

---

## License

See [LICENSE](./LICENSE).
