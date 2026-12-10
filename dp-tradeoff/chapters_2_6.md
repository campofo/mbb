# Chapter 2: Literature Review

## 2.1 The definition and its guarantee

Dwork, McSherry, Nissim and Smith (2006) defined differential privacy and showed that adding Laplace noise scaled to a query's sensitivity satisfies it. Dwork and Roth (2014) give the standard textbook treatment, including the Gaussian mechanism, composition and the meaning of ε. For readers without a mathematical background, Nissim et al. (2018) explain the guarantee as a promise about what an observer can learn: whatever conclusion is reached about a person would have been almost as likely had that person's data never been used. That framing matters for this project, because the plain-language guide in Appendix A has to explain ε to decision makers in the same terms.

The literature is clear about what DP does not do. It limits what can be learned about an individual from their participation, but it does not stop an analysis from revealing facts about a group the individual belongs to. If a study finds that a group earns more, that finding applies to every member, whether or not they took part (Dwork and Roth, 2014; Nissim et al., 2018).

## 2.2 Noise mechanisms

The Laplace mechanism gives pure ε-DP with noise proportional to the L1 sensitivity of the query divided by ε (Dwork et al., 2006). The Gaussian mechanism gives the weaker (ε, δ)-DP guarantee, with noise proportional to the L2 sensitivity. In its classic form the standard deviation is σ = Δ₂·√(2 ln(1.25/δ))/ε, valid for ε < 1 (Dwork and Roth, 2014, Theorem A.1). Balle and Wang (2018) showed that this calibration is loose and derived the exact noise level, the analytic Gaussian mechanism, which allows less noise and any ε. Because L2 sensitivity grows more slowly than L1 sensitivity when one person affects many values, the Gaussian mechanism is usually preferred for releasing many statistics together, while Laplace is better for one or a few.

## 2.3 Central and local models

In the central model a trusted curator holds the raw data and adds noise to the outputs. In the local model each person randomizes their own data before it leaves their device, so no one has to be trusted. Warner's (1965) randomized response is the oldest local technique, and Kasiviswanathan et al. (2011) proved that local algorithms are strictly weaker than central ones for some tasks. In practice local DP needs far more data for the same accuracy: for estimating frequencies the error of local protocols shrinks only with the square root of the number of users (Wang et al., 2017). Google's RAPPOR is a large deployment of the local model (Erlingsson, Pihur and Korolova, 2014), while the 2020 US Census used the central model (Abowd et al., 2022).

## 2.4 Attacks that DP defends against

Two kinds of attack motivate DP. Reconstruction attacks show that answering many aggregate queries accurately reveals the underlying records (Dinur and Nissim, 2003). Differencing attacks are the simplest case: two queries that differ only by one person reveal that person's value through their difference. Membership inference attacks ask whether a person's record was in a dataset or a model's training data (Homer et al., 2008; Shokri et al., 2017). DP bounds the success of all of these, because by definition the output barely depends on any single record. This project tests the differencing attack directly, as the proposal planned.

## 2.5 Gap addressed by this project

The theory of DP is mature, but practitioners still lack simple, concrete evidence of what a given ε costs and buys on ordinary data. This project supplies that evidence on one well-known public dataset, measuring accuracy and attack success side by side, and translates the results into guidance for organizations working under Canadian privacy law.

# Chapter 3: Methodology

## 3.1 Data

All experiments use the UCI Adult dataset (Becker and Kohavi, 1996), downloaded from OpenML (dataset "adult", version 2). It holds 48,842 records and 15 attributes from the 1994 US Census, including age, education, sex, hours worked per week, native country and an income class (at most or above US$50,000). It was chosen because it is public, widely used in privacy research and contains the kind of personal attributes organizations hold.

## 3.2 Baseline statistics

Four statistics were computed without any protection and used as the ground truth:

| Statistic | True value |
| --- | --- |
| People earning >50K | 11,687 |
| Number of women | 16,192 |
| Mean age (years) | 38.64 |
| Mean hours worked per week | 40.42 |

