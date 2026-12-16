---
course: BUS 619 — Business Analytics / Statistics (UH Shidler DLEMBA, Fall 2026)
text: Levine et al., *Statistics for Managers* — Chapters 1–6
compiled: 2026-12-16
sources: my study guides in Google Drive, "2026 Fall Team / Analytics" (listed at the bottom)
---

# Statistics: what I learned

This is the statistics I know, in the form I learned it. Use these methods, terms and
Excel functions when work in this repository needs statistics, and work the way these notes
work: name the concept, show the formula, then say what the number means for the decision.

## The frame: DCOVA

Every analysis runs **Define → Collect → Organize → Visualize → Analyze**.

- **Define.** Start from a business problem tied to a decision, not from the spreadsheet.
  Give every variable an **operational definition**, precise enough that two people would
  collect the same data. ("Monthly sales": chain or store? Net or gross? Units or dollars?)
- **Collect.** Name the population, the frame and the sampling method, and name the error
  most likely to bias the data.
- **Organize.** Build tables: a summary table, a contingency table, a frequency distribution.
- **Visualize.** Pick the chart that fits the variable types (see below).
- **Analyze.** Run one real technique, then end with "so management should ___".

Good statistics on a badly defined problem, or on badly collected data, still produces a
confidently wrong decision. New Coke failed at Collect. The airline-quality study failed at
Define: price, not quality, drove seat purchases.

## Ch 1 — Defining and collecting data

**Variable types.** A variable is either **categorical** (sorts items into groups) or
**numerical**. Numerical variables are **discrete** (counted) or **continuous** (measured).
The same variable can be either, depending on the question: age in years is numerical, while
age bands (child / young adult / retiree) are categorical.

**Measurement scales.** For each variable, state the type, the sub-type and the scale. That's
the full label.

| Scale | Type | What it carries | Example |
|---|---|---|---|
| Nominal | categorical | Labels only | Cellular provider |
| Ordinal | categorical | Order, but unequal gaps | Poor / fair / good / excellent |
| Interval | numerical | Equal gaps, no true zero | °F, SAT score |
| Ratio | numerical | Equal gaps and a true zero | Dollars, units sold |

To tell interval from ratio, ask whether zero means none and whether "twice as much" makes
sense. If yes, it's ratio.

**Population and sample.** A **population** is summarized by a **parameter** (μ, σ). A
**sample** is summarized by a **statistic** (X̄, S). Data is **primary** if you collected it,
**secondary** if someone else did. In an **observational study** nobody assigns the
treatment. In a **designed experiment** the researcher does.

**Sampling.** The **frame** is the list you sample from. A biased frame ruins even a perfect
sample.

| Method | How | Note |
|---|---|---|
| Convenience / judgment | Easy to reach / expert picks | **Nonprobability.** No formal inference. |
| Simple random | Equal chance for every item | The base of every probability method |
| Systematic | k = N/n; random start, then every kth item | Can pick up hidden patterns in the list |
| Stratified | Random sample inside each subgroup | More precise; you must know what to stratify on |
| Cluster | Randomly pick whole groups, study everyone in them | Cheap over wide areas; needs a bigger n |

