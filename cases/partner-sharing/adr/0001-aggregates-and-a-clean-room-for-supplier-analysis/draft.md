# Aggregates and a Clean Room for Supplier Analysis

2028-03-06
<a id="sec-context"></a>

# Context and Problem Statement

On 7 February 2028 a large food supplier asked for our basket data [1]. It wants to see which products its customers buy together, how promotions change buying and how loyalty members in different regions respond. It offered to fund joint promotions in return. The commercial team wanted to agree within a month [2].

The privacy office asked the supplier what it needed. The answer was patterns, not people [2]. Our loyalty notice does not cover sharing with suppliers, and the supplier does not need identities.

How do we give the supplier the patterns it needs, so that no customer can be traced from what it receives?

This document follows [MADR 4.0.0](https://adr.github.io/madr/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-drivers"></a>

# Decision Drivers

- **Purpose.** The technique follows what the recipient needs, not what it asks for [3].
- **Re-identification risk.** Pseudonymized data is still personal data under the GDPR; anonymous data is data no one can reasonably link back [4].
- **Utility.** Promotion analysis needs our baskets and the supplier's promotion calendar together.
- **Speed.** A deal within weeks, not a programme.

<a id="sec-options"></a>

# Considered Options

1. Pseudonymized basket extract
2. Aggregated monthly reports
3. Clean room with approved templates
4. Synthetic basket data

<a id="sec-outcome"></a>

# Decision Outcome

Chosen option: **"Aggregated monthly reports"** for standard questions, together with **"Clean room with approved templates"** for promotion analysis, because together they answer the supplier's questions while no record-level data leaves the retailer [2].

<a id="tbl-options"></a>**Table 1.** The options and their evidence [2]

| Option | What the supplier gets | Re-identification risk | Decision |
| :--- | :--- | :--- | :--- |
| Pseudonymized basket extract | Record-level baskets | High: 14 of 50 matched in a test | Rejected |
| Aggregated monthly reports | Fixed tables by region and segment | Low with groups of 50 or more | Accepted for standard questions |
| Clean room with templates | Approved analyses on combined data | Low with output controls | Accepted for promotion analysis |
| Synthetic basket data | Record-level synthetic baskets | Needs checks; utility uncertain | Deferred |

**How the clean room works.** The supplier loads its promotion calendar. We load baskets under the pseudonymous analytics key, never the enterprise identifier. Three templates are approved: promotion uplift, cross-purchase within the supplier's own categories, and regional response [1]. Every output is checked for a minimum group of 50 customers, and smaller results are suppressed [2]. A new template should be reviewed by the privacy office before its first run [1].

<a id="sec-consequences"></a>

## Consequences

- Good, because no record-level customer data leaves the retailer.
- Good, because the supplier gets the analyses it asked for in a form we control.
- Neutral, because producing aggregates and clean-room outputs from pseudonymized baskets is further processing for a purpose other than the one for which loyalty data was collected, joint promotion analysis. Without consent or a law to rely on, it is allowed only if it passes the compatibility test of GDPR Article 6(4). We ran that test: (a) the link between purposes is close, since the members' notice already covers the retailer's own analysis of the programme; (b) the context is a loyalty relationship in which members expect their purchases to shape offers, not to be handed to a supplier, so no member-level data goes to the supplier; (c) baskets can reveal health or religion, so products on the sensitive categories list are excluded from every template; (d) the possible consequences for members are limited, because the supplier receives only counts and rates for groups of 50 or more; and (e) the safeguards are pseudonymization under the analytics key and aggregation with a minimum group and suppression [4] [1]. We conclude that the aggregate analysis is compatible with the original purpose. We also document a legitimate interest assessment (Article 6(1)(f)) for the analysis, and the privacy notice for members is updated before go-live to describe it [2].
- Neutral, because the roles are fixed: the retailer is the controller, and the platform provider that operates the clean room for us is our processor under a processing contract (GDPR Article 28) [2]. We assessed whether the supplier would be a joint controller under Article 26, which turns on whether it jointly determines the purposes and the means of the processing, not on whether it sees personal data. The supplier funds the promotions and has an interest in the analysis, so we looked at who decides. The retailer alone decides which templates exist, what data is loaded, the minimum group, the suppression rules and the platform that runs them. The supplier may propose a template, but a proposal is only a request: the privacy office and the commerce director decide whether it is built and run, and they can refuse it. On these facts the supplier does not determine purposes or means of the processing of the baskets, and it is not a joint controller [4] [1]. If the facts change, for example if the supplier gains a say over templates, data or parameters, we conclude an arrangement under Article 26 before the change takes effect.
- Neutral, because the baskets of about 4.6 million members [5] can reveal health or religion. The privacy office therefore carries out a data protection impact assessment under Article 35, on the advice of the data protection officer, and go-live waits for its completion. This decision stands only if the assessment finds the residual risk acceptable; otherwise it is revisited, and prior consultation under Article 36 is considered [4] [1].
- Bad, because the programme goes live in about seven weeks instead of four.
- Bad, because some local questions cannot be answered: results for groups below the minimum are suppressed.
- Neutral, because the contract bans re-identification attempts and onward sharing and gives us audit rights; the clean room makes the ban checkable, not unnecessary [2].

<a id="sec-confirmation"></a>

## Confirmation

The privacy office reviews every output of the first three months [2], and a new template should be reviewed before it runs [1]. As release review, the commerce director and the privacy office approve the outputs released to the supplier; the data protection officer advises and monitors [6]. The decision is revisited if the supplier asks for record-level data, or if synthetic baskets pass a utility and privacy test.

<a id="sec-pros-cons"></a>

# Pros and Cons of the Options

<a id="sec-option-extract"></a>

## Pseudonymized basket extract

- Good, because it is what the supplier asked for and the quickest to deliver.
- Bad, because a motivated intruder test re-identified 14 of 50 sampled baskets by combining store, date, time and a few rare products with public posts and loyalty receipts [2] [1].
- Bad, because the same Article 6(4) test fails for it: record-level baskets would go to the supplier, the test showed that pseudonymization alone does not protect them, and the loyalty notice does not cover sharing with suppliers, so it would be a further purpose incompatible with the one for which loyalty data was collected (GDPR Articles 5(1)(b) and 6(4)) [4].

<a id="sec-option-aggregates"></a>

## Aggregated monthly reports

- Good, because fixed tables by region and segment with groups of 50 or more carry a low risk [2].
- Bad, because they cannot combine our baskets with the supplier's promotions.

<a id="sec-option-clean-room"></a>

## Clean room with templates

- Good, because approved analyses run on combined data and only checked results come out [7].
- Bad, because templates and output checks need review time, and a careless template can leak small groups.

<a id="sec-option-synthetic"></a>

## Synthetic basket data

- Good, because it is record-level without being real.
- Bad, because nobody yet knows whether synthetic baskets keep the patterns that matter, and near-copies of real records must be found and removed [8].

<a id="sec-more"></a>

# More Information

The test followed the motivated intruder approach of the UK Information Commissioner's guidance on anonymisation [9]; the EU-level reference on anonymisation techniques is the Article 29 Working Party's Opinion 05/2014 [10]. The design of the outputs is examined in the threat model of the sharing design.

# References

1. DocForge data governance examples (2026). *Patterns, not people: illustrative assumptions (cases/partner-sharing/assumptions.yaml)*.
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 11.6: Worked Example — Sharing Basket Data with a Supplier*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch11-de-identification-and-obfuscation.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 11.2: Choosing a Technique by Purpose*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch11-de-identification-and-obfuscation.qmd
4. European Union (2016). *Regulation (EU) 2016/679 (General Data Protection Regulation): Articles 5, 6, 26, 28 and 35 and Recital 26*. https://eur-lex.europa.eu/eli/reg/2016/679/oj
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 13.6: Worked Example — Moving Loyalty Data to a New Region*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch13-sovereignty-transfers-and-sharing.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 11.3: Re-identification Risk*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch11-de-identification-and-obfuscation.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 11.5: Privacy-Enhancing Technologies*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch11-de-identification-and-obfuscation.qmd
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 11.4: Synthetic Data*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch11-de-identification-and-obfuscation.qmd
9. Information Commissioner's Office (2025). *Anonymisation guidance (UK GDPR guidance and resources: data sharing)*. https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/data-sharing/anonymisation/about-this-guidance/
10. Article 29 Data Protection Working Party (2014). *Opinion 05/2014 on Anonymisation Techniques (WP216)*. https://ec.europa.eu/justice/article-29/documentation/opinion-recommendation/files/2014/wp216_en.pdf