## 3.3 Privacy setting

Neighbouring datasets are taken to differ in one person's record, and the number of records n is treated as public, as it is in most published tables. A count then has sensitivity 1. For a mean, each value is first clipped to a fixed range [L, U], so that one person can change the sum by at most U − L and the mean by at most (U − L)/n. Age was clipped to [17, 90] and hours to [1, 99], the ranges observed in the data. A real deployment would fix these bounds from domain knowledge, because bounds read from the data can themselves leak information.

## 3.4 Experiments

Each experiment matches an objective in the proposal. All were run in Python (pandas, NumPy, scikit-learn, Matplotlib) in the project notebook, with a fixed random seed so that every number below can be reproduced.

- **Experiment A, accuracy against ε (Objective 2).** The Laplace mechanism was applied to the four statistics at ε = 0.01, 0.05, 0.1, 0.5, 1, 5 and 10, with 1,000 independent releases at each setting. Error is the mean absolute difference from the true value, also reported relative to it. The >50K count was then released inside groups of very different sizes at ε = 0.1 and 1 to measure the effect of group size.
- **Experiment B, Laplace against Gaussian (Objective 4).** Both mechanisms were applied to a single count at ε between 0.1 and 0.9, with δ = 10⁻⁵ for the Gaussian, using the classic calibration (valid for ε < 1). They were then compared when k = 1, 4, 16 or 64 counts that one person can each change by 1 are released together under one total ε = 0.9.
- **Experiment C, central against local DP (Objective 5).** The share of people earning >50K was estimated in the central model (Laplace noise on the count) and in the local model, where each person reports their true income class with probability p = e^ε/(1 + e^ε) and the curator corrects the observed share with (share − (1 − p))/(2p − 1). Each setting was repeated 200 times at ε = 0.1, 0.5, 1, 2 and 5, and the local model was also run on random samples of 500 and 5,000 people at ε = 1.
- **Experiment D, differencing attack (Objective 3).** An attacker asks for the number of people earning >50K and for the same number excluding one target, and guesses the target earns >50K when the difference exceeds 0.5. Targets were drawn half from each income class, so blind guessing succeeds 50% of the time. Each query receives Laplace noise at ε per query, so the attack uses a total of 2ε. Each setting was run 20,000 times. Success was compared with the ceiling DP guarantees for such targets, e^(2ε)/(1 + e^(2ε)).

# Chapter 4: Results

## 4.1 Accuracy falls as privacy rises, exactly as theory predicts

The first experiment in the notebook released the >50K count 100 times at each of five privacy levels. The average error was 9.67 people at ε = 0.1, 2.05 at ε = 0.5, 1.19 at ε = 1, 0.22 at ε = 5 and 0.10 at ε = 10. Experiment A repeated this with 1,000 runs and a wider range (Table 4.1 and Figure 4.1).

| ε | Mean absolute error (people) | Relative error | 95% of errors below |
| --- | --- | --- | --- |
| 0.01 | 98.6 | 0.84% | 303.0 |
| 0.05 | 20.1 | 0.17% | 58.1 |
| 0.1 | 9.9 | 0.085% | 30.7 |
| 0.5 | 1.93 | 0.016% | 5.8 |
| 1 | 0.95 | 0.008% | 2.9 |
| 5 | 0.21 | 0.002% | 0.61 |
| 10 | 0.10 | 0.001% | 0.28 |

*Table 4.1: Laplace error on the count of people earning >50K (true value 11,687), 1,000 runs per ε.*

The measured error follows the theoretical value 1/ε almost exactly across three orders of magnitude (Figure 4.1, left). Tightening privacy tenfold multiplies the error tenfold. Because the dataset is large, even ε = 0.01 leaves the count within 1% of the truth on average.

![](results/fig1_laplace_error.png)

*Figure 4.1: Left, average error of the >50K count against ε with the theoretical line 1/ε. Right, relative error of all four statistics.*

