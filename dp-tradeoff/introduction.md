# Understanding the Privacy-Accuracy Tradeoff of Differential Privacy

# Chapter 1: Introduction

## 1.1 Background

Governments, hospitals, banks, telecom operators and researchers now base major decisions on large datasets about individuals. Health records guide disease surveillance and the allocation of resources, mobile money transactions shape credit scoring, and census and survey microdata drive planning and policy. Most of the value of these datasets comes from analysing them, sharing them and publishing statistics drawn from them.

The same records hold sensitive facts about real people, such as diagnoses, incomes, locations and family structures, and every statistic released, model trained or dataset shared can leak information about the individuals behind it. Organizations therefore need to extract useful knowledge from personal data while the people in that data expect, and are legally entitled to, protection from disclosure.

For decades the standard response was de-identification: remove names and identifiers, then release or analyse what remains. A long line of research has shown that this protection is weak. This project studies differential privacy (DP), a mathematical framework with provable privacy guarantees, and concentrates on its main cost, the loss of accuracy that comes with stronger privacy.

## 1.2 Why Anonymization Alone Is Not Sufficient

Removing direct identifiers does not make a dataset anonymous. The attributes that remain, called quasi-identifiers, can often be combined with outside data to single out a person. Such linkage attacks have repeatedly defeated real data releases.

Sweeney (2000) estimated that about 87% of the US population could be uniquely identified by three attributes: 5-digit ZIP code, sex and date of birth. She demonstrated the risk by linking a "de-identified" Massachusetts hospital dataset to a public voter roll and recovering the medical records of the state governor (Sweeney, 2002). Later work found that the problem grows as datasets become richer. Four spatio-temporal points are enough to identify about 95% of people in a mobile phone dataset (de Montjoye et al., 2013), and with 15 demographic attributes, 99.98% of Americans could be correctly re-identified in any dataset (Rocher, Hendrickx and de Montjoye, 2019).

| Case | Year | Released data | How it was broken |
| --- | --- | --- | --- |
| Massachusetts GIC hospital records | 1997 | Health records with names removed | Linked to a voter list on ZIP code, sex and birth date (Sweeney, 2002) |
| AOL search logs | 2006 | 20 million queries, users replaced by numbers | Journalists identified a user from the content of her own searches (Barbaro and Zeller, 2006) |
| Netflix Prize | 2006 to 2008 | Movie ratings with user IDs removed | Matched to public IMDb ratings using a few ratings and approximate dates (Narayanan and Shmatikov, 2008) |
| NYC taxi trips | 2014 | Trip records with hashed licence numbers | The hashes were reversed by brute force; trips were then linked to individuals |
| Genome-wide association studies | 2008 | Aggregate allele frequencies only | Presence of an individual in a case group could be inferred from the summary statistics (Homer et al., 2008) |

The genome-wide association case is the most relevant to this project, because it shows that aggregate statistics can leak membership even when no individual rows are released. Dinur and Nissim (2003) proved that answering too many counting queries too accurately lets an attacker reconstruct most of the underlying database. The US Census Bureau confirmed the risk in practice: after running reconstruction experiments on its own published 2010 tables, it concluded that its traditional methods could no longer defend against reconstruction and re-identification.

Stronger syntactic models were proposed in response. k-anonymity requires each record to be indistinguishable from at least k−1 others on its quasi-identifiers (Sweeney, 2002), and l-diversity and t-closeness add conditions on the sensitive attribute (Machanavajjhala et al., 2007; Li, Li and Venkatasubramanian, 2007). These models share three weaknesses:

- They assume the data holder knows which attributes are quasi-identifiers, which is impossible when attackers bring unknown auxiliary data.
- They protect a single release, and several releases of the same data can be combined to break them.
- They describe a property of the output table, not of the process that produced it, so they give no guarantee against an attacker with background knowledge.

Privacy therefore cannot be judged by inspecting a released dataset. It has to be a property of the algorithm that produces the output, and it must hold whatever the attacker already knows. Differential privacy was designed around this requirement.

## 1.3 Why Organizations Need Privacy-Preserving Data Analysis

