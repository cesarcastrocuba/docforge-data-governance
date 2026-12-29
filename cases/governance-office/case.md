---
title: Sixty owners and one policy set
summary: A retailer with a data policy nobody followed names owners for its 60 most critical data sets, replaces 46 pages of rules with one short policy and eight standards, and learns that the hard cases are the data that two departments share.
source:
  title: Data Governance Handbook
  url: https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch03-operating-model-roles-and-stewardship.qmd
  section: "1.6, 3.6, 4.6"
---
# Sixty owners and one policy set

This is the brief the chief data officer and the data governance office work from. Facts marked
*(handbook 3.6)* or similar come from the section of the *Data Governance Handbook* named in
brackets; figures marked *(assumed)* are illustrative and listed in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group runs about 220 stores (180 own and 40 from its acquired chain), a web shop, an app
and a marketplace. It has about 7,200 employees and about 7.2 million customer accounts *(handbook 1.6)*.
Its enterprise architecture had
already defined four data domains, Commerce, Merchandising, Supply Chain and Finance, and chosen a
lakehouse as the platform direction *(handbook 3.6)*. Governance existed only on paper: a data
policy from 2019 and four other rule documents that nobody followed *(handbook 1.6)*.

Three events in the first quarter of 2027 raised the question *(handbook 1.6; dates assumed)*. The
board saw two figures for active loyalty members. A data protection authority asked how long order
histories were kept, and nobody could answer within the deadline. And the store assistant was about
to search the whole procedures library, when nobody knew what else lay in the same shared drives. On 22 February 2027 the chief operating officer asked for a plan within
six weeks *(assumed)*.

## 2. Business context and drivers

- **Disputed figures.** Two figures for active loyalty members reached the board in one month
  *(handbook 1.6)*.
- **A regulator's question.** The retention of order histories could not be stated within the
  authority's deadline *(handbook 1.6)*.
- **Rules nobody follows.** 46 pages of data rules sat in five documents. Auditors had raised two
  findings about retention and one about access reviews *(handbook 4.6)*.
- **AI is waiting.** The request to open the procedures library to the assistant had no rule to be
  decided against *(handbook 1.6)*.

## 3. Current state

| Area | February 2027 |
| --- | --- |
| Maturity | Level 1 to 2 on the DCAM components *(handbook 1.6)* |
| Ownership | No named owner for any data set; owners were assumed to be "IT" *(handbook 1.6; second part assumed)* |
| Rules | 208 statements in five documents, 37 duplicates and 12 conflicts *(handbook 4.6)* |
| Classification | Three schemes: three levels in security, two in privacy, a list of record types in records management *(handbook 4.6)* |
| Data office | A chief data officer appointed on 1 February 2027 and two analysts *(handbook 1.6; date assumed)* |

## 4. The problem

*Who decides about each important data set, by which rules, and how can a retailer with no working
governance show results within a year without building a bureaucracy first?*

## 5. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| Owned data | Critical data sets with one named business owner | 60 of 60 *(handbook 3.6)* |
| One figure | Published figures for active loyalty members | One, with an approved definition *(handbook 1.6)* |
| Short rules | Pages of requirements in the policy set | One short policy and testable standards *(handbook 4.6)* |
| Audit | Earlier audit findings on data closed | All three at the next audit *(handbook 4.6)* |
| Automated evidence | Requirements whose evidence comes from logs | More than half by the end of the first year *(assumed; the handbook gives only the outcome, 41 of 76, handbook 4.6)* |

## 6. Scope

In scope: the operating model of data governance, the 60 critical data sets and their owners, the
data policy and its standards, and the first-year plan. Out of scope: the content of each standard
(classification, retention, protection and recovery have their own cases on this site), the data
platform itself, and the AI governance bodies, which keep their own model.

## 7. Stakeholders