The two means are even more accurate, because their sensitivity is divided by the number of records. At ε = 0.1 the average error of the mean age is 0.015 years and that of the mean hours per week 0.019 hours. At ε = 0.01 they are 0.15 years and 0.20 hours. On a dataset of this size, DP costs almost nothing for national-level statistics.

## 4.2 Small groups pay the price

The picture changes for small groups (Table 4.2). The noise is the same size whatever the group, about 10 people at ε = 0.1, so its relative effect grows as the true count shrinks.

| Group | People | True >50K count | Relative error at ε = 0.1 | Relative error at ε = 1 |
| --- | --- | --- | --- | --- |
| Whole dataset | 48,842 | 11,687 | 0.08% | 0.009% |
| Women | 16,192 | 1,769 | 0.58% | 0.06% |
| Doctorate holders | 594 | 431 | 2.3% | 0.22% |
| Born in Canada | 182 | 63 | 15.9% | 1.6% |
| Born in the Netherlands | 1 | 0 | about 10 people of noise | about 1 person of noise |

*Table 4.2: Laplace error on the >50K count inside groups of different sizes.*

For the 182 people born in Canada, ε = 0.1 produces an average error of 16%, which would make the figure unreliable for planning. The single person born in the Netherlands shows the other side of the tradeoff: their group's count is now dominated by noise, which is exactly what protects them.

## 4.3 Laplace is better for one statistic, Gaussian for many

For a single count, the Laplace mechanism was three to four times more accurate than the classic Gaussian at every ε tested (Table 4.3). The Gaussian pays for the δ = 10⁻⁵ allowance and the √(2 ln(1.25/δ)) ≈ 4.8 factor in its calibration.

| Release (ε) | Laplace error | Gaussian error | More accurate |
| --- | --- | --- | --- |
| One count (0.1) | 10.1 | 37.8 | Laplace |
| One count (0.5) | 2.0 | 7.4 | Laplace |
| One count (0.9) | 1.15 | 4.63 | Laplace |
| 4 counts together (0.9) | 4.4 | 8.6 | Laplace |
| 16 counts together (0.9) | 18.0 | 17.2 | Gaussian |
| 64 counts together (0.9) | 71.0 | 34.3 | Gaussian |

*Table 4.3: Average absolute error per count, Laplace against Gaussian (δ = 10⁻⁵).*

When one person can affect many released values, the ranking reverses. Laplace noise grows with the number of counts k, while Gaussian noise grows only with √k. The two cross between 4 and 16 counts; at 64 counts the Gaussian error is half the Laplace error (Figure 4.2).

![](results/fig2_laplace_vs_gaussian.png)

*Figure 4.2: Left, one count. Right, many counts released together under a total ε of 0.9.*

## 4.4 Local DP costs two orders of magnitude in accuracy

Removing the trusted curator was very expensive (Table 4.4, Figure 4.3). At every ε the local model's error was 74 to 180 times that of the central model. At ε = 1 the central estimate of the >50K count was off by about 1 person, and the local estimate by about 182.

| ε | Central error (people) | Local error (people) | Local ÷ central |
| --- | --- | --- | --- |
| 0.1 | 10.3 | 1,778 | 172 |
| 0.5 | 1.8 | 327 | 180 |
| 1 | 1.0 | 182 | 173 |
| 2 | 0.46 | 79 | 173 |
| 5 | 0.21 | 15.4 | 74 |

*Table 4.4: Error in the count of people earning >50K, 200 runs per ε.*

![](results/fig3_central_vs_local.png)

*Figure 4.3: Central against local DP on the full dataset.*

The local model also depends heavily on the number of people. At ε = 1, its error in the estimated share earning >50K was 3.2 percentage points with 500 people, 1.1 with 5,000 and 0.36 with all 48,842. The central model's error was 0.19, 0.02 and 0.002 points for the same samples.

## 4.5 DP turns a certain attack into a near guess

Without DP, the differencing attack learned the target's income class every time. With DP its success fell sharply as ε shrank, and it always stayed below the ceiling that DP guarantees (Table 4.5, Figure 4.4).

