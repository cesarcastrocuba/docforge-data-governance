---
title: "Operating Model: Data Governance"
doc_type: "operating-model"
subtitle: "Who decides about data, who looks after it, and what happens when two departments claim the same data set"
organization: "Quillmere Retail Group, data governance office"
value_proposition: "Every critical data set has one owner who can change the process that creates it, and disputes end within weeks"
horizon: "April 2028"
operating_model: "coordination"
version: "1.1.0"
status: "Approved"
owner: "Chief data officer"
language: "en"
date: "2027-11-22"
diagram_style: classic
data:
  elements: "data/elements.yaml"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Chief data officer"
  reviewers:
    - "Domain owners of Commerce, Merchandising, Supply Chain and Finance"
    - "Data protection officer"
    - "Chief information security officer"
    - "Records manager"
  approvers:
    - "Data governance forum"
    - "Executive committee (escalation rule of version 1.1.0, accepted on 25 October 2027)"
  history:
    - version: "1.0.0"
      date: "2027-06-07"
      author: "Chief data officer"
      changes: "Forum, domain councils, three roles, default ownership rule; approved by the forum on 3 June, its first decision after two meetings on its charter"
    - version: "1.1.0"
      date: "2027-11-22"
      author: "Chief data officer"
      changes: "Second ownership rule for data from external parties; tie-breaking question; the executive committee decides at its next meeting, a rule the committee itself accepted on 25 October 2027; data protection officer listed as an advisory, non-voting member of the forum; the four exception levels of the principles' version 1.1.0 of 15 November 2027, including the level above risk appetite; access decisions moved to owners and stewards under rules the forum sets; results of the first eight months"
---

# Strategy and Value Proposition {#sec-context}

A data policy without owners is a wish, and an owner without time or authority is a name on a list [@gov-handbook-3-1]. This model says who decides about data at Quillmere Retail Group, who does the daily work and who runs the systems. It also says how a dispute ends.

One sentence guides it. **The domain that creates the data owns it, and the owner must be able to change the process that creates it.** Everything else in this document is a consequence of that sentence, or an exception to it that we found in practice.

The model covers the 60 critical data sets named in the first-year roadmap [@gov-assumptions]. Other data sets follow the same roles when they reach the catalog. The AI governance board keeps its own bodies, and the two meet where data is used by AI.

<!-- standards -->

# Operating Model Type {#sec-type}

<!-- operating-model-type -->

Data must flow between domains: an order touches Commerce, Supply Chain and Finance. The processes that create data differ a lot between a store, a distribution centre and the finance department. So integration is high and standardization is low. Common rules cover only what must be the same everywhere: classes, retention, access and quality reporting. In the handbook's terms the model is federated [@gov-handbook-3-3]; in the operating model types of enterprise architecture it is coordination [@gov-assumptions].

# Operating Model Canvas {#sec-canvas}

<!-- operating-model-canvas -->

# Current Operating Model {#sec-current}

The assessment of March 2027 found no working governance [@gov-handbook-1-6]:

- **Nobody owned anything.** Asked who owned customer data, most people said "IT". The system administrators said they only ran the systems [@gov-assumptions].
- **Experts existed, without a role.** In each department, one or two people knew what the data meant. They answered questions in their spare time and were not asked about changes.
- **Decisions waited.** The definition of an active loyalty member had been discussed for a long time without a decision. Two reports used two definitions.

# Target Operating Model {#sec-target}

## Bodies {#sec-bodies}

We keep the bodies few and give each one a decision to make [@gov-handbook-3-1].

| Body | Members | Decides | Meets |
| :--- | :--- | :--- | :--- |
| Executive committee | Chief executive and direct reports | Policy; ties the forum cannot break | Quarterly on data, or on escalation |
| Data governance forum | Voting: four domain owners, chief data officer (chair), chief information security officer. Advisory, non-voting: data protection officer, who gives a recorded opinion | Enterprise standards; definitions that cross domains; exceptions above low risk | Monthly until October 2027, then when decisions are pending |
| Domain data councils | Domain owner, data owners and stewards of the domain | Definitions, thresholds and the owners' access rules inside the domain | Monthly |
| Working groups | Stewards and specialists | One task, such as a standard; then they end | As needed |

