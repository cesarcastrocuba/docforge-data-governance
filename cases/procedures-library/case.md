---
title: Ready before the assistant reads, and before the inspector asks
summary: The retailer opens its library of 38,000 store procedures to an AI assistant only after a readiness gate, maps about 150 data obligations from 24 laws to 52 controls with owners and evidence, and finds out what both are worth when the data protection authority announces an inspection.
source:
  title: Data Governance Handbook
  url: https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch19-governing-data-for-ai.qmd
  section: "19.6, 19.2, 19.3, 19.4, 20.6, 20.3, 21.6, 21.1, 21.2, 21.5, 16.6"
---
# Ready before the assistant reads, and before the inspector asks

This is the brief the head of store operations, the data protection officer and the data governance
office work from. Facts marked *(handbook 19.6)* or similar come from the section of the *Data
Governance Handbook* named in brackets; figures marked *(assumed)* are illustrative and listed in
`assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group has about 7,200 employees and 220 stores in nine countries. Its store procedures
library holds about 38,000 documents on file shares and on four of the 14 shared drives of the
collaboration suite. The procedures cover food safety, returns, cash handling and safety at work. Staff
searched folders or called the help desk *(handbook 19.6)*.

The store assistant of the AI systems architecture cases has answered from about 1,900 curated pages *(from that case)*
since 2026. In November 2027 the AI team proposed to open the whole library to it, and said it could
index it within weeks *(handbook 19.6; date assumed)*.

At the same time, the group's data duties were tracked in five lists: privacy, security, finance, AI
governance and legal. An auditor's question about one data set, the customer data product, took two weeks
to answer from all five *(handbook 20.6)*.

## 2. Business context and drivers

- **What the scan was showing.** The classification scan of the file shares, started that month, was
  already finding personal data in places nobody expected. The chief data officer asked for a governance gate before any indexing *(handbook 19.6)*.
- **Permissions copy mistakes.** A posture scan of the 14 shared drives found 31 folders shared with all
  staff that held Confidential documents *(handbook 19.2)*. An assistant that respects permissions also
  respects the wrong ones.
- **One map for nine countries.** The forum wanted one map of data obligations, linking each obligation to
  controls, owners and evidence *(handbook 20.6)*.

## 3. Current state

| Area | Baseline (November 2027) | After the scan (January 2028) |
| --- | --- | --- |
| Procedures library | About 38,000 documents; owner the head of store operations, one steward per topic area *(handbook 19.6)* | Unchanged; readiness gate under way |
| Personal data in the library | Not known | About 1,240 documents found by the scan *(handbook 19.6)* |
| Review dates | Many documents without one *(handbook 19.6)* | Owner and review date added to every document kept for the index *(handbook 19.6)* |
| Index deletion rule | None *(handbook 19.6)* | Within 24 hours of source deletion *(handbook 19.6)* |
| Data obligations | Five separate lists, none complete *(handbook 20.6)* | Unchanged; one register planned for the first quarter of 2028 *(date assumed)* |
| Median time to answer an access request | 19 days, before the request programme and the customer merger *(handbook 10.6, 21.6)* | Close to the baseline; identifier for requests live since 29 November 2027, about 12 days within a year *(handbook 10.6; from the third case)* |

## 4. The problem

*How does the retailer let an assistant answer from 38,000 documents without showing staff what they
should not see or what is no longer true, and how does it show, at any moment, which obligations apply to
its data and the evidence that each is met?*

## 5. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| A gate before the index | Library documents with an owner and a review date before indexing | All *(handbook 19.6)* |
| No personal data in answers | Monthly sample of answers | None found *(handbook 19.6)* |
| Deletions reach the index | Monthly deletion test | Within 24 hours *(handbook 19.6)* |
| One map of obligations | Obligations with a control, an owner and evidence | All, uncovered ones closed within a year *(handbook 20.6; target assumed)* |
| Evidence on request | Time to answer an auditor's question about one data set | One day *(handbook 20.6)* |

## 6. Scope

In scope: the readiness of the procedures library, the index rules, the register of obligations and its
52 controls, the data risk register and the preparation for the authority's inspection. Out of scope: the
indexer, its permission sync and the passages, which the data architecture and data engineering cases
hold, and the assistant itself.

## 7. Stakeholders

| Stakeholder | Interest | Decision rights |
| --- | --- | --- |
| Head of store operations | Correct answers for stores | Owner of the library and of the assistant use |
| Stewards of the four topic areas | Current procedures | Exclude, redact, fix and retire documents |
| Data protection officer | No personal data in answers; rights handled | Advises and monitors; contact point of the authority in the inspection, which the chief data officer leads; reviews the control matrix and the risk register; owns no control or risk |
| Process owners | Controls that work | Own the controls of their process: records of processing (head of the governance office), requests (head of customer service), transfers and processor contracts (head of legal), the processor register (head of procurement), customer notices and the breach log (privacy operations lead of the privacy office), employee notices (head of human resources) |
| AI governance board | An assessed and monitored AI use | Approves the assistant use |
| Data governance forum | Rules per data class | Runs the data gate; approves the register of obligations; the data protection officer sits in it without a vote |
| Head of the governance office | One register | Register owner |
| Audit committee | Top data risks and evidence | Receives the quarterly report |

The data protection officer advises and monitors (GDPR Articles 38 and 39); owners, process owners and
accountable executives decide and own the controls and the risks.

## 8. Requirements

1. Assess the opening of the library to the assistant: rights, personal data, currency, permissions,
   deletion, oversight and the conditions of approval.
2. State the controls that meet the group's data obligations, with owners, evidence and status.
3. Keep a register of the ten data risks above appetite and under treatment and of the two that the audit committee accepted for a year: twelve risks in all.
4. Report the inspection and the first year of the assistant to the audit committee.

## 9. Constraints

- Grounding on Internal procedures is allowed under the rules per class; training or tuning a model on the
  library is not part of the request and would need a new decision *(handbook 19.6)*.
- The index inherits the Internal class and stays in a European region of the search service *(handbook 19.6)*.
- An obligation is the smallest duty that one control can meet and one test can check *(handbook 20.6)*.
- Known gaps are disclosed to the authority with the dates of correction *(handbook 21.6)*.

## 10. Assumptions and open questions

The dates, the number of pilot stores, the pilot results, the list and the status of the 52 controls and
the scores of the risks are illustrative; `assumptions.yaml` lists them.

## 11. What is asked

1. An **AI impact assessment** of the opening of the library.
2. A **control matrix** of the 52 controls of the register of obligations.
3. A **risk register** of the top data risks.
4. A **presentation** to the audit committee.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| AI impact assessment | Requirement 1 |
| Control matrix | Requirement 2 |
| Risk register | Requirement 3 |
| Presentation | Requirement 4 |

## Trade-offs accepted

- About 900 documents with personal data were excluded from the index rather than redacted, so some useful
  incident reports are not available to the assistant *(handbook 19.6)*.
- The assistant cites only what a user could open; the permissions themselves are fixed by owners, and a
  monthly review catches the rest *(handbook 19.6)*.
- One register owner settles disputes about granularity, at the cost of some duties the privacy team had
  split *(handbook 20.6)*.

## What happened

The pilot started on 7 February 2028 in 24 stores *(date and number assumed)*. Six weeks later, a store
employee asked about holiday rules and the answer cited a draft of the human resources department. A
"temporary" group, created months earlier to share one approved document, gave all staff read access to a
drive with about 230 draft HR procedures. The drafts were removed within a day, and the forum added a
monthly permission review of the 14 drives and an alert on any new group that grants access to all staff
*(handbook 19.6; date assumed)*. The whole library opened on 1 June 2028; stewards fixed about 700
documents in the first six months, and no personal data was found in the monthly samples *(handbook 19.6)*.
In early September 2028 the assistant cited a superseded version of a cash handling procedure: the index
rule excluded drafts, but superseded versions kept their approved status and stayed in the index. Superseded
versions are now excluded and leave the index when a new version is approved; the first review of the
impact assessment in September recorded the failure and the fix *(from the data architecture case; details assumed)*.

The register of obligations found that twelve obligations had no control at all; they were closed within
nine months; the last to close was the review of marketplace terms, whose second revised clause took effect in January 2029 *(handbook 20.6; last item assumed)*. During 2028, complaints about access requests rose, mostly from customers of
Vantmoor Stores. When the authority announced its inspection in January 2029, the register
was the first document it asked for. The inspection closed with two minor findings, both already
corrected, and no fine *(handbook 20.6, 21.6; dates assumed)*.

## Provenance

The figures come from Sections 16.6, 19.2, 19.3, 19.4, 19.6, 20.6, 21.1, 21.2, 21.5 and 21.6 of the *Data Governance Handbook*; the access request times also from Section 10.6, the activity check of sector rules from Section 20.3 and the pharmacy counters from Section 6.2. The
store assistant is that of the AI systems architecture cases; the customer merger is the third case on
this site; the encryption exceptions and the file servers outside the vault are those of the fifth.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *AI systems architecture cases*: [A reliable answer in the store](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/site/store-assistant/index.html)
- *AI systems architecture cases*: [Seven degrees for minced meat](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/site/food-safety-knowledge/index.html)
- *Solutions architecture cases*: [Enterprise knowledge assistant](https://cesarcastrocuba.github.io/docforge-solutions-architecture/site/knowledge-assistant/index.html)
- *Enterprise AI governance cases*: [The work around two assistants](https://cesarcastrocuba.github.io/docforge-enterprise-ai-governance/site/work-around-assistants/index.html)
- *Data architecture cases*: [Thirty-eight thousand procedures for the store assistant](https://cesarcastrocuba.github.io/docforge-data-architecture/site/procedures-index/index.html)
- *Data engineering cases*: [An index that remembers what was withdrawn](https://cesarcastrocuba.github.io/docforge-data-engineering/site/procedures-index/index.html)