| ε per query | Total ε | Attack success | DP ceiling |
| --- | --- | --- | --- |
| No DP | none | 100% | 100% |
| 0.01 | 0.02 | 50.0% | 50.5% |
| 0.1 | 0.2 | 51.6% | 55.0% |
| 0.5 | 1 | 56.4% | 73.1% |
| 1 | 2 | 62.2% | 88.1% |
| 2 | 4 | 72.8% | 98.2% |
| 5 | 10 | 90.8% | 99.995% |

*Table 4.5: Differencing attack success on targets split evenly between income classes (blind guessing: 50%), 20,000 trials per setting.*

At a total ε of 0.2 the attacker does barely better than a coin toss. At a total ε of 10 the attack succeeds 91% of the time, so a large ε gives little real protection against this attack.

![](results/fig4_differencing_attack.png)

*Figure 4.4: Attack success against the total ε spent on the two queries.*

# Chapter 5: Discussion

## 5.1 What the results mean

The experiments answer the research questions from Chapter 1.

1. **Accuracy against ε (RQ1).** Error grew in proportion to 1/ε, as theory predicts. On a dataset of 48,842 people, national counts and means stayed accurate even at ε = 0.01, but counts for groups of a few hundred people became unreliable at ε = 0.1 (16% error for the 182 people born in Canada). The question an organization has to ask is therefore not "which ε?" alone but "which ε for the smallest group we intend to publish?".
2. **Protection against ε (RQ2).** DP turned a differencing attack that always works into one that is little better than guessing at small ε. The measured success sat well below the DP ceiling, because the ceiling covers the best possible attacker and ours used a simple threshold. At a total ε of 4 the attack already succeeded 73% of the time, and 91% at 10, so very large budgets buy little protection.
3. **Laplace against Gaussian (RQ3).** Laplace was clearly better for one or a few statistics. Gaussian became better once a person could affect more than about 10 released values. The choice of mechanism should follow the shape of the release, not habit.
4. **Central against local (RQ4).** The local model, which removes the need to trust the data holder, cost about two orders of magnitude in accuracy and only worked on large samples. It suits telemetry from millions of users, not a survey of a few hundred people.
5. **Implications for organizations (RQ5).** These are taken up in Section 5.2 and Appendix A.

The two halves of the tradeoff move together. On this data, a total ε between about 0.2 and 1 kept the differencing attack close to guessing (52% to 56%), and a single national count released at ε between 0.1 and 1 stayed within 1 to 10 people of the truth on average. That range is a reasonable starting point for releases like these, and the subgroup results show when it is not enough.

## 5.2 Relevance to Canadian privacy law

PIPEDA applies to personal information that private-sector organizations collect, use or disclose in the course of commercial activities (s. 4(1)(a)), and defines personal information as "information about an identifiable individual" (s. 2(1)). Two of its Schedule 1 principles bear directly on releasing statistics. Principle 4.7 requires personal information to be "protected by security safeguards appropriate to the sensitivity of the information", and clause 4.7.2 adds that "more sensitive information should be safeguarded by a higher level of protection". Clause 4.5.3 says that information no longer required "should be destroyed, erased, or made anonymous". Under section 5(2), "should" in Schedule 1 is a recommendation, not an obligation.

PIPEDA's definitions in section 2(1) do not define de-identified or anonymized information. Bill C-27, which would have replaced Part 1 of PIPEDA with the Consumer Privacy Protection Act, was still in committee when the 44th Parliament's first session ended on 6 January 2025 (Parliament of Canada, n.d.). An organization therefore cannot point to a statutory definition of "anonymous" to show that a release is safe.

Differential privacy helps in two ways here. First, it gives a measurable answer to the question of whether an output is still "about an identifiable individual": Experiment D shows how ε limits what an attacker can learn about one person, which is evidence a safeguard is working, not just an assertion. Second, ε gives Principle 4.7's "appropriate to the sensitivity" a concrete dial, so more sensitive data can be released at a smaller ε. DP does not settle the legal question by itself. The law is technology-neutral, the regulator has not, to our knowledge, set any ε, and DP does nothing about the other principles, such as consent and limiting collection. A DP release with a very large ε protects little, as the attack results show.

