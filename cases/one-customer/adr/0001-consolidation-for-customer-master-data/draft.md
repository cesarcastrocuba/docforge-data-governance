# Consolidation for Customer Master Data

2027-09-20
<a id="sec-context"></a>

# Context and Problem Statement

We hold 7.2 million customer accounts: 5.8 million of the original company and 1.4 million of the acquired chain [1]. The original company's own consolidation knows about 4.5 million distinct customers. Nobody knows how many of the acquired accounts belong to people we already know [1]. Customer accounts live in seven systems of record [2].

The business wants one loyalty programme within a year. The data protection officer wants every access and erasure request to reach both estates, from the first day of any change [1].

In which style should we manage customer master data, and does the same style fit products and suppliers? The style decides where master data is authored, where it is stored and who may change it [3].

This document follows [MADR 4.0.0](https://adr.github.io/madr/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-drivers"></a>

# Decision Drivers

- **Privacy first.** Requests must be complete before any customer sees a change.
- **Many channels create customers.** Stores, web shop, app, marketplace, contact centre and the loyalty programmes all create or change customer records.
- **Low intrusion in year one.** The acquired chain's systems were just integrated; changing them again would put the peak season at risk [4].
- **A profile is a risk.** A golden record concentrates personal data and needs strict access [5].
- **Effort fits value.** The most ambitious style for every domain leads to long, failing projects [3].

<a id="sec-options"></a>

# Considered Options

1. Registry: identifiers and cross-references only
2. Consolidation: golden records for privacy, loyalty and analytics, sources unchanged
3. Coexistence: golden records synchronized back to the sources
4. Centralized: customers authored in a hub and distributed to all systems

<a id="sec-outcome"></a>

# Decision Outcome

Chosen option: **"Consolidation: golden records for privacy, loyalty and analytics, sources unchanged"**, because it gives privacy requests one identifier within weeks and the loyalty merge one customer list, without changing seven operational systems in the year of the integration [3]. Consolidation usually serves analytics; here the golden records also feed two operational uses, privacy requests and the loyalty service, so the hub's publication is monitored like an operational service and restored within one working day, and privacy requests fall back to each source account while it is unavailable [4].

The style is chosen per domain. At the same forum meeting the owners of product and supplier data, each deciding for their own domain, confirmed the styles of the two other domains [3]:

<a id="tbl-styles"></a>**Table 1.** Style per domain [3] [4]

| Domain | Style | Why |
| :--- | :--- | :--- |
| Customer | Consolidation, revisited in 2029 | Many channels create customers; privacy needs one identifier first |
| Product | Centralized authoring in the product information system | One team owns it; suppliers deliver through one portal |
| Supplier | Centralized authoring in the ERP, dual approval and a call-back to a verified number for bank details | Fraud risk; a small, controlled population |

<a id="sec-consequences"></a>

## Consequences

- Good, because one enterprise identifier exists for every customer, and privacy requests use it before anyone else does.
- Good, because the loyalty merge reads one list of distinct customers.
- Good, because analytics gets a separate pseudonymous key, which analysts cannot resolve to the enterprise identifier, and stops using operational identifiers [6].
- Bad, because sources are not corrected. Quality reports go to each source owner, and errors persist in operations until they act [3].
- Bad, because the hub becomes Restricted data: a full profile of 5 million people or more, with access limited to the privacy office, the stewards and the loyalty service account, and logged privileged access for hub administrators [5].
- Neutral, because a household is defined for marketing separately and never merges people [1].

<a id="sec-confirmation"></a>

## Confirmation

The decision is confirmed when access requests reach both estates through the identifier, and when the steward review measures the false match rate on the uncertain pairs. A monthly sample of 2,000 automatically merged pairs, reviewed by stewards, measures it for the automatic band [5] [4]. The forum reviews the style for customers in 2029, when the sources may be ready for coexistence [4].

<a id="sec-pros-cons"></a>

# Pros and Cons of the Options

<a id="sec-option-registry"></a>

## Registry

- Good, because it is the least effort and changes no source.
- Good, because privacy requests can follow the cross-references.
- Bad, because there is no golden record: the loyalty merge would still need to decide which address, which birth date and which consent survive.

<a id="sec-option-consolidation"></a>

## Consolidation

- Good, because it builds golden records with survivorship rules the owner approves, for privacy, loyalty and analytics.
- Good, because sources stay authoritative for operations, as the integration requires.
- Bad, because operational errors stay where they are; governance works through reports and feedback [3].

<a id="sec-option-coexistence"></a>

## Coexistence

- Good, because corrections flow back and sources improve.
- Bad, because every source must accept updates, with field-level ownership and conflict rules agreed for seven systems [3].
- Bad, because the acquired chain's systems would change again in the peak season.

<a id="sec-option-centralized"></a>

## Centralized

- Good, because one place authors every customer, with workflows and approvals.
- Bad, because customers are created in six channels in seconds; a hub that is down stops sign-ups and orders [3].
- Bad, because it is a programme of years, not a step towards a loyalty merge within one.

<a id="sec-more"></a>

# More Information

Matching uses verified e-mail, loyalty number, phone number and probabilistic name, address and date of birth. A shared e-mail address alone never merges two accounts, and uncertain pairs go to stewards. Survivorship is decided per attribute and approved by the commerce director; the data architecture of customer master data describes both [5]. About a third of the acquired consents cover only the old brand's newsletters. On the data protection officer's advice, the commerce director decided that those do not transfer: matched customers keep their consent with the original company, and the others are asked again at their next login, checkout or store visit, not by e-mail [1].

Linking the two estates needs a lawful basis and transparency [5]. Privacy requests use the identifier to meet the duties of Articles 12, 15 and 17 of the GDPR, a legal obligation under Article 6(1)(c); the golden record for loyalty rests on legitimate interest under Article 6(1)(f), with a balancing assessment, and the reuse of the acquired chain's data is tested for compatibility under Article 6(4) [7]. Before the first cross-estate run, both brands' privacy notices are updated under Articles 13 and 14, and a data protection impact assessment under Article 35 is approved by the commerce director with the data protection officer's advice [7] [4].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 8.6: Worked Example — One Customer after the Acquisition*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch08-master-and-reference-data.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 8.1: Master Data Domains*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch08-master-and-reference-data.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 8.3: Implementation Styles and Their Governance*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch08-master-and-reference-data.qmd
4. DocForge data governance examples (2026). *One customer behind two accounts: illustrative assumptions (cases/one-customer/assumptions.yaml)*.
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 8.2: Golden Records and Survivorship*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch08-master-and-reference-data.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 8.5: Identifiers Across the Enterprise*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch08-master-and-reference-data.qmd
7. European Union (2016). *Regulation (EU) 2016/679 (General Data Protection Regulation)*. https://eur-lex.europa.eu/eli/reg/2016/679/oj