**Data cleaning** (about 60% of an analyst's time). Always keep the raw copy.
- An **invalid value** ("New York" in a Gender field) can't be fixed without outside information.
- A **coding error** ("f" vs "F", trailing spaces) can usually be fixed.
- **Integration errors** happen when sources are merged: redundant columns, duplicate rows,
  mixed units (°C and °F in one column).
- A **missing value** was never collected, which is not the same as being miscoded.
- **Outliers** get flagged and reviewed, never deleted automatically.
- **Recoding:** the new categories must be mutually exclusive and collectively exhaustive.
- **Stacked vs. unstacked:** one value column plus a group column, vs. one column per group.

**Survey errors.**

| Error | Cause | Effect |
|---|---|---|
| Coverage | Frame excludes or wrongly includes groups | Selection bias |
| Nonresponse | Non-respondents differ from respondents | Nonresponse bias |
| Sampling | Chance variation from sample to sample | Margin of error; shrinks as n grows |
| Measurement | Bad questions, social desirability, interviewer effects | Distorted answers |

Ethics: disclose the sampling method and the margin of error. Never generalize a
nonprobability sample to a population.

## Ch 2 — Organizing and visualizing

**Tables.**
- A **summary table** covers one categorical variable.
- A **contingency table** cross-tabulates two or more. Each cell is a joint response. Show it
  as % of total, % of row and % of column.
- An **ordered array** lists values smallest to largest, which shows the range.
- A **frequency distribution** uses 5–15 classes. Width = (max − min) ÷ number of classes,
  **rounded to a clean number** ($10, not $6.80). Give one sentence on why you chose the width.
- **Excel bins** are upper boundaries only, so add a first bin just below the first class
  (19.99, 29.99, …).
- **Compare groups of unequal size with relative frequency or percentages, never raw counts.**
  For example, 60 of 306 is 19.6%, while 69 of 173 is 39.9%.
- A **cumulative % distribution** reads as "% of values below this lower boundary."

**Choosing the chart.**

| Situation | Chart |
|---|---|
| Compare categories | Bar chart (gaps between bars) |
| Parts of a whole | Pie or doughnut (slice = % × 360°); never 3-D or exploded |
| Find the "vital few" | Pareto chart: bars sorted descending plus a cumulative-% line (~80/20) |
| Two categorical variables | Side-by-side bars, or a two-ring doughnut |
| One numerical distribution | Histogram (no gaps), stem-and-leaf, boxplot |
| Compare numerical groups | Percentage polygon (class midpoints) or ogive (cumulative, lower boundaries) |
| Two numerical variables | Scatter plot |
| A variable over time | Time-series plot |

The Y axis starts at zero. A truncated axis is the classic misleading chart.

## Ch 3 — Numerical descriptive measures

**Central tendency.**
- **Mean:** X̄ = ΣX / n. Extreme values pull it.
- **Median:** the (n+1)/2-th ranked value. Average the two middle values when n is even. It
  resists extreme values.
- **Mode:** the most frequent value. A data set can have none, one or several.
- Use the median whenever there are extreme values.

**Variation.**
- **Range** = max − min.
- **Sample variance:** S² = Σ(X − X̄)² / (n − 1). **Standard deviation:** S = √S². Report S,
  because it's in the original units.
- **Coefficient of variation:** CV = S / X̄ × 100%. Use it to compare variability across
  different units or means.
- **Z score:** Z = (X − X̄) / S. If |Z| > 3, it's a likely outlier.

**Shape.**
- **Skewness:** mean < median means left-skewed. Mean = median means symmetric. Mean > median
  means right-skewed.
- **Kurtosis:** above 0 is leptokurtic (sharper peak, fatter tails, more extreme values than a
  normal curve predicts). Below 0 is platykurtic.

**Quartiles.**
- Q1 is the (n+1)/4-th ranked value and Q3 is the 3(n+1)/4-th. If the position is a whole
  number, use it. If it ends in .5, average the two neighbours. Otherwise round.
- **IQR** = Q3 − Q1. It's a resistant measure. A value beyond 1.5 × IQR outside the box is an
  outlier.
- **Five-number summary:** min, Q1, median, Q3, max. A **boxplot** draws it; the long whisker
  points to the skew.

**Population and the spread rules.**
- μ = ΣX / N and σ² = Σ(X − μ)² / N. Divide by N, not n − 1.
- **Empirical rule** (bell-shaped data only): 68% within ±1σ, 95% within ±2σ, 99.7% within ±3σ.
- **Chebyshev** (any shape): at least (1 − 1/k²) of values lie within ±kσ. That's 75% at k = 2
  and 88.89% at k = 3.

**Two variables.**
- **Covariance** = Σ(X − X̄)(Y − Ȳ) / (n − 1). Its size means nothing on its own.
- **Correlation:** r = cov / (Sx·Sy), between −1 and +1. About 0.9 is strong, 0.6 moderate,
  0.3 weak.
- **Correlation is not causation.** Check for a lurking variable (ice cream and drownings).

**Pitfalls and ethics.** A mean with no median hides skew. Skewed data with no SD or IQR
hides variation. Report the unfavourable results too. Check whether a pattern still holds
when you slice by a third variable, because aggregates can reverse.

## Ch 4 — Basic probability

**Events.** An **event** is a subset of the sample space. A **simple event** has one
characteristic; a **joint event** has two or more. **A and its complement A′** are always both
mutually exclusive and collectively exhaustive.

**Three kinds of probability.**
- **A priori:** known from the setup (a die).
- **Empirical:** from data.
- **Subjective:** judgment.

**Rules.**

| Rule | Formula |
|---|---|
| Simple | P(A) = X / T |
| Marginal | P(A) = Σ P(A and Bᵢ) |
| General addition ("or") | P(A or B) = P(A) + P(B) − P(A and B) |
| Conditional ("given") | P(A\|B) = P(A and B) / P(B); the given event goes in the denominator |
| Independence test | P(A\|B) = P(A), or equivalently P(A and B) = P(A)·P(B) |
| General multiplication | P(A and B) = P(A\|B)·P(B) |
| Bayes | P(Bᵢ\|A) = P(A\|Bᵢ)P(Bᵢ) / Σ P(A\|Bⱼ)P(Bⱼ) |

**Sampling without replacement makes draws dependent:** (63/79)(64/80), not (64/80)².

**Bayes, worked.** The prior is P(success) = 0.40. With P(favourable report | success) = 0.80
and P(favourable report | failure) = 0.30, the posterior is 0.32 / 0.50 = **0.64**. Bayesian
spam filters work the same way.

**Counting rules.**
- kⁿ when the same choices repeat on every trial.
- k₁·k₂·…·kₙ when the choices differ by trial.
- n! to arrange all n items.
- **Permutations:** n! / (n − x)!, when order matters.
- **Combinations:** n! / [x!(n − x)!], when order doesn't matter.

**Ethics.** An honest probability claim states its basis, restates the number another way
("9 in 10"), and says what happens in the other cases.

**Marketing insight from the case.** P(purchase | planned) = 0.80, against a 0.30 base rate,
so target households that have already said they intend to buy.

## Ch 5 — Discrete distributions

- **Expected value:** μ = Σ x·P(x). It's a long-run average and need not be a possible value.
- **Variance:** σ² = Σ (x − μ)²·P(x). Subtract the mean, square, multiply by the probability,
  then sum.
- **Binomial.** Use it when there's a fixed n, two outcomes per trial, a constant π, and
  independent trials.
  - P(X = x) = nCx · πˣ(1 − π)ⁿ⁻ˣ.
  - μ = nπ and σ = √(nπ(1 − π)).
  - π < 0.5 skews right, π > 0.5 skews left, π = 0.5 is symmetric. A larger n is more symmetric.
  - Here π is a probability, not 3.14159.
- **Poisson.** Use it to count events in an area of opportunity (time or space) with no fixed n.
  - P(X = x) = e^(−λ)·λˣ / x!.
  - The mean and the variance both equal λ.
- **Choosing:** a fixed n and yes/no outcomes means binomial. A count per interval means
  Poisson. Anything else, build the table by hand.
- **Excel:** `BINOM.DIST(x, n, p, FALSE/TRUE)` and `POISSON.DIST(x, λ, FALSE/TRUE)`. FALSE
  gives the exact probability; TRUE gives the cumulative (≤ x).
- **"At least", "more than", "fewer than":** write out which x values count before adding them.
  At least 1 = 1 − P(0).

## Ch 6 — The normal distribution (and the Excel I use)

**Properties.** The normal distribution is continuous, bell-shaped and symmetric, with
mean = median = mode. Its total area is 1. The standardized form has mean 0 and SD 1. It can
approximate the binomial.

**z both ways:** z = (X − μ) / σ, and X = μ + zσ.

**Picking the formula: two questions.**
1. Given a value and want a probability, use **DIST**. Given a probability and want a value,
   use **INV**.
2. Mean and SD given? Use **NORM.** Standardized or z only? Use **NORM.S.**

**Excel works with the area to the left. Always.**

| Question says | Excel |
|---|---|
| Less than X / lost X% or more | `=NORM.DIST(X, mean, sd, TRUE)` |
| More than X / gained / or more | `=1-NORM.DIST(X, mean, sd, TRUE)` |
| Between A and B (a probability) | `=NORM.DIST(B,…)-NORM.DIST(A,…)` |
| X% are less than what value? | `=NORM.INV(X%, mean, sd)` |
| X% are more than / top X% | `=NORM.INV(1-X%, mean, sd)` (flip first) |
| Middle X% (two values) | `=NORM.INV((1-X%)/2,…)` and `=NORM.INV(1-(1-X%)/2,…)` (don't subtract) |
| z from a cumulative area | `=NORM.S.INV(area)` |
| Area from a z | `=NORM.S.DIST(z, TRUE)` |
| Solve for the mean | `=X-NORM.S.INV(area)*sd` |
| Normal probability plot | z = `=NORM.S.INV(rank/(n+1))`, scatter z against the sorted data |

**Traps I've hit.**
- I've answered "more than" with the left area.
- I've reused an old z for a new X.
- I've typed "92% are higher" as 0.92. It should be 0.08.
- I've subtracted the two NORM.INV cutoffs. Don't; each one is an answer.
- I've typed "lost 10%" as +10. It should be −10.
- I've typed % signs into Excel.

**Sanity checks.**
- If X is below the mean, P(less than) must be under 0.5.
- An area below 0.5 gives a negative z.
- Middle-X% cutoffs sit the same distance either side of the mean.

**Is the data normal?** It's close to normal when:
- mean ≈ median;
- IQR / SD ≈ 1.33;
- range / SD ≈ 6;
- the normal probability plot is a straight line. A plot flat then steep at the top right
  means right skew. Steep then flat means left skew.

**Numbers to know.**
- 68 / 95 / 99.7.
- z values: 1.28 (90% below), 1.645 (95% below), 1.96 (middle 95%), 2.054 (middle 96%).

**Risk lesson from the two-index problem.** A bigger SD hits both tails more often: more big
gains and more big losses. A higher mean does not guarantee a higher P(any gain).

## From my homework and quiz notes

**Picking the distribution: ask in this order.**
1. A count out of a small group, drawn without replacement ("12 of 48")? **Hypergeometric**:
   `=HYPGEOM.DIST(x, sample n, pop successes, pop N, TRUE/FALSE)`.
2. A fixed n with the same π for each item? **Binomial**, even if a time period is mentioned
   ("20 cars, P(repair in 90 days) = 0.05").
3. Only an average per interval ("24.7 e-mails a day")? **Poisson**.

**The "one less" rule for cumulative functions** (TRUE means up to and including):

| Wording | Excel |
|---|---|
| Exactly 5 | `DIST(5, …, FALSE)` |
| At most 5 / no more than 5 | `DIST(5, …, TRUE)` |
| Fewer than 5 | `DIST(4, …, TRUE)` |
| At least 5 | `1 - DIST(4, …, TRUE)` |
| More than 5 | `1 - DIST(5, …, TRUE)` |

**Expected value as a budget.** Σ X·P(X) × the number of times it happens. For example,
$12.25 × 52 weeks = $637. Don't use a single price.

**Probability lessons.**
- Use (1 − %) only when the question says "not".
- Multiply P(A)·P(B) only for independent events. Given P(A or B), back out the overlap:
  P(A and B) = P(A) + P(B) − P(A or B), then run all three tests (mutually exclusive,
  collectively exhaustive, independent).
- Collectively exhaustive answers "or" questions (always 1). Mutually exclusive answers "and"
  questions (always 0). With only CE given, P(A and B) can't be determined.
- Three ways a probability arises:
  - "without prior information" means a priori;
  - "recorded last month" means empirical;
  - "the analyst believes" means subjective.

**Descriptive-statistics lessons.**
- Resistant measures are position-based: **median, IQR, mode**. Any kind of mean is not
  resistant. "Extreme values present" is a resistant question in disguise.
- "Symmetric" gives mean = median. "Bell-shaped/normal" adds the mode.
- A boxplot can't show variance, SD or the mean.
- Use the **geometric mean** (`=GEOMEAN`) for average rates of return: +100% then −50% is 0%
  growth, not +25%.
- Ask whether it makes sense to average the variable. A "mean gender of 1.5" means the variable
  is categorical.

**Excel habits.**
- Use `.S` functions (`STDEV.S`, `VAR.S`) for samples and `.P` only when the problem says
  population.
- Use `QUARTILE.EXC`, not `.INC`, to match the textbook's (n+1) rule.
- **Group stats:** `=AVERAGE(IF(B2:B58=60, C2:C58))` (works with any function) or
  `=AVERAGEIF`. A filter only hides rows; formulas still count them.
- **Contingency tables:** a PivotTable (Show Values As → % of Row/Column/Grand Total) or
  `=COUNTIFS`. Enter rows in the question's order, not Excel's alphabetical order.
- **Scatter plots:** the left column becomes X.
- `=ROUND(x, 2)`. Never truncate, and use the unrounded SD in later steps.
- Enter whole-number answers without a trailing .0.
- **Data sources:**
  - past transactions come from operational systems;
  - opinions come from a survey;
  - cause and effect needs an experiment;
  - watching behaviour is an observational study.

## Sources

All from Google Drive, "2026 Fall Team / Analytics" and its "STATS Study Guides" subfolder:

- Stats_Ch1_Study_Guide.docx through Stats_Ch5_Study_Guide.docx
- STATS HW #2 Chapter 6 Study Guide.docx
- Chapter 6 Key Cues Which Excel Formula to Use.docx
- BUS619_DCOVA_Completion_Guide.docx
- STATS HW 1 - study notes.docx, STAT_QUIZ_1_STUDY_NOTES.docx, STATS HW Chp4.docx,
  STATS HW QUIZ5.docx (folded into "From my homework and quiz notes")
