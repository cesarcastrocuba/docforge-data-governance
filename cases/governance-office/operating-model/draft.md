# Operating Model: Data Governance

*Who decides about data, who looks after it, and what happens when two departments claim the same data set*

2027-11-22
<a id="sec-context"></a>

# Strategy and Value Proposition

A data policy without owners is a wish, and an owner without time or authority is a name on a list [1]. This model says who decides about data at Quillmere Retail Group, who does the daily work and who runs the systems. It also says how a dispute ends.

One sentence guides it. **The domain that creates the data owns it, and the owner must be able to change the process that creates it.** Everything else in this document is a consequence of that sentence, or an exception to it that we found in practice.

The model covers the 60 critical data sets named in the first-year roadmap [2]. Other data sets follow the same roles when they reach the catalog. The AI governance board keeps its own bodies, and the two meet where data is used by AI.

This document follows [Andrew Campbell, Mikel Gutierrez and Mark Lancelott, Operating Model Canvas (Van Haren, 2017)](https://www.vanharen.net/blog/operating-model-canvas-3-minutes/) and Jeanne W. Ross, Peter Weill and David C. Robertson, Enterprise Architecture as Strategy (Harvard Business School Press, 2006). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-type"></a>

# Operating Model Type

<a id="tbl-operating-model-type"></a>**Table 1.** Operating model type

| Integration | Low standardization | High standardization |
| :--- | :--- | :--- |
| High integration | **Coordination** (chosen) | Unification |
| Low integration | Diversification | Replication |

Data must flow between domains: an order touches Commerce, Supply Chain and Finance. The processes that create data differ a lot between a store, a distribution centre and the finance department. So integration is high and standardization is low. Common rules cover only what must be the same everywhere: classes, retention, access and quality reporting. In the handbook's terms the model is federated [3]; in the operating model types of enterprise architecture it is coordination [2].

<a id="sec-canvas"></a>

# Operating Model Canvas

<a id="tbl-operating-model-canvas"></a>**Table 2.** Operating Model Canvas

| Area | Covers | Elements |
| :--- | :--- | :--- |
| **Value proposition** | What is offered, to whom | Every critical data set has one owner who can change the process that creates it, and disputes end within weeks |
| **Processes** | The work, as value delivery chains | Decisions about data; Escalation of shared data; Exceptions to standards |
| **Organisation** | Who does the work: structure, roles and decision rights | Owners; Stewards; Data office |
| **Locations** | Where the work is done, and the assets it needs | Where governance happens |
| **Information** | Information systems and data that support the work | Catalog of roles; Decision register |
| **Suppliers** | Who supplies the inputs, and the relationships with them | Data from suppliers |
| **Management system** | Planning, budgeting, performance, risk and governance | Reporting; Steward activity |

<a id="sec-current"></a>

# Current Operating Model

The assessment of March 2027 found no working governance [4]:

- **Nobody owned anything.** Asked who owned customer data, most people said "IT". The system administrators said they only ran the systems [2].
- **Experts existed, without a role.** In each department, one or two people knew what the data meant. They answered questions in their spare time and were not asked about changes.
- **Decisions waited.** The definition of an active loyalty member had been discussed for a long time without a decision. Two reports used two definitions.

<a id="sec-target"></a>

# Target Operating Model

<a id="sec-bodies"></a>

## Bodies

We keep the bodies few and give each one a decision to make [1].

<a id="tbl-bodies"></a>**Table 3.** Governance bodies [2]

| Body | Members | Decides | Meets |
| :--- | :--- | :--- | :--- |
| Executive committee | Chief executive and direct reports | Policy; ties the forum cannot break | Quarterly on data, or on escalation |
| Data governance forum | Voting: four domain owners, chief data officer (chair), chief information security officer. Advisory, non-voting: data protection officer, who gives a recorded opinion | Enterprise standards; definitions that cross domains; exceptions above low risk | Monthly until October 2027, then when decisions are pending |
| Domain data councils | Domain owner, data owners and stewards of the domain | Definitions, thresholds and the owners' access rules inside the domain | Monthly |
| Working groups | Stewards and specialists | One task, such as a standard; then they end | As needed |

<a id="sec-roles"></a>

## Roles

<a id="tbl-roles"></a>**Table 4.** Roles for each data set [5]

| Role | Who | Does | Time |
| :--- | :--- | :--- | :--- |
| Data owner | A business manager of the creating domain | Decides definitions, quality thresholds and investment; sets the access rules for their data sets and decides access to Restricted data | About four hours a month |
| Data steward | An expert in the owner's team, often for several data sets of one domain | Keeps definitions, rules and issues; decides access to Confidential data under the owner's rules; answers users | One to two days a week |
| Technical steward | An engineer of the platform or product team | Implements rules in pipelines and controls | As part of the team's work |
| Data custodian | The team that runs the system | Runs storage, backup and access as the owner decides | As part of operations |

Owners come from the business, never from IT. IT is the custodian of almost everything and the owner of almost nothing [5].

<a id="sec-naming"></a>

## How owners were named

The data office started from 140 candidate data sets. It kept those used in at least one important business service, one regulatory report or one strategic question, and 60 remained [6].

<a id="fig-naming"></a>

![Five steps. 140 candidate data sets. 60 kept because an important service, a regulatory report or a strategic question uses them. 47 owners uncontested under the default rule. 5 of 13 contested decided by the forum. 8 shared between Commerce and Finance decided by the executive committee.](draft_files/diagram-1.svg)

Figure 1. Steps diagram: From 140 candidates to 60 owned data sets

<a id="sec-rights"></a>

## Decision rights

The matrix has 14 decision types; the table shows ten of them, and the data office keeps the full matrix [7] [2]. Decisions are pushed down: stewards decide most access requests under rules their owner sets, and only disputes and high-risk exceptions go up [7]. The exception levels are those of the data policy's principles [2]. No level can grant an exception to a requirement that implements a legal obligation: only the way it is met can vary [2].

<a id="tbl-rights"></a>**Table 5.** Decision rights matrix [7]

| Decision | Owner | Steward | Forum | Executive committee |
| :--- | :--- | :--- | :--- | :--- |
| Definition inside one domain | Decides | Proposes | Informed | |
| Definition used by two or more domains | Proposes | Proposes | Decides | Breaks a tie |
| Quality threshold | Decides with main consumers | Measures | Informed | |
| Access to Confidential data | Sets the rules | Decides under the owner's rules | Sets the enterprise access rules only | |
| Access to Restricted data | Decides, advised by the data protection officer and the security chief | Checks the request | Sets the enterprise access rules only | |
| Low-risk exception (Internal data with a compensating control) | Decides within five working days | Records | Informed | |
| Medium-risk exception (Confidential data; Internal without, or Restricted with, a compensating control) | Decides, advised by security or privacy; for Restricted data or the protection standard, the security chief agrees and the data protection officer gives an opinion | Records | Informed | |
| High-risk exception (Restricted data without a compensating control) | Proposes | Records | Decides, with the data protection officer's recorded opinion | Informed |
| Exception above risk appetite (any class) | Proposes | Records | Recommends | Decides |
| New enterprise standard | Consulted | Drafts | Decides | Informed |

<a id="sec-shared"></a>

## Rules for shared and external data

*Rules 2 and 3 added in version 1.1.0.*

1. **Default rule.** The domain that creates the data owns it [6].
2. **External parties.** For data created by suppliers, customers or other outside parties, the domain that manages the relationship owns it. Suppliers create most product attributes, so the first rule pointed outside the company. Merchandising now owns supplier-provided product data [6].
3. **Tie-breaker.** When two domains still claim the same data set, the owner is the domain that an external party holds to account for it: an auditor, a regulator or a counterparty [6].

<a id="tbl-shared"></a>**Table 6.** Five of the eight shared data sets [6]

| Data set | Claimants | Owner | Reason |
| :--- | :--- | :--- | :--- |
| Payment reconciliation | Commerce, Finance | Finance | Finance closes the books and answers to auditors |
| Refunds | Commerce, Finance | Commerce | Commerce runs the refund process |
| Gift card balances | Commerce, Finance | Finance | Liability on the balance sheet |
| Loyalty points liability | Commerce, Finance | Finance | Liability on the balance sheet |
| Marketplace settlements | Commerce, Finance | Finance | Contract and payment with sellers |

Of the eight, the executive committee gave six to Finance and two to Commerce on 25 October 2027 [6] [2]. It took 20 minutes. The forum had discussed them since July.

<a id="sec-escalation"></a>

## Escalation

*Changed in version 1.1.0.*

A dispute stays in the forum for at most 30 days. Then the chief data officer writes a paper of two pages: the data set, the claimants, the options and the forum's view [7]. The forum could not agree on the eight shared data sets within 30 days, and the paper went up in August [6] [2]. Version 1.0.0 did not say when the committee must decide, and it deferred the paper twice for other business [2]. The committee now decides at its next meeting; it accepted this rule on 25 October 2027, when it decided the eight data sets [2].

<a id="sec-changes"></a>

# Changes and Transition

<a id="tbl-operating-model-changes"></a>**Table 7.** From the current to the target operating model

| Area | Element | Current | Target | Owner |
| :--- | :--- | :--- | :--- | :--- |
| Processes | **Decisions about data** | Taken by whoever runs the system, or not at all | Taken by the owner of the data set; cross-domain ones by the forum, one per meeting | Chief data officer |
| Processes | **Escalation of shared data** | No path; disputes waited | 30 days in the forum, then the executive committee with a two-page paper | Chief data officer |
| Processes | **Exceptions to standards** | Granted informally by IT | Owner decides low-risk ones within five working days; every exception has an end date | Data office |
| Organisation | **Owners** | None named; 'IT' assumed | One business owner for each of the 60 critical data sets | Domain owners |
| Organisation | **Stewards** | Informal experts | About 25 stewards for 60 data sets, one to two days a week, trained | Data owners |
| Organisation | **Data office** | Chief data officer and two analysts | Five people, no operational data work | Chief data officer |
| Locations | **Where governance happens** | Head office only | Four domain councils; the acquired chain's data through the same domains | Domain owners |
| Information | **Catalog of roles** | Spreadsheet of systems | Owner, steward and custodian recorded for each data set in the catalog | Data office |
| Information | **Decision register** | Minutes nobody reads | Public register with the reason for each decision | Chief data officer |
| Suppliers | **Data from suppliers** | Owner unclear; suppliers create most product attributes | Owned by the domain that manages the relationship | Merchandising director |
| Management system | **Reporting** | None | Quarterly report to the executive committee in outcome measures | Chief data officer |
| Management system | **Steward activity** | Not measured | Data sets without an active steward after 60 days reported to the owner's manager | Data office |

<a id="tbl-transition"></a>**Table 8.** Order of the transition [2]

| When | What | Ready when |
| :--- | :--- | :--- |
| 6 and 20 May 2027 | Forum spends its first two meetings on its charter; the chief operating officer asks for one decision per meeting | A decision on every agenda |
| 3 June 2027 | Forum's first decision: the default rule; stewards propose owners | 60 data sets with a proposed owner |
| 1 July 2027 | Forum decides five contested owners | Reasons recorded in the register |
| 25 October 2027 | Executive committee decides the last eight | 60 of 60 owned |
| 31 December 2027 | Stewards trained; roles in the catalog | Owner, steward and custodian for each data set |
| April 2028 | Model reviewed after the first year | Report to the executive committee |

<a id="sec-governance"></a>

# Governance

The chief data officer owns this model. The decision register is public inside the company and records the reason for each decision; auditors already used it to answer questions about two ownership decisions [6] [2].

**Measures.** Owned data sets, decisions taken per meeting, days from dispute to decision, and data sets with an active steward. A data set without an active steward after 60 days is reported to the owner's manager [6]. In November 2027, 55 of the 60 had one [2].

**Open points at approval:**

1. Steward time in Supply Chain, where three stewards have less than one day a week. Owner: Supply Chain director, by January 2028.
2. Whether data products, planned from 2028, get a data product owner beside the data owner. Owner: chief data officer, with the platform team, by April 2028.
3. Training for owners on access decisions. Owner: data office, by March 2028.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 3.1: Governance Bodies and Forums*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch03-operating-model-roles-and-stewardship.qmd
2. DocForge data governance examples (2026). *Sixty owners and one policy set: illustrative assumptions (cases/governance-office/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 3.3: Central, Federated and Computational Models*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch03-operating-model-roles-and-stewardship.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 1.6: Worked Example — Scoping Governance for the Retailer*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch01-data-governance-foundations.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 3.2: Owners, Stewards and Custodians*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch03-operating-model-roles-and-stewardship.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 3.6: Worked Example — Naming Owners for Sixty Data Sets*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch03-operating-model-roles-and-stewardship.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 3.4: Decision Rights and Escalation*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch03-operating-model-roles-and-stewardship.qmd
