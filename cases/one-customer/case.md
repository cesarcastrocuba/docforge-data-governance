---
title: One customer behind two accounts
summary: Almost two years after the acquired chain's customers moved onto the group's sign-in, the retailer still cannot say how many customers it has. It matches 7.2 million accounts to about 5.6 million people, uses the new identifier for privacy requests first, and finds out what a placeholder birth date can do to a matching run.
source:
  title: Data Governance Handbook
  url: https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch08-master-and-reference-data.qmd
  section: "8.6, 8.2, 8.3"
---
# One customer behind two accounts

This is the brief the customer data owner, the master data team and the privacy office work from.
Facts marked *(handbook 8.6)* or similar come from the section of the *Data Governance Handbook*
named in brackets; figures marked *(assumed)* are illustrative and listed in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group acquired Vantmoor Stores, a chain of 40 stores with its own web shop and about
1.4 million customer accounts *(handbook 8.6)*. The integration, told in the enterprise architecture
cases, moved Vantmoor's customers onto the group's sign-in and checkout on 3 November 2025. Its web
shop was switched off on 30 January 2026. The move went account by account. Only accounts whose owner proved
control of a shared e-mail address were linked at sign-in; nobody decided which of the remaining accounts
belonged to the same person *(assumed)*. The shop survives as a read-only archive of the acquired chain's
orders and account records. Both chains still ran their own loyalty programmes, as two schemes on the
group's loyalty system *(assumed)*.

In August 2027 the business asked for one loyalty programme within a year, and the privacy officer
asked for access and erasure requests to reach both estates from the first day of any change
*(handbook 8.6; date assumed)*. The data strategy had placed customer master data in its second year; the
loyalty deadline brought the privacy part forward *(handbook 2.5; assumed)*. The data governance forum and the data owners set up in the first case
on this site take the decisions.

## 2. Business context and drivers

- **One programme.** Customers of both chains should collect points in one programme and see one
  balance within a year *(handbook 8.6)*.
- **Privacy requests that miss data.** A request answered from one estate left the other unsearched;
  the median access request took 19 days *(handbook 8.6, 10.6)*.
- **Marketing to people who said no.** Customers who had opted out in one chain still received mail
  from the other *(handbook 8.6)*.

## 3. Current state

| Area | September 2027 |
| --- | --- |
| Accounts | 7.2 million: 5.8 million of the original company and 1.4 million of the acquired chain *(handbook 8.6)* |
| Distinct customers known | About 4.5 million, from the original company's own consolidation; the acquired accounts not matched *(handbook 8.6)* |
| Systems holding customer data | Seven systems of record for accounts *(handbook 8.1)*; 43 systems hold customer data *(handbook 8.5)* |
| Consent | Two sets of wording; the acquired chain's collected under its own notices *(handbook 8.6)* |
| Analytics | Customer identifiers of the operational systems used directly in the warehouse and the three divisional platforms *(assumed)* |

## 4. The problem

*How can the retailer know which accounts belong to the same person, use that knowledge for privacy
first and loyalty second, and keep the resulting profile from becoming a new risk?*

## 5. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| One identity for privacy | Access and erasure requests reaching both estates | In the second month after data architecture 1.0.0 of 11 October 2027 *(handbook 8.6: month two; dates assumed)* |
| One programme | Customers of both chains seeing one balance | Within a year *(handbook 8.6)* |
| Correct matches | False matches found in the steward review | Measured and split *(handbook 8.6)* |
| Faster requests | Median days for an access request | Below 19 *(handbook 10.6)* |

## 6. Scope

In scope: the definition of a customer, the master data style, matching and survivorship, consent, the
enterprise identifier and its use for privacy and loyalty, and the incident of the first run. Out of
scope: the loyalty platform itself, product and supplier master data, and the integration of the
acquired chain's systems, which the enterprise architecture cases hold.

## 7. Stakeholders

| Stakeholder | Interest | Decision rights |
| --- | --- | --- |
| Commerce director (owner of customer data) | One customer view for loyalty | Proposes definitions, which the forum approves; approves survivorship |
| Data protection officer | Complete requests; no new profile risk | Advises on consent and linking; monitors |
| Master data team | Matching that stewards can explain | Builds and runs the hub |
| Customer data stewards | A queue they can finish | Review uncertain pairs |
| Loyalty manager | One balance on time | Plans the merge of the programmes |
| Marketing director (owner of households) | Offers per household | Owns the household view |
| Merchandising and finance directors (owners of product and supplier data) | A style that fits their domain | Confirm the style of their own domain |
| Data platform team | One analytics key | Adopts the pseudonymous key |

## 8. Requirements

1. Decide the master data style for customers, with its governance.
2. Describe the customer master data: entities, ownership, matching, survivorship, identifiers and
   protection.
3. Explain the incident of the first matching run and what changed.

## 9. Constraints

- Sources stay authoritative for operations; the hub must not change them in the first year *(assumed)*.
- About a third of the acquired chain's marketing consents covered only its old newsletters; those do not
  transfer *(handbook 8.6)*.
- Data collected for one purpose is not linked to data collected for an unrelated one, such as
  recruitment, and linking needs a lawful basis, an updated notice to customers and an impact assessment before the first cross-estate run *(handbook 8.2; GDPR Art. 6, 13, 14 and 35)*.

## 10. Assumptions and open questions

The dates, the thresholds, the system names and several counts are illustrative; `assumptions.yaml`
lists them.

## 11. What is asked

1. An **architecture decision record** on the master data style.
2. A **data architecture** of customer master data.
3. A **postmortem** of the first matching run.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| Architecture decision record | Requirement 1 |
| Data architecture | Requirement 2 |
| Postmortem | Requirement 3 |

## Trade-offs accepted

- Consolidation does not fix the sources. Errors in the operational systems persist until their owners
  act on the quality reports *(handbook 8.3)*.
- Matched customers keep their consent with the original company; the others are asked again at their next login, checkout or store visit, never by e-mail *(handbook 8.6)*,
  and many will not answer *(assumed)*.
- A household is a marketing view and never merges people, so some offers reach two people at one
  address *(handbook 8.6)*.

## What happened

About 310,000 of the 1.4 million acquired accounts matched existing customers, which gave about 5.6
million distinct customers with one enterprise identifier each *(handbook 8.6)*. Stewards reviewed 18,000
uncertain pairs in three months and found 1.4 percent false matches *(handbook 8.6)*. The identifier went
live for privacy requests on 29 November 2027 *(date assumed)*, in the second month after data architecture 1.0.0 *(handbook 8.6: month two)*, and within a year the loyalty programmes merged; the median access
request fell from 19 to 12 days *(handbook 8.6)*.

The first run merged 2,300 accounts of unrelated customers who shared the acquired chain's placeholder birth date of
1 January 1900. It was rolled back, the placeholders were cleaned, and a validity rule now rejects that
date *(handbook 8.6)*.

## Provenance

The figures come from Sections 8.2, 8.3 and 8.6 of the *Data Governance Handbook* and from its Section
10.6 for the access requests. The acquisition and the group's sign-in are those of the enterprise
architecture cases' acquisition integration case.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Enterprise architecture cases*: [Integrating an acquired retailer](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/site/acquisition-integration/index.html)
- *Security architecture cases*: [Day-1 security for the acquired chain](https://cesarcastrocuba.github.io/docforge-security-architecture/site/acquired-chain-day-one/index.html)
- *Data engineering cases*: [Bananas with the targets of a garden hose](https://cesarcastrocuba.github.io/docforge-data-engineering/site/keys-and-definitions/index.html)