: Governance bodies [@gov-assumptions] {#tbl-bodies}

## Roles {#sec-roles}

| Role | Who | Does | Time |
| :--- | :--- | :--- | :--- |
| Data owner | A business manager of the creating domain | Decides definitions, quality thresholds and investment; sets the access rules for their data sets and decides access to Restricted data | About four hours a month |
| Data steward | An expert in the owner's team, often for several data sets of one domain | Keeps definitions, rules and issues; decides access to Confidential data under the owner's rules; answers users | One to two days a week |
| Technical steward | An engineer of the platform or product team | Implements rules in pipelines and controls | As part of the team's work |
| Data custodian | The team that runs the system | Runs storage, backup and access as the owner decides | As part of operations |

: Roles for each data set [@gov-handbook-3-2] {#tbl-roles}

Owners come from the business, never from IT. IT is the custodian of almost everything and the owner of almost nothing [@gov-handbook-3-2].

## How owners were named {#sec-naming}

The data office started from 140 candidate data sets. It kept those used in at least one important business service, one regulatory report or one strategic question, and 60 remained [@gov-handbook-3-6].

```diagram
type: steps
id: fig-naming
title: "From 140 candidates to 60 owned data sets"
alt: "Five steps. 140 candidate data sets. 60 kept because an important service, a regulatory report or a strategic question uses them. 47 owners uncontested under the default rule. 5 of 13 contested decided by the forum. 8 shared between Commerce and Finance decided by the executive committee."
items:
  - {label: "140 candidates", text: "From strategy, regulation and services"}
  - {label: "60 critical", text: "Used by a service, report or question"}
  - {label: "47 uncontested", text: "Default rule"}
  - {label: "5 by the forum", text: "Who can change the process?"}
  - {label: "8 by the executive", text: "Who answers to an outside party?"}
```

## Decision rights {#sec-rights}

The matrix has 14 decision types; the table shows ten of them, and the data office keeps the full matrix [@gov-handbook-3-4] [@gov-assumptions]. Decisions are pushed down: stewards decide most access requests under rules their owner sets, and only disputes and high-risk exceptions go up [@gov-handbook-3-4]. The exception levels are those of the data policy's principles [@gov-assumptions]. No level can grant an exception to a requirement that implements a legal obligation: only the way it is met can vary [@gov-assumptions].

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

: Decision rights matrix [@gov-handbook-3-4] {#tbl-rights}

## Rules for shared and external data {#sec-shared}

*Rules 2 and 3 added in version 1.1.0.*

1. **Default rule.** The domain that creates the data owns it [@gov-handbook-3-6].
2. **External parties.** For data created by suppliers, customers or other outside parties, the domain that manages the relationship owns it. Suppliers create most product attributes, so the first rule pointed outside the company. Merchandising now owns supplier-provided product data [@gov-handbook-3-6].
3. **Tie-breaker.** When two domains still claim the same data set, the owner is the domain that an external party holds to account for it: an auditor, a regulator or a counterparty [@gov-handbook-3-6].

| Data set | Claimants | Owner | Reason |
| :--- | :--- | :--- | :--- |
| Payment reconciliation | Commerce, Finance | Finance | Finance closes the books and answers to auditors |
| Refunds | Commerce, Finance | Commerce | Commerce runs the refund process |
| Gift card balances | Commerce, Finance | Finance | Liability on the balance sheet |
| Loyalty points liability | Commerce, Finance | Finance | Liability on the balance sheet |
| Marketplace settlements | Commerce, Finance | Finance | Contract and payment with sellers |

: Five of the eight shared data sets [@gov-handbook-3-6] {#tbl-shared}

Of the eight, the executive committee gave six to Finance and two to Commerce on 25 October 2027 [@gov-handbook-3-6] [@gov-assumptions]. It took 20 minutes. The forum had discussed them since July.

## Escalation {#sec-escalation}

*Changed in version 1.1.0.*

A dispute stays in the forum for at most 30 days. Then the chief data officer writes a paper of two pages: the data set, the claimants, the options and the forum's view [@gov-handbook-3-4]. The forum could not agree on the eight shared data sets within 30 days, and the paper went up in August [@gov-handbook-3-6] [@gov-assumptions]. Version 1.0.0 did not say when the committee must decide, and it deferred the paper twice for other business [@gov-assumptions]. The committee now decides at its next meeting; it accepted this rule on 25 October 2027, when it decided the eight data sets [@gov-assumptions].

# Changes and Transition {#sec-changes}

<!-- operating-model-changes -->

| When | What | Ready when |
| :--- | :--- | :--- |
| 6 and 20 May 2027 | Forum spends its first two meetings on its charter; the chief operating officer asks for one decision per meeting | A decision on every agenda |
| 3 June 2027 | Forum's first decision: the default rule; stewards propose owners | 60 data sets with a proposed owner |
| 1 July 2027 | Forum decides five contested owners | Reasons recorded in the register |
| 25 October 2027 | Executive committee decides the last eight | 60 of 60 owned |
| 31 December 2027 | Stewards trained; roles in the catalog | Owner, steward and custodian for each data set |
| April 2028 | Model reviewed after the first year | Report to the executive committee |

: Order of the transition [@gov-assumptions] {#tbl-transition}

# Governance {#sec-governance}

The chief data officer owns this model. The decision register is public inside the company and records the reason for each decision; auditors already used it to answer questions about two ownership decisions [@gov-handbook-3-6] [@gov-assumptions].

**Measures.** Owned data sets, decisions taken per meeting, days from dispute to decision, and data sets with an active steward. A data set without an active steward after 60 days is reported to the owner's manager [@gov-handbook-3-6]. In November 2027, 55 of the 60 had one [@gov-assumptions].

**Open points at approval:**

1. Steward time in Supply Chain, where three stewards have less than one day a week. Owner: Supply Chain director, by January 2028.
2. Whether data products, planned from 2028, get a data product owner beside the data owner. Owner: chief data officer, with the platform team, by April 2028.
3. Training for owners on access decisions. Owner: data office, by March 2028.