| Stakeholder | Interest | Decision rights |
| --- | --- | --- |
| Chief operating officer | One plan, results within a year | Sponsor; asked for the plan |
| Executive committee | Decisions that stick | Approves the policy; breaks ties |
| Chief data officer | A model people use | Authors the documents; chairs the forum |
| Domain owners (Commerce, Merchandising, Supply Chain, Finance) | Control over their data and their time | Decide definitions, thresholds and access to Restricted data; set the rules under which stewards decide access to Confidential data *(handbook 3.4)* |
| Data protection officer and chief information security officer | Advice that is heard and controls that can be checked | Security chief: voting member of the forum; data protection officer: advisory, non-voting member who gives a recorded opinion |
| Records manager | One retention format | Owns the retention standard |
| Internal audit | Evidence | Tests the requirements |

## 8. Requirements

1. Plan the first year of minimum viable governance around the decisions that hurt.
2. Describe the operating model: bodies, roles, decision rights and the rules for shared data.
3. State the principles of the data policy so that a reviewer can apply them in a decision.
4. Report the first year to the executive committee, including what went wrong.

## 9. Constraints

- No new department: a data office of five people at most *(assumed)*.
- Domain owners give a few hours a month, not days *(assumed)*.
- The policy must fit on three pages; detail goes into standards *(handbook 4.6)*.

## 10. Assumptions and open questions

The dates, the names of meetings, the steward time and several counts are illustrative;
`assumptions.yaml` lists them.

## 11. What is asked of the data office

1. A **roadmap** for the first year.
2. An **operating model** for data governance.
3. The **principles** of the data policy, with its standards.
4. A **presentation** of the first year for the executive committee.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| Roadmap | Requirement 1 |
| Operating model | Requirement 2 |
| Principles | Requirement 3 |
| Presentation | Requirement 4 |

## Trade-offs accepted

- Until a schedule existed, a dated interim rule kept the existing periods, some of them indefinite, and
  barred new indefinite stores. Old data stayed longer than it should, and no blanket period had to be
  defended *(handbook 1.6)*.
- The forum decides one question per meeting, a rule the chief operating officer imposed after the forum
  spent its first two meetings on its charter. Fewer topics are discussed, and more are closed
  *(handbook 1.6)*.
- The protection standard gave existing systems up to 18 months to comply, so some Restricted data could
  stay on provider-managed keys until they moved *(handbook 4.6)*. A second revision of the same
  "Protection and encryption" standard on 31 January 2028, not a ninth standard, replaced its encryption
  rules with rules per class and set the order in which systems move to customer-managed keys; it kept
  the end date of 15 May 2029 *(dates assumed; the recovery and encryption case on this site tells it)*.

## What happened

The forum met first on 6 May 2027 and spent that meeting and the next, on 20 May, on its charter.
The chief operating officer stopped this and asked for one decision per meeting *(handbook 1.6; dates
assumed)*. On 3 June the forum took its first decision, the default rule: the domain that creates the
data owns it *(handbook 3.6)*.

After six months, one figure for active loyalty members was published, 4.1 million, with a
definition the commerce director approved: a member with a transaction in the last 12 months
*(handbook 1.6)*. Fifty-two of the 60 data sets had an owner. The last eight were all shared
between Commerce and Finance. The forum could not agree, and the executive committee assigned six to
Finance and two to Commerce in 20 minutes, with one question: who answers to an external party for
this data? *(handbook 3.6)*

The policy set came out at one policy of three pages and eight standards with 76 requirements
*(handbook 4.6)*. The protection standard demanded customer-managed keys for all restricted data
from the first day, and 42 legacy systems could not comply. The exceptions flooded the forum, and
the standard was revised with a transition period *(handbook 4.6)*. By the end of the first year, 41
of the 76 requirements had automated controls, and the next audit closed all three earlier findings
*(handbook 4.6)*.

## Provenance

The figures come from Sections 1.6, 3.6 and 4.6 of the *Data Governance Handbook*. The data
domains are those of Chapter 10 of the *Enterprise Architecture Handbook*. The other cases on this
site start from the owners, classes and standards decided here.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Enterprise AI governance cases*: [From 12 known uses to 47, and a strategy on one page](https://cesarcastrocuba.github.io/docforge-enterprise-ai-governance/site/inventory-and-strategy/index.html)
- *Enterprise architecture cases*: [Integrating an acquired retailer](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/site/acquisition-integration/index.html)
- *Data architecture cases*: [Twelve data products and a feed that went quiet](https://cesarcastrocuba.github.io/docforge-data-architecture/site/data-products/index.html)