## 5.3 Limitations

- **One dataset.** Adult is a single, fairly large public dataset. The absolute errors depend only on ε and sensitivity, so they carry over, but relative errors and the attack baseline depend on the data.
- **Classic Gaussian calibration.** The comparison used the classic Gaussian formula, which overstates the noise needed. The analytic Gaussian mechanism (Balle and Wang, 2018) would narrow the gap with Laplace and extend the comparison above ε = 1.
- **Simple attacker.** The differencing attacker used a fixed threshold. A stronger attacker could approach, but not exceed, the DP ceiling reported alongside the results.
- **Public group sizes and bounds.** Group sizes and clipping bounds were treated as public. In a real release they would need their own protection or to be fixed in advance.
- **Extension not attempted.** The membership inference attack on a trained model, listed in the proposal as an extension, was not carried out.

# Chapter 6: Conclusion

This project measured both sides of differential privacy's tradeoff on the UCI Adult dataset. Accuracy fell exactly as theory predicts, in proportion to 1/ε. On 48,842 records, national statistics stayed accurate even at strong privacy, but small groups paid a high price. Protection behaved as promised: a differencing attack that always succeeds without DP was held close to guessing at a total ε of about 0.2 to 1, and always stayed below the bound the definition guarantees. Laplace noise was the better choice for single statistics and Gaussian noise for many, and the local model's freedom from trust cost about two orders of magnitude in accuracy.

For organizations, the practical lesson is that ε should be chosen for the smallest group they intend to publish and the total number of releases they expect, then recorded and defended as a safeguard. Under PIPEDA, where "anonymous" has no statutory definition, that kind of measurable evidence is more defensible than removing names. Future work should repeat the comparison with the analytic Gaussian mechanism, add the membership inference attack on a trained model, and test the guidance on smaller, more sensitive datasets.

# Appendix A: A Plain-Language Guide to Choosing a Privacy Level

**What ε means.** ε (epsilon) is a privacy dial. It limits how much any published result can depend on one person. A smaller ε adds more random noise, protects people more and makes results less precise.

**How much noise to expect.** For a count of people, the published number is off by about 1/ε on average: about 10 people at ε = 0.1, 1 person at ε = 1, and 0.1 people at ε = 10. That noise does not shrink for small groups, so it matters far more for a group of 50 than for a group of 50,000.

**What ε buys in protection.** In our tests, an attacker trying to learn one person's income from two counts was right:
- 100% of the time with no DP;
- about 52% (barely better than a coin toss) with a total ε of 0.2;
- about 56% with a total ε of 1;
- about 91% with a total ε of 10.

**A practical starting point.**
1. Decide the smallest group you will publish. If it has fewer than a few hundred people, expect large relative errors at ε below 1, or do not publish it separately.
2. Set a total budget for everything released from the dataset, not for each table, because privacy losses add up. A total ε between 0.1 and 1 gave strong protection and still accurate national figures in our tests.
3. Use the Laplace mechanism for a few statistics and the Gaussian mechanism when releasing many values that one person can affect.
4. Use central DP when one organization can be trusted to hold the raw data. Use local DP only when there are many thousands of contributors and no one can be trusted.
5. Publish the mechanism and ε you used. Doing so does not weaken the protection, and it lets users account for the noise.

**What DP does not do.** It does not stop conclusions about groups, it does not replace consent or security, and a very large ε gives very little protection.

# Appendix B: Reproducibility

All code is in `DP.ipynb`. Cells 1 to 10 are the original single-count experiment. Cells 11 to 20 run Experiments A to D with a fixed random seed (2026) and write every table in this report to `results/` as CSV files, together with Figures 4.1 to 4.4. The data are downloaded from OpenML (dataset "adult", version 2) when the notebook runs.
