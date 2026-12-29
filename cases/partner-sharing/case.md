---
title: Patterns, not people
summary: A supplier asks for basket data and a platform provider wants to move loyalty analytics to another continent. In both cases the retailer asks what the other party really needs, tests what could identify a customer, and shares only what passes.
source:
  title: Data Governance Handbook
  url: https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch11-de-identification-and-obfuscation.qmd
  section: "11.6, 13.6, 11.3"
---
# Patterns, not people

This is the brief the privacy office, the commerce director and the data governance office work from.
Facts marked *(handbook 11.6)* or similar come from the section of the *Data Governance Handbook* named
in brackets; figures marked *(assumed)* are illustrative and listed in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group's loyalty programme has about 4.6 million members *(handbook 13.6)*. Their
baskets are among the most valuable data the retailer holds, and among the most sensitive: a basket
shows diets, health conditions, households and habits. The customer master data of the third case on
this site gave each customer a pseudonymous analytics key, separate from the enterprise identifier.

In 2028 two outside parties asked for this data. In February a large food supplier asked for basket
data and offered to fund joint promotions *(handbook 11.6; date assumed)*. On 4 September the retailer found
the loyalty platform's provider's announcement that analytics would move to a region on another continent and
second-level support outside the European Economic Area *(handbook 13.6; date assumed)*.

## 2. Business context and drivers

- **Money on the table.** The supplier offered to fund joint promotions; the commercial team wanted to
  agree within a month *(handbook 11.6)*.
- **A notice that almost went unseen.** The provider gave three months' notice, through a newsletter
  rather than the contract's notice process *(handbook 13.6)*.
- **Sovereignty.** The loyalty data is one of nineteen data sets at sovereignty level 3: European
  residency, support from EU staff only and customer-managed keys *(handbook 13.6)*.

## 3. Current state

| Area | February 2028 |
| --- | --- |
| Loyalty notice | Does not cover sharing with suppliers *(handbook 11.6)*; covers the programme and the retailer's own analytics *(assumed)* |
| Basket data | Pseudonymized in the lakehouse under the analytics key *(assumed)* |
| Sharing with suppliers | Ad hoc sales reports by product, no customer dimension *(assumed)* |
| Loyalty platform | Software as a service in a European region, customer-managed keys *(handbook 13.6)* |
| Transfer register | Entries for each route of personal data leaving the EEA *(handbook 13.6)* |

## 4. The problem

*How can the retailer let outside parties learn from its customers' data, or process it, without
handing over the people behind it, and how does it know that what it shares cannot be traced back?*

## 5. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| No people shared | Record-level customer data leaving the retailer for the supplier | None *(handbook 11.6)* |
| Re-identification tested | Options tested by a motivated intruder before a decision | Every record-level option *(handbook 11.6)* |
| Value | Promotions funded by the supplier in the first year | About 1 million euros *(assumed)* |
| Residency | Directly identifying (clear) member data leaving the EEA | None *(handbook 13.6)* |

## 6. Scope

In scope: the choice of sharing technique for the supplier, the threats of re-identification and their
controls, and the review of the provider's new operating model. Out of scope: the clean room's
technology, the loyalty platform's architecture and the commercial terms of the promotions.

## 7. Stakeholders

| Stakeholder | Interest | Decision rights |
| --- | --- | --- |
| Commerce director (owner of loyalty and customer data) | Value from the data; trust of members | Decides what is shared |
| Privacy office (operational privacy function, distinct from the DPO) | No re-identification; sound releases | Approves releases with the data owner in the release review *(handbook 11.3)* |
| Data protection officer | Lawful basis; rights of members | Advises on basis, technique and the impact assessment; monitors; does not vote |
| Commercial team | A deal within a month | Negotiates with the supplier |
| Supplier's category team | Patterns for promotions | Uses the outputs |
| Loyalty manager | A platform that keeps running | Works with the provider |
| Procurement | Contracts and notices | Owns provider terms |
| Data governance office | A review that follows the standard | Leads the architecture review of the provider's change |
| Data governance forum | Sovereignty levels applied consistently | Approves exceptions to sovereignty level 3, on the data protection officer's advice *(handbook 13.6)* |

## 8. Requirements

1. Decide how basket data is shared with the supplier, comparing techniques by purpose and risk.
2. Model the threats of re-identification in the chosen design, with their controls.
3. Review the provider's new operating model and recommend what the retailer accepts.

## 9. Constraints

- Purpose limitation: the loyalty notice does not cover sharing with suppliers *(handbook 11.6)*.
- Sovereignty level 3 for the loyalty data *(handbook 13.6)*.
- The recommendation on the provider's change is due within eight weeks *(handbook 13.6)*.

## 10. Assumptions and open questions

The dates, the scores, the templates and several counts are illustrative; `assumptions.yaml` lists them.

## 11. What is asked

1. An **architecture decision record** on the sharing technique.
2. A **threat model** of the sharing design.
3. An **architecture review** of the provider's new operating model.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| Architecture decision record | Requirement 1 |
| Threat model | Requirement 2 |
| Architecture review | Requirement 3 |

## Trade-offs accepted

- The joint programme went live in seven weeks instead of four *(handbook 11.6)*.
- Analytics of the loyalty programme stays in a European region at a modest surcharge for the rest of the
  contract *(handbook 13.6)*.
- Small regions are merged with their neighbours in every output, so some local questions cannot be
  answered *(threat model 1.1.0; assumed)*.

## What happened

This section is written after the events, looking back on 2028. A motivated intruder test matched 14 of 50 sampled baskets from a pseudonymized extract, so extracts were
rejected *(handbook 11.6)*. Standard questions got monthly aggregated reports with a minimum group of 50
customers, and promotion analysis used a clean room with three approved templates. The supplier funded
promotions worth about 1.2 million euros in the first year, and no record-level data left the retailer
*(handbook 11.6)*. In month two the output review caught a new template that would have shown groups of
about 20 customers *(handbook 11.6)*.

The transfer impact assessment took seven weeks. Analytics stayed in the EU; support from abroad saw only
a pseudonymized view; one sub-processor that refused the retailer's breach-notice terms was replaced
*(handbook 13.6)*.

## Provenance

The figures come from Sections 11.3, 11.6 and 13.6 of the *Data Governance Handbook*. The analytics key
comes from the customer master data case on this site.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Data architecture cases*: [Twelve data products and a feed that went quiet](https://cesarcastrocuba.github.io/docforge-data-architecture/site/data-products/index.html)