Organizations cannot simply stop using personal data, and the old way of using it is no longer safe. Privacy-preserving data analysis keeps the value of the data while limiting what can be learned about any one person. Five pressures make it necessary.

The first is legal. Data protection laws place duties on anyone who processes personal data. In Ghana, the [Data Protection Act, 2012 (Act 843)](https://dataprotection.org.gh/compliance/) sets the rules for collecting, using, disclosing and caring for personal data and is enforced by the Data Protection Commission. Data controllers must register with the Commission and notify breaches without undue delay. In Canada, where this project is based, the Personal Information Protection and Electronic Documents Act (PIPEDA) applies to personal information that private-sector organizations collect, use or disclose in the course of commercial activities. It defines personal information as "information about an identifiable individual" (s. 2(1)) and requires it to be "protected by security safeguards appropriate to the sensitivity of the information" (Schedule 1, Principle 4.7). In Europe, the General Data Protection Regulation (GDPR) treats pseudonymised data as personal data, and only truly anonymous data falls outside its scope (Recital 26). Because de-identification is unreliable (Section 1.2), organizations need methods whose protection can be demonstrated.

The second is public trust. People share accurate data only when they believe it will be protected. The US Census Bureau reports that privacy and confidentiality concerns are among the reasons most often given for refusing to take part in surveys, and lower participation produces less representative data and worse decisions. The same holds for patients, mobile money users and research participants in Ghana and elsewhere.

The third is data sharing. Much of the value of data comes from combining it across institutions: hospitals with research centres, ministries with statistical offices, companies with regulators. Each transfer is a new exposure. Privacy-preserving methods allow statistics, models or synthetic data to be shared in place of raw records.

The fourth comes from machine learning. Trained models can memorise and leak their training data. Membership inference attacks can tell whether a person's record was used to train a model, and some models can be prompted to reproduce training examples. As organizations deploy models built on health, financial and behavioural data, the model itself becomes a channel for disclosure.

The fifth is the cost of breaches and repeated releases. A breach or a successful re-identification damages reputation and can bring legal penalties. Organizations also publish many statistics from the same data over time, and each release adds to the total leakage, so they need a way to measure and budget cumulative privacy loss across releases.

Taken together, these pressures call for a privacy method that is provable, holds up against unknown auxiliary data and composes across many analyses. Differential privacy meets all three requirements, which is why national statistical offices and large technology firms have adopted it.

## 1.4 Overview of Differential Privacy

Differential privacy, introduced by Dwork, McSherry, Nissim and Smith (2006), treats privacy as a property of the analysis, which is what Section 1.2 calls for. It requires the result of an analysis to be almost the same whether or not any single individual's record is in the dataset. If one person's data barely changes the output, an observer learns almost nothing specific about that person, whatever else the observer knows.

### Formal definition

Two datasets D and D′ are neighbours if they differ in the record of one individual. A randomized algorithm M satisfies ε-differential privacy if, for all neighbouring D and D′ and every set of possible outputs S:

$$
\Pr[\mathcal{M}(D) \in S] \;\le\; e^{\varepsilon} \cdot \Pr[\mathcal{M}(D') \in S]
$$

The parameter ε (epsilon), called the privacy budget, bounds how much any one person can shift the output distribution, and a smaller ε means stronger privacy. The relaxed form, (ε, δ)-differential privacy, allows the bound to fail with a small probability δ, usually set well below 1/n for a dataset of n records (Dwork and Roth, 2014).

### How it is achieved

DP adds carefully calibrated random noise to the result. The amount of noise depends on the sensitivity of the query, the most that one person's record can change its answer. A count has sensitivity 1, since adding or removing a person changes it by at most one.

- **Laplace mechanism:** adds noise drawn from a Laplace distribution with scale Δf/ε, where Δf is the sensitivity. It gives pure ε-DP and suits counts, sums and histograms.
- **Gaussian mechanism:** adds normally distributed noise and gives (ε, δ)-DP. It behaves better when many statistics are released together.
- **Exponential mechanism:** selects a non-numeric output, such as the best category or model, with probability weighted by a quality score (McSherry and Talwar, 2007).
- **Randomized response and local DP:** each person perturbs their own data before sending it, so the collector never sees true values (Warner, 1965; Erlingsson, Pihur and Korolova, 2014).
- **DP-SGD:** clips each example's gradient and adds noise during training, giving DP guarantees for machine learning models (Abadi et al., 2016).

### Properties that make DP useful

- **Robustness to auxiliary information:** the guarantee holds whatever outside data an attacker has, which answers the linkage attacks in Section 1.2.
- **Composition:** running mechanisms with budgets ε₁ and ε₂ on the same data gives at most (ε₁ + ε₂)-DP, so the total privacy loss across many releases can be tracked and capped.
- **Post-processing immunity:** any computation on a DP output stays DP. Rounding, cleaning or modelling the noisy results cannot weaken the guarantee.
- **Transparency:** the mechanism and ε can be published without weakening protection, so analysts can account for the noise in their inferences.

### Adoption in practice

DP is now used in large deployments. Google uses local DP in RAPPOR to collect Chrome usage statistics (Erlingsson, Pihur and Korolova, 2014), Apple applies it to keyboard and emoji usage data, and Microsoft to Windows telemetry. The largest deployment is the 2020 US Census. The Census Bureau [built its 2020 Disclosure Avoidance System on differential privacy](https://www.census.gov/programs-surveys/decennial-census/disclosure-avoidance.2020.html), replacing data swapping, to protect all 2020 Census data products except the state-level apportionment counts (Abowd et al., 2022).

### The privacy-accuracy tradeoff

The noise that hides any individual also blurs the true answer, and it grows as ε shrinks. For a single count under the Laplace mechanism, the expected absolute error is 1/ε: about 10 people at ε = 0.1 and 1 person at ε = 1. Small subgroups, rare categories and fine geographic areas suffer most, because the same noise is large relative to a small true count. Users of small-area and minority population data criticised the 2020 Census on exactly this point.

Accuracy depends on more than ε. Dataset size, query sensitivity, the number of queries sharing the budget, the choice of mechanism and post-processing all affect accuracy at a given level of privacy, and choosing ε remains a policy decision with no universal answer. This project sets out to measure how these factors affect accuracy.

## 1.5 Problem Statement, Objectives and Research Questions

### Problem statement

Differential privacy offers provable protection, but its usefulness depends on how much accuracy it costs for a given task, and practitioners rarely know that cost in advance. The same ε can give near-perfect results on a large national count and unusable results for a small district or rare subgroup. Without empirical evidence of how ε, dataset size, query type and mechanism interact, organizations risk two failures: choosing an ε so large that privacy is weak, or so small that outputs are useless.

### Objectives

The main objective is to measure how differential privacy trades accuracy for protection on a real dataset, and to explain what that means in practice. The specific objectives, set in the project proposal, are to:

1. Understand differential privacy, including the privacy budget ε and what DP can and cannot protect against.
2. Compare results with and without DP: produce baseline statistics on a public dataset, repeat them under DP at several privacy levels, and measure the loss of accuracy.
3. Evaluate the effect on privacy by running a differencing attack, in which an attacker compares two query results to learn about one person, with and without DP.
4. Compare two ways of adding noise, the Laplace and Gaussian mechanisms, on the same statistics at the same privacy level.
5. Compare the central and local models of DP, both in who must be trusted and in accuracy on the same data.
6. Communicate the findings in a plain-language guide to choosing a privacy level.

### Research questions

1. How does the accuracy of differentially private statistics change as the privacy budget ε decreases, and how does group size change that answer?
2. How well does DP stop a differencing attack at different values of ε?
3. How do the Laplace and Gaussian mechanisms compare in accuracy at the same privacy level?
4. How much accuracy does the local model cost compared with the central model?
5. What do these results mean for an organization choosing ε under laws such as PIPEDA?

### Significance

The results will give data custodians, such as health services, statistical offices and financial institutions, evidence for setting privacy budgets instead of guessing. They will also show where DP is practical today and where its accuracy losses are too high, which helps organizations meet obligations under laws such as Canada's PIPEDA and Ghana's Act 843 without giving up the value of their data.

## References

Abadi, M., Chu, A., Goodfellow, I., McMahan, H.B., Mironov, I., Talwar, K. and Zhang, L. (2016) 'Deep learning with differential privacy', *Proceedings of the 2016 ACM SIGSAC Conference on Computer and Communications Security*, pp. 308–318.

Abowd, J.M., Ashmead, R., Cumings-Menon, R., Garfinkel, S., et al. (2022) 'The 2020 Census Disclosure Avoidance System TopDown Algorithm', *Harvard Data Science Review*, Special Issue 2. [arXiv:2204.08986](https://arxiv.org/abs/2204.08986)

Barbaro, M. and Zeller, T. (2006) 'A face is exposed for AOL searcher No. 4417749', *The New York Times*, 9 August.

de Montjoye, Y.-A., Hidalgo, C.A., Verleysen, M. and Blondel, V.D. (2013) 'Unique in the crowd: the privacy bounds of human mobility', *Scientific Reports*, 3, 1376.

Dinur, I. and Nissim, K. (2003) 'Revealing information while preserving privacy', *Proceedings of the 22nd ACM Symposium on Principles of Database Systems (PODS)*, pp. 202–210.

Dwork, C., McSherry, F., Nissim, K. and Smith, A. (2006) 'Calibrating noise to sensitivity in private data analysis', *Theory of Cryptography Conference (TCC)*, LNCS 3876, pp. 265–284.

Dwork, C. and Roth, A. (2014) 'The algorithmic foundations of differential privacy', *Foundations and Trends in Theoretical Computer Science*, 9(3–4), pp. 211–407.

Erlingsson, Ú., Pihur, V. and Korolova, A. (2014) 'RAPPOR: randomized aggregatable privacy-preserving ordinal response', *Proceedings of the 2014 ACM SIGSAC Conference on Computer and Communications Security*, pp. 1054–1067.

European Parliament and Council (2016) *Regulation (EU) 2016/679 (General Data Protection Regulation)*, Recital 26.

Homer, N., Szelinger, S., Redman, M., et al. (2008) 'Resolving individuals contributing trace amounts of DNA to highly complex mixtures using high-density SNP genotyping microarrays', *PLoS Genetics*, 4(8), e1000167.

Li, N., Li, T. and Venkatasubramanian, S. (2007) 't-closeness: privacy beyond k-anonymity and l-diversity', *IEEE 23rd International Conference on Data Engineering*, pp. 106–115.

Machanavajjhala, A., Kifer, D., Gehrke, J. and Venkitasubramaniam, M. (2007) 'l-diversity: privacy beyond k-anonymity', *ACM Transactions on Knowledge Discovery from Data*, 1(1), 3.

McSherry, F. and Talwar, K. (2007) 'Mechanism design via differential privacy', *48th IEEE Symposium on Foundations of Computer Science (FOCS)*, pp. 94–103.

Narayanan, A. and Shmatikov, V. (2008) 'Robust de-anonymization of large sparse datasets', *IEEE Symposium on Security and Privacy*, pp. 111–125.

Republic of Ghana (2012) *Data Protection Act, 2012 (Act 843)*. [Data Protection Commission](https://dataprotection.org.gh/compliance/)

Rocher, L., Hendrickx, J.M. and de Montjoye, Y.-A. (2019) 'Estimating the success of re-identifications in incomplete datasets using generative models', *Nature Communications*, 10, 3069.

Sweeney, L. (2000) *Simple demographics often identify people uniquely*. Data Privacy Working Paper 3, Carnegie Mellon University.

Sweeney, L. (2002) 'k-anonymity: a model for protecting privacy', *International Journal of Uncertainty, Fuzziness and Knowledge-Based Systems*, 10(5), pp. 557–570.

U.S. Census Bureau (2023) *Disclosure Avoidance: Latest Frequently Asked Questions*. [census.gov](https://www.census.gov/about/policies/privacy/statistical_safeguards/data-protection-faq.html)

U.S. Census Bureau (n.d.) *Decennial Census Disclosure Avoidance: 2020*. [census.gov](https://www.census.gov/programs-surveys/decennial-census/disclosure-avoidance.2020.html)

Warner, S.L. (1965) 'Randomized response: a survey technique for eliminating evasive answer bias', *Journal of the American Statistical Association*, 60(309), pp. 63–69.
