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
   - [4.1 3PL Item Response Theory (IRT) for MCQ Tests](#41-3pl-item-response-theory-irt-for-mcq-tests)
   - [4.2 Exact Poisson-Binomial Conditional Score Distributions](#42-exact-poisson-binomial-conditional-score-distributions)
   - [4.3 EUFTE Constructed-Response Essay Model](#43-eufte-constructed-response-essay-model)
   - [4.4 Exact 2D Part 1 Selection & Bidirectional Pass-Rate Solver](#44-exact-2d-part-1-selection--bidirectional-pass-rate-solver)
   - [4.5 Selective Part 2 Attrition (Probit No-Show Model)](#45-selective-part-2-attrition-probit-no-show-model)
   - [4.6 4×4 Active Part 2 Sitter-Pool Correlation Model & Cholesky](#46-44-active-part-2-sitter-pool-correlation-model--cholesky)
   - [4.7 Cutoffs, Exact Tie-Breaking, Bayesian Odds & Percentiles](#47-cutoffs-exact-tie-breaking-bayesian-odds--percentiles)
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
4. **Share your exact scenario** using the **Share Scenario** button in the top bar, which generates both a compact URL and a formatted text summary.

---

## Official EPSO AD5 2026 Constants & Scoring Formulas

| Parameter | Official / Model Value | Code Constant |
| :--- | :--- | :--- |
| Registered applicants | `174,382` | `CONSTANTS.REGISTERED` |
| Part 1 sitters ($`N_{\text{sit}}`$) | `75,274` (`43.2%` participation) | `CONSTANTS.N_SIT` |
| Essay-marking gate ($`N_{\text{prelim}}`$) | Top `2,235` ($`1.5 \times 1{,}490`$) | `CONSTANTS.N_PRELIM` |
| Reserve List target ($`N_{\text{RL}}`$) | `1,490` places | `CONSTANTS.N_RL` |
| Verbal Reasoning (Part 1, L1) | `20` MCQs (4 options, $`c = 0.22`$), pass $`\ge 10/20`$ | `TEST_SPECS.verbal` |
| Numerical + Abstract (Part 1, L1) | `10` Num ($`c = 0.18`$) + `10` speeded Abs ($`c = 0.16`$), pass $`\ge 10/20`$ | `TEST_SPECS.na` |
| EU Knowledge (Part 2, L2) | `30` MCQs (4 options, $`c = 0.23`$), pass $`\ge 15/30`$ | `TEST_SPECS.euk` |
| Digital Skills (Part 2, L2) | `40` MCQs in 30 min (speeded, $`c = 0.21`$), pass $`\ge 20/40`$ | `TEST_SPECS.dig` |
| EUFTE Essay (Part 2, L2) | `0.0–10.0` (`0.5` steps, $`r_E = 0.70`$), pass $`\ge 5.0/10`$ | `CONSTANTS.ESSAY_*` |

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
All Part 1 presets use equal Verbal and Num+Abs standard deviations ($`\sigma_V = \sigma_{\text{NA}} = 3.4`$). Clicking **Baseline (JPP, same weighting)** resets both Part 1 and Part 2 to the default baseline.

| Preset | $`\mu_V`$ | $`\mu_{\text{NA}}`$ | $`\sigma_V = \sigma_{\text{NA}}`$ | $`\rho_{VN}^\theta`$ | Approx. Part 1 Pass Rate | What It Represents |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Baseline (JPP, same weighting)** | `10.5` | `10.5` | `3.4` | `0.65` | `~42.4%` | Balanced Part 1 calibrated to historical EPSO JPP ~42% pass rate |
| **JPP rate & Verbal easier** | `11.5` | `9.8` | `3.4` | `0.65` | `~42.6%` | Same ~42% pass rate, but Verbal scores run higher while Num+Abs filters harder |
| **JPP rate & NA easier** | `9.8` | `11.5` | `3.4` | `0.65` | `~42.2%` | Same ~42% pass rate, but Verbal is tougher (raising the value of each Verbal point) |
| **Low pass rate** | `9.8` | `9.8` | `3.4` | `0.62` | `~33.0%` | Tougher Part 1 shrinking the Part 2 pool |
| **High pass rate** | `11.8` | `11.8` | `3.4` | `0.65` | `~59.6%` | Lenient Part 1 expanding the Part 2 pool |

### Part 2 Scenarios
All Part 2 presets share $`\rho_{\text{NS},V} = -0.36`$, $`\rho_{\text{EUK,Dig}}^\theta = 0.45`$, $`\rho_{\text{EUK},E}^\theta = 0.42`$, $`\rho_{\text{Dig},E}^\theta = 0.28`$, and $`\rho_{V,\text{P2}}^\theta = 0.45`$.

| Preset | Part 2 Attrition | EUK ($`\mu`$ / $`\sigma`$) | Digital ($`\mu`$ / $`\sigma`$) | EUFTE ($`\mu`$ / $`\sigma`$) | What It Represents |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Part 2 Baseline** | `32%` | `17.5` / `5.0` | `25.8` / `6.5` | `5.5` / `1.5` | Central calibration with moderate difficulty and 32% no-show rate |
| **Ceiling Crunch** | `32%` | `19.3` / `5.0` | `28.2` / `6.5` | `6.0` / `1.5` | High Part 2 scores compressing top candidates near the ceiling |
| **Harsh Calibration** | `41%` | `14.3` / `5.0` | `23.9` / `6.5` | `5.2` / `1.5` | Harder Part 2 tests and higher attrition lowering raw cutoffs |
| **High-Variance EU Knowledge** | `32%` | `14.5` / `7.0` | `25.8` / `6.5` | `5.5` / `1.5` | Polarized EU Knowledge pool (institutional specialists vs. casual applicants); all other Part 2 tests at baseline |

---

## The Mathematics Behind the Model

Instead of approximating discrete test scores with clipped bell curves (which distort extreme percentiles, ignore multiple-choice guessing, and miscalculate pass-mark tails), the simulator models each candidate through an end-to-end **latent-trait psychometric pipeline**.

### 4.1 3PL Item Response Theory (IRT) for MCQ Tests

Each candidate has an unobserved standardized latent ability $`\theta_k \sim \mathcal{N}(0, 1)`$ on MCQ test $`k \in \{\text{Verbal}, \text{Num+Abs}, \text{EUK}, \text{Digital}\}`$.

#### Heterogeneous Item Difficulty Bank
Every test of $`N_k`$ questions has a spread of easy, medium, and hard items spaced across normal quantiles:

```math
b_{k,i} = \bar{b}_k + \sigma_{b,k}\,\Phi^{-1}\!\left(\frac{(i \bmod G_k) + 0.5}{G_k}\right), \quad i = 0, \dots, N_k - 1
```

where $`\Phi^{-1}`$ is the inverse standard normal CDF, $`\bar{b}_k`$ is the test's overall difficulty shift, and:
- For **Verbal** ($`N = 20`$), **EU Knowledge** ($`N = 30`$), and **Digital Skills** ($`N = 40`$): $`G_k = N_k`$ and $`\sigma_{b,k} = 0.75`$.
- For **Numerical + Abstract** ($`N = 20`$): $`G_{\text{NA}} = 10`$ and $`\sigma_{b,\text{NA}} = 0.85`$, generating **two independent, centered 10-item difficulty grids**—one for the 10 Numerical items ($`c = 0.18`$) and one for the 10 speeded Abstract items ($`c = 0.16`$)—so guessing floors are never confounded with item difficulty.

#### 3-Parameter Logistic Item Response Function
The probability that a candidate with ability $`\theta`$ answers item $`i`$ correctly is given by the **3PL model**:

```math
P_{k,i}(\theta) = c_{k,i} + \frac{1 - c_{k,i}}{1 + \exp\!\bigl(-D\,a_k\,(\theta - b_{k,i})\bigr)}, \quad D = 1.702
```

- $`c_{k,i} \in [0.16, 0.23]`$ is the **pseudo-guessing lower asymptote** (slightly below the theoretical `0.25` for 4-option MCQs to reflect plausible distractors and time pressure on speeded tests like Abstract and Digital Skills).
- $`a_k \in [0.05, 3.50]`$ is the **discrimination parameter** (steepness of the item curve: higher $`a_k`$ separates high-ability from low-ability candidates more sharply, widening the observed score standard deviation).
- $`D = 1.702`$ is the classic Birnbaum scaling constant aligning the logistic curve to the normal ogive.

#### Law of Total Variance, Reliability, and Feasibility Bounds
For any $`(\bar{b}_k, a_k)`$, the exact population mean and variance of the observed integer score $`X_k = \sum_{i=1}^{N_k} Y_{k,i}`$ are computed via **41-node Gauss-Hermite quadrature** (`GH41`) over $`\theta \sim \mathcal{N}(0, 1)`$:

```math
\mu_{\text{obs}} = \mathbb{E}_\theta\!\left[\sum_{i=1}^{N_k} P_{k,i}(\theta)\right]
```

```math
\text{Var}(X_k) = \underbrace{\text{Var}_\theta\!\left(\sum_{i=1}^{N_k} P_{k,i}(\theta)\right)}_{\text{True-score variance } \text{Var}_{\text{true}}} \;+\; \underbrace{\mathbb{E}_\theta\!\left[\sum_{i=1}^{N_k} P_{k,i}(\theta)\bigl(1 - P_{k,i}(\theta)\bigr)\right]}_{\text{Measurement error variance } \mathbb{E}[\text{SEM}(\theta)^2]}
```

This decomposition gives three important psychometric consequences built directly into the UI:

**1. Marginal Reliability** ($`\alpha_k`$):

```math
\alpha_k = \frac{\text{Var}_{\text{true}}}{\text{Var}(X_k)}
```

This is the share of score variance explained by true ability rather than question-level luck/guessing.

**2. Irreducible SD Floor** ($`\sigma_{\min}`$) **and High-SD Relief Valve:**
Even if discrimination approaches zero ($`a_k \to 0.05`$), random binomial coin-flip noise $`\sum P_i(1 - P_i)`$ prevents the test SD from dropping below $`\sigma_{\min} > 0`$, so very low SD settings clamp to $`\sigma_{\min}`$. At the high-SD end, if a requested SD exceeds what the default question-bank spread ($`\sigma_b = 0.75`$ or `0.85`) can reach at $`a_k = 3.50`$, an automatic **relief valve** narrows $`\sigma_b`$ toward `0` (making questions more uniform in difficulty) to unlock wider SDs, displaying an amber **High standard deviation** badge underneath the slider whose hover tooltip explains the trade-off (a more polarized, bimodal score distribution). Only if the target SD exceeds even the $`\sigma_b = 0`$ ceiling does the model clamp to that absolute maximum.

**3. Spearman Attenuation of Observed Correlations:**
Because observed test scores include binomial measurement error, the observed Pearson correlation between two tests is always smaller than their underlying latent ability correlation:

```math
r_{12}^{\text{obs}} \approx \rho_{12}^\theta \sqrt{\alpha_1\,\alpha_2}
```

For example, in baseline Part 1 ($`\rho_{VN}^\theta = 0.65`$), binomial test noise on two 20-item tests attenuates the observed Verbal ↔ Num+Abs correlation down to roughly `r ≈ 0.44`.

#### Real-Time Moment Calibration
Whenever you move a Mean or SD slider, the engine inverts the 3PL equations in real time:
- Given any candidate $`a_k`$, **safeguarded Newton-Raphson** (`solveBBarForMean`) solves $`\mu_{\text{obs}}(\bar{b}_k, a_k) = \mu_{\text{target}}`$ with a dynamic bracket scaled by $`1 / (D a_k)`$ so even flat, low-discrimination tests converge cleanly.
- An outer **safeguarded secant / regula-falsi** solver (`calibrate3PLParamsOnly`) solves $`\sqrt{\text{Var}(X_k)} = \sigma_{\text{target}}`$ for $`a_k \in [0.05, 3.50]`$.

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

`calibrateEssay` iteratively solves for $`(\mu_E^*, \sigma_E^*)`$ (with $`\sigma_E^* \in [0.3, 6.5]`$) so the truncated, discretized distribution matches your EUFTE Mean and SD sliders on the active Part 2 sitter pool. If an extreme mean/SD combination exceeds what a `[0, 10]` distribution can sustain, the UI reports the clamped effective SD.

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
- Under Baseline ($`\rho_{\text{NS},V} = -0.36`$, $`p_{\text{NS}} = 32\%`$), `10/20` passers skip at a much higher rate while `20/20` passers skip at only `~4.8%`—which concentrates high Verbal scores inside the active Part 2 pool and raises Part 2 cutoffs.

---

### 4.6 4×4 Active Part 2 Sitter-Pool Correlation Model & Cholesky

Part 2 means and standard deviations are defined on the **active Part 2 sitter pool** (those who passed Part 1 *and* showed up for Part 2). A classic statistical trap—**Thorndike range restriction**—occurs if Part 2 correlations are instead applied to the unselected Part 1 population: filtering out Part 1 failures shrinks variance in $`\theta_V`$ and silently attenuates realized Part 2 correlations below the slider values.

To avoid range-restriction drift and keep Part 1 $`\rho_{VN}^\theta`$ completely decoupled from Part 2 correlation adjustments, the simulator generates Part 2 abilities in two clean passes:

#### Pass 1 — Exact Active-Sitter Verbal Ability & Score Sampling
The exact post-selection, post-attrition density of Verbal ability among active Part 2 sitters is:

```math
f_{\text{sitter}}(\theta_V) \propto \phi(\theta_V) \left[\sum_{v=10}^{20} P(X_V = v \mid \theta_V)\bigl(1 - p_{\text{noShow}}(v)\bigr)\right] P(X_{\text{NA}} \ge 10 \mid \theta_V)
```

where $`P(X_{\text{NA}} \ge 10 \mid \theta_V)`$ is integrated directly with exact Part 1 $`\rho_{VN}^\theta`$.
The engine draws `40,000` stratified sitter abilities $`\theta_V`$ from this exact CDF, samples each sitter's integer Verbal score $`v \in \{10, \dots, 20\}`$ conditional on $`(\theta_V, \text{attended})`$, and computes the active sitter pool mean $`\mu_{\theta_V,\text{sitter}}`$ and SD $`\sigma_{\theta_V,\text{sitter}}`$.

#### Pass 2 — 4×4 Sitter-Pool Correlation Matrix & Nearest-PSD Cholesky
Standardizing each sitter's Verbal ability onto the active Part 2 pool gives $`\tilde{\theta}_V = \frac{\theta_V - \mu_{\theta_V,\text{sitter}}}{\sigma_{\theta_V,\text{sitter}}}`$ (mean `0`, SD `1`). The engine forms the **4×4 latent correlation matrix** on $`(\tilde{\theta}_V, \theta_{\text{EUK}}, \theta_{\text{Dig}}, \theta_{\text{EUFTE}})`$:

```math
\Sigma_{\text{P2}} = \begin{pmatrix}
1 & \rho_{V,\text{P2}} & \rho_{V,\text{P2}} & \rho_{V,\text{P2}} \\
\rho_{V,\text{P2}} & 1 & \rho_{\text{EUK,Dig}} & \rho_{\text{EUK},E} \\
\rho_{V,\text{P2}} & \rho_{\text{EUK,Dig}} & 1 & \rho_{\text{Dig},E} \\
\rho_{V,\text{P2}} & \rho_{\text{EUK},E} & \rho_{\text{Dig},E} & 1
\end{pmatrix}
```

If an extreme user slider combination makes $`\Sigma_{\text{P2}}`$ non-positive-semidefinite, `ensurePsdAndCholesky` computes its Jacobi eigendecomposition, floors eigenvalues at `1e-5`, rescales the diagonal back to `1`, and flags the adjustment in the UI. Lower-triangular Cholesky factorization $`\Sigma_{\text{P2}} = L L^\top`$ then maps independent standard normals $`(Z_2, Z_3, Z_4)`$ directly into correlated Part 2 latent traits:

```math
\begin{aligned}
\theta_{\text{EUK}} &= L_{10}\,\tilde{\theta}_V + L_{11}\,Z_2 \\
\theta_{\text{Dig}} &= L_{20}\,\tilde{\theta}_V + L_{21}\,Z_2 + L_{22}\,Z_3 \\
\theta_{\text{EUFTE}} &= L_{30}\,\tilde{\theta}_V + L_{31}\,Z_2 + L_{32}\,Z_3 + L_{33}\,Z_4
\end{aligned}
```

By construction, $`(\theta_{\text{EUK}}, \theta_{\text{Dig}}, \theta_{\text{EUFTE}})`$ have mean `0`, variance `1`, and the exact target correlations directly on the active Part 2 sitter pool. Discrete EUK (`0–30`), Digital (`0–40`), and EUFTE (`0.0–10.0`) scores are then sampled from their calibrated conditional distributions.

---

### 4.7 Cutoffs, Exact Tie-Breaking, Bayesian Odds & Percentiles

#### Cutoffs, Fractional Tie Credit & Undersubscribed Floors
Each of the `40,000` simulated active Part 2 sitters represents $`w = N_{\text{sit,P2}} / 40{,}000`$ real candidates.

**Preliminary Gate (Top `2,235`):** Among sitters passing both Part 2 MCQs ($`\text{EUK} \ge 15`$, $`\text{Dig} \ge 20`$), sorting Preliminary scores yields the `2,235`-th highest score `prelimCutoff`. Because discrete MCQ scores create ties at the exact cutoff, the engine computes the **exact tie-keeping fraction**:

```math
f_{\text{tie}} = \frac{N_{\text{target}} - N_{\text{strictly above cutoff}}}{N_{\text{tied at cutoff}}} \in [0, 1]
```

If fewer than or equal to `2,235` candidates pass both Part 2 MCQs (`prelimUndersubscribed`), every MCQ passer qualifies, so `prelimCutoff` floors cleanly at `50.00` (the theoretical minimum passing score) with $`f_{\text{tie}} = 1.0`$.

**Final Reserve List Cutoff (Top `1,490`):** Among the Top `2,235` marked candidates who also pass the essay ($`\text{EUFTE} \ge 5.0`$), sorting Final scores yields `finalCutoff` and the exact `finalTieKeepFrac` (likewise flooring at `50.00` and `1.0` when `finalUndersubscribed`, i.e. $`\le 1{,}490`$ passing marked essays).

#### Bayesian Posterior Per-Verbal Reserve List Odds
To compute smooth, low-variance Reserve List odds for each integer Verbal score $`v \in \{10, \dots, 20\}`$ (even in the tiny `20/20` tail), the simulator computes the exact **Bayesian posterior density** of latent Verbal ability given that a candidate scored $`X_V = v`$ and passed Num+Abs:

```math
p(\theta_V \mid X_V = v,\, X_{\text{NA}} \ge 10) \propto \phi(\theta_V)\,P(X_V = v \mid \theta_V)\,P(X_{\text{NA}} \ge 10 \mid \theta_V)
```

For each $`v`$, it draws `3,000` dedicated CRN samples from this posterior, standardizes them with the **exact same** $`(\mu_{\theta_V,\text{sitter}}, \sigma_{\theta_V,\text{sitter}})`$, applies the same 4×4 Cholesky matrix $`L`$, and evaluates the exact two-stage clearing probability using `tieKeepFrac` at `prelimCutoff` and `finalTieKeepFrac` at `finalCutoff`:
- **Sitters Conditional RL Odds (`condRlOdds`):** Includes both the direct points from Verbal ($`2.0\,v`$ Preliminary / $`1.75\,v`$ Final) *and* the statistical tendency for higher-Verbal candidates to score higher on Part 2 via $`\rho_{V,\text{P2}}^\theta`$.
- **Sitters RL Odds — No P1 Corr (`uncorrRlOdds`):** Holds Verbal fixed at $`v`$ and averages the two-stage clearing probability across all `40,000` empirical Part 2 score vectors independently. This isolates the **pure Verbal-point head start** assuming Part 1 Verbal tells you nothing about your Part 2 performance (and converges to `condRlOdds` when $`\rho_{V,\text{P2}}^\theta = 0`$).

#### Consistent Strictly-Below Percentile Convention
Every percentile in the app—including the 85th-percentile Digital Skills benchmark (`digBench85`), the **Min. EUK Target** percentile (`reqEukPct`), the **Personal Score Tester**, and all chart hover tooltips—uses the **strictly-below convention**: the share of active Part 2 sitters scoring strictly below score $`s`$. Specifically, `digBench85` is the smallest integer $`d \in \{0, \dots, 40\}`$ where at least `85.0%` of active Part 2 sitters score strictly below $`d`$.

#### Common Random Numbers (CRN)
All `40,000` main draws (stratified over `[0, 1)`) and `11 × 3,000` conditional per-Verbal draws are generated once at startup from a deterministic seeded PRNG (`mulberry32(20260514)`) and reused on every slider update. This eliminates frame-to-frame Monte Carlo jitter so every small slider change reflects true model sensitivity rather than random sampling noise.

---

## Sharing Scenarios with Compact URLs

Click **Share Scenario** in the top navigation bar to:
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
- **Parsimony in Part 2 correlations:** Part 2 latent traits are assumed conditionally independent of Num+Abs given Verbal ability $`\theta_V`$, and share a single Verbal ↔ Part 2 coupling slider ($`\rho_{V,\text{P2}}^\theta`$).
- **Attrition depends on Verbal score only:** No-show probability is modeled smoothly as a function of observed Part 1 Verbal score ($`\rho_{\text{NS},V}`$), rather than directly on Part 2 preparation or Language 2 confidence. (If lower-Verbal candidates who still sit Part 2 are disproportionately well-prepared, you can approximate that effect by lowering $`\rho_{V,\text{P2}}^\theta`$ slightly.)
- **Unimodal traits & omitted administrative steps:** Potential bimodal study splits on EU Knowledge (heavily prepared vs. casual sitters), L1/L2 language-pair differences, and post-test administrative eligibility checks are not explicitly modeled.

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
The repository includes Vite, TypeScript, ESLint, and a 20-test Node.js test suite for local development and verification:

```bash
npm install      # Install dev/test tooling
npm run dev      # Start local dev server on http://localhost:3000
npm test         # Run the 20-test psychometric & simulation test suite
npm run lint     # Run ESLint across the repository
npm run build    # Produce production static bundle in dist/
```

---

## Repository Structure & Single-File Architecture

```text
.
├── index.html                        # Complete self-contained app (CSS + HTML + Engine + UI)
├── src/
│   └── simulation/
│       └── ad5Engine.test.ts         # 20 automated unit & statistical tests (runs engine in Node VM)
├── vite.config.ts                    # Vite dev/build config (base: './', port 3000)
├── package.json                      # Scripts & dev dependencies
├── eslint.config.js                  # ESLint configuration
├── tsconfig.json                     # TypeScript config for test/tooling files
└── LICENSE                           # Project license
```

Inside [`index.html`](./index.html), the application is structured into five clean blocks:

1. **Styles (`<style>`)** — Design tokens (`:root`), responsive desktop/mobile layouts, accordion/table/modal styling, chart tooltip overlays, and accessibility focus styles.
2. **Semantic HTML (`<header>`, `<main>`, modals)** —
   - **Topbar & Hero:** Navigation anchors, **Share Scenario** button, Part 1 & Part 2 preset bars, and the 5-card live KPI strip.
   - **Section 1 (`#part1`):** Verbal and Num+Abs Mean/SD sliders, bidirectional **Joint Part 1 Pass Rate** slider, Part 1 Advanced diagnostics accordion, and the Part 1 Verbal distribution `<canvas>` chart.
   - **Section 2 (`#part2`):** Part 2 attrition & $`\rho_{\text{NS},V}`$ sliders, three side-by-side Part 2 test columns (EU Knowledge, Digital Skills, EUFTE Essay) each with sliders, per-component pass-rate footers, and mini distribution `<canvas>` charts, plus the Part 2 Advanced **4×4 Part 2 Sitter Matrix** correlation accordion.
   - **Section 3 (`#results`):** Reserve List Odds & Min. EUK Target table (`10/20`–`20/20`), interactive **Personal Score Tester**, and the **Part 2 Score Distribution** `<canvas>` histogram with **Preliminary Ranking** / **Final Ranking** stage toggle.
   - **Section 4 (`#methodology`):** Expandable psychometric methodology and statistical disclaimer.
3. **Simulation Engine (`<script id="irt-engine">`)** — Pure, DOM-free mathematical engine attached to `window.AD5Engine`. Because it has zero DOM dependencies, `src/simulation/ad5Engine.test.ts` loads and tests this exact `<script>` directly in a Node.js `vm` sandbox.
4. **Application UI & Charts (`<script id="app-ui">`)** — State management, `requestAnimationFrame`-throttled render loop, high-DPI `<canvas>` renderers, hover/touch tooltips, Personal Score Tester bindings, and Share Scenario URL/summary generator.
5. **Analytics (end of `<body>`)** — Lightweight Cloudflare Web Analytics and GoatCounter snippets.

---

## Step-by-Step Code Walkthrough: Simulation Engine (`<script id="irt-engine">`)

Inside `<script id="irt-engine">`, the engine is organized into nine sequential sections:

### 1. Constants, Presets & Scoring Helpers
- Freezes official EPSO parameters in `CONSTANTS`, separates `PART1_KEYS` and `PART2_KEYS` so presets can be mixed independently, and defines `PRESETS`, `calcPrelimScore`, and `calcFinalScore`.

### 2. Mathematical Primitives & Linear Algebra
- **Normal primitives:** `normInv` (Acklam's rational approximation), `normPdf`, `erf`, and `normCdf`.
- **Jacobi eigendecomposition (`jacobiEigen`):** Powers both **41-node Gauss-Hermite quadrature** (`buildGaussHermiteStandardNormal(41)` → `GH41`) via Golub-Welsch tridiagonal eigendecomposition, and **nearest-PSD correlation projection + Cholesky** (`ensurePsdAndCholesky`, eigenvalue floor `1e-5`, unit-diagonal rescaling, returning `{ L, corr, wasAdjusted }`).
- **Precomputed ability grid (`THETA_GRID`):** 101 uniform nodes across $`\theta \in [-4.2, +4.2]`$ for exact Poisson-Binomial tables and linear interpolation.

### 3. 3PL IRT Item Banks, Moment Calibration & Exact Poisson-Binomial DP
- `buildItemSpec(nItems, sigmaB, cSpec, subtestSize)` creates `TEST_SPECS` (`verbal`, `na`, `euk`, `dig`), using `subtestSize = 10` for Num+Abs so the 10 Numerical (`c = 0.18`) and 10 Abstract (`c = 0.16`) items share independent centered quantile grids.
- `irtMoments(spec, a, bBar)` evaluates exact `obsMean`, `obsVar`, `obsSd`, `trueVar`, `errVar`, and `reliability` ($`\alpha`$) via `GH41`.
- `solveBBarForMean(spec, a, targetMean)` runs safeguarded Newton-Raphson (up to 24 iterations) with dynamic brackets `bound = Math.max(12.0, 10.0 / Math.max(0.05, Da))`.
- `calibrate3PLParamsOnly` solves for $`a \in [0.05, 3.50]`$ via safeguarded regula-falsi, returning `sdMin`, `sdMax`, and `clampedSd` (`'min'`, `'max'`, or `null`).
- `buildPoissonBinomialTable` runs exact Poisson-Binomial DP at all 101 `THETA_GRID` nodes; `calibrate3PL` caches results in `calibrationCache` keyed by `(testKey, mean, sd)`.

### 4. EUFTE Essay Latent Rater-Error Calibration
- `discretizeEssay`, `essayMoments` (exact normal-CDF bin probabilities), and `calibrateEssay` (iterating `muStar` and `sdStar ∈ [0.3, 6.5]`, returning `{ muStar, sdStar, effectiveMean, effectiveSd, clampedSd }`).

### 5. Exact 2D Part 1 Quadrature & Bidirectional Solver
- `computePart1Exact(vCal, naCal, rhoVN)` integrates on the **101 × 61** midpoint grid (`THETA_GRID` × `NA_COND_N = 61`) to produce exact `verbalAllPmf`, `verbalPassPmf`, `condNAPassGivenV`, `pJointPass`, `estPassers`, `obsCorrVN`, `passVMean`, and `passVSd`.
- `solveMeansForPassRate` uses `evalPairFast` (**61 × 61** grid) with safeguarded secant/bisection (Phase 1 equal shift, Phase 2 single-mean absorption at `[6.5, 16.0]` bounds).

### 6. Probit Verbal-Correlated Attrition (`computeNoShowByVerbal`)
- Standardizes $`v \in \{10, \dots, 20\}`$ against `(passVMean, passVSd)` and bisects $`\tau`$ over 60 steps so the passer-weighted average of `normCdf((rho * zV - tau) / Math.sqrt(1 - rho * rho))` equals `attritionPct / 100`.

### 7. Deterministic Common Random Numbers (`createCRNBank`)
- Seeded `mulberry32(20260514)` generates `CRN.main` (`40,000` stratified main draws) and `CRN.cond[0..10]` (`3,000` draws per integer Verbal score `10..20`) once at page load.

### 8. End-to-End Simulation Runner (`runSimulation`)
1. Calibrates all 5 tests, runs `computePart1Exact`, and computes `noShowByV` / `attendByV`.
2. Builds `pNAPassAtVGrid` (using exact Part 1 $`\rho_{VN}`$) and `margThVCdf` on `SAMP_V_N = 61` × `SAMP_Z1_N = 41` grids.
3. **Pass 1 (`40,000` draws):** Draws `mainThV` from `margThVCdf` and `mainVScores` from `sampleVerbalGivenAttend`; computes active sitter `survMeanThV` and `survSdThV`.
4. Factorizes the **4×4 sitter-pool correlation matrix** via `ensurePsdAndCholesky`.
5. **Pass 2 (`40,000` draws):** Standardizes `thVStd = (mainThV[k] - survMeanThV) / survSdThV`, generates `(thEuk, thDig, thEss)` via `L`, and samples discrete EUK, Digital, and EUFTE scores.
6. Computes `prelimCutoff`, `tieKeepFrac`, `prelimUndersubscribed`, `finalCutoff`, `finalTieKeepFrac`, `finalUndersubscribed`, and `estMarkedEssayPassers` (flooring cutoffs at `50.00` with tie fraction `1.0` when undersubscribed).
7. Populates Section 3 1-point histograms (`prelimBins`, `prelimFailBins`, `finalBins`, `finalFailBins` over `[15, 100]`), Section 2 `part2SubCharts` (`euk`, `dig`, `essay`), per-component pass rates (`pEukPass`, `pDigPass`), and strictly-below `digBench85`.
8. Runs the **11 × 3,000** Bayesian posterior loop (`v = 10..20`) with exact `tieKeepFrac` and `finalTieKeepFrac` for `condRlOdds`, plus the `40,000`-draw empirical pass sweep for `uncorrRlOdds`, `reqEuk`, `reqEukPct`, `prelimGateBinds`, and `greenThresholdV`.
9. Exposes `evaluatePersonalScore(sim, v, euk, dig, essay)` for live Personal Score Tester verdicts, ranks, and strictly-below percentiles.

### 9. Compact URL Sharing & Summary Formatter
- `encodeScenarioParams`, `buildShareUrl`, `decodeScenarioParams`, and `formatScenarioSummary`.

---

## Step-by-Step Code Walkthrough: UI & Canvas Layer (`<script id="app-ui">`)

Inside `<script id="app-ui">`:

1. **State & RAF Pipeline:** `state` holds all 17 model parameters; `personal` holds the 4 Personal Score Tester inputs. Slider updates coalesce inside `requestAnimationFrame` (`scheduleUpdate` → `runAndRender`) for smooth 60fps interaction.
2. **KPIs, Diagnostics & Clamping Feedback:** Updates all 5 top KPI cards (with clear undersubscribed subtitles when MCQ passers $`\le 2{,}235`$ or essay passers $`\le 1{,}490`$), IRT `(a, b̄, α)` diagnostics, SD clamp notices (including `clampEssaySd`), and the 4×4 PSD matrix status indicator.
3. **Odds Table & Personal Score Tester (`renderOddsTable`, `renderPersonalTester`):**
   - Renders rows `10/20`–`20/20` with clickable `<button class="score-btn">` keyboard controls and row-click selection.
   - Displays unambiguous verdict & rank summary states (`Ineligible`, `Est. Prelim Rank / 2,235`, `Eliminated (EUFTE < 5.0/10)`, or `Est. Final Rank / 1,490`) and ranks passing essays out of `estMarkedEssayPassers`.
4. **High-DPI `<canvas>` Visualizations (`prepCanvas`):**
   - **Chart 1 (`drawPart1Chart`):** Verbal `0–20` nested bars showing All Sitters, active Part 2 Sitters (emerald contender zone $`\ge v^*`$ vs. slate), hatched amber No-Shows, and eliminated `0–9` sitters.
   - **Mini Subtest Charts (`drawMiniSubChart`):** Three histograms in Section 2 comparing All Part 2 Sitters vs. Top `2,235` Marked candidates with pass-mark lines, personal score markers, and EUK / Digital per-component pass-rate footers.
   - **Chart 2 (`drawPart2Chart`):** Section 3 Preliminary vs. Final histogram using Part 1's nested bar style—outer bars include candidates who missed a component pass mark, inner bars show passed (ranked) candidates, and hover tooltips report passed count, below-pass-mark count, bin total, and passed-only percentiles/ranks.
   - **Desktop & Mobile Touch Support:** All charts handle `mousemove`, `mouseleave`, `touchstart`, `touchmove`, `touchcancel`, and outside-tap dismissal.
5. **Accessible Tooltips (`TOOLTIP_DOCS`, `initInfoTooltips`):** Hover and keyboard-focus (`tabindex="0"`) plain-language tooltips on all 22 slider labels and 7 Section 3 table headers.
6. **Share Modal & URL Hydration (`openShareModal`, `hydrateStateFromUrl`):** One-click clipboard copy for both the compact GitHub Pages URL and text summary, plus automatic restoration on initial load or `hashchange`.

---

## Automated Verification & Test Suite

Run `npm test` to execute all **22 tests** in [`src/simulation/ad5Engine.test.ts`](./src/simulation/ad5Engine.test.ts). The suite extracts `<script id="irt-engine">` directly from `index.html`, runs it inside a Node.js `vm` context, and verifies:

- Official EPSO constants and exact Preliminary/Final scoring equations.
- 3PL IRT moment matching, SD feasibility clamping, automatic high-SD $`\sigma_b`$ relief valve, accurate `sdMax` reporting, and extreme low-$`a`$ bracket handling (`solveBBarForMean`).
- Unconfounded dual 10-item normal quantile grids for Num+Abs and smooth high-SD (`SD = 5.0`) Part 1 quadrature without aliasing.
- Exact normal-CDF `essayMoments`, `calibrateEssay` convergence, and clamped SD detection.
- Bidirectional Joint Pass Rate solver agreement with `computePart1Exact` and bound clamping.
- Probit Verbal-correlated Part 2 attrition calibration (`32%` overall, `~4.8%` at `20/20` in baseline) and uniform limit at $`\rho_{\text{NS},V} = 0`$.
- 4×4 active Part 2 sitter-pool Cholesky decoupling from Part 1 $`\rho_{VN}`$, nearest-PSD projection, and sitter-pool mean/SD fidelity.
- Undersubscribed competition cutoff flooring at `50.00` (`prelimUndersubscribed`, `finalUndersubscribed`) and exact `finalTieKeepFrac`.
- Exact candidate conservation across Part 2 subtest charts and Section 3 passed vs. below-pass-mark histograms.
- Strictly-below percentile consistency (`digBench85`, `reqEukPct`, Personal Score Tester), uncorrelated RL odds convergence when $`\rho_{V,\text{P2}} = 0`$, and compact URL encoding/decoding/clamping.

---

## License

See [LICENSE](./LICENSE).
