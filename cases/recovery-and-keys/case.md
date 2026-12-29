---
title: Which data can we recover, and with which keys?
summary: After a competitor's ransomware attack, the board asks which data the retailer could recover, how fast and how it knows. The owners set recovery tiers for 40 data sets, one encryption standard makes every key owned and escrowed, and the first restore tests show what experts took for granted.
source:
  title: Data Governance Handbook
  url: https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch17-backup-recovery-and-continuity-policy.qmd
  section: "17.6, 12.6, 17.1, 17.4, 12.1, 12.2, 12.3"
---
# Which data can we recover, and with which keys?

This is the brief the chief data officer, the chief information security officer and the data owners
work from. Facts marked *(handbook 17.6)* or similar come from the section of the *Data Governance
Handbook* named in brackets; figures marked *(assumed)* are illustrative and listed in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group's backup estate grew platform by platform. The database team backed up every
night, the cloud teams used snapshots with various retention periods, and the file teams used storage
snapshots *(handbook 17.6)*. The cyber recovery vault of the security architecture cases existed. Its
first exercise had stalled for nine hours on a key that was never escrowed, and the second recovered the
minimum viable company in about 22 hours *(handbook 17.6; SEC 21.6)*; this case dates that exercise to November 2026, as the security architecture cases do *(assumed)*.

Encryption had the same history: each platform team had chosen its own settings over fifteen years
*(handbook 12.6)*. The protection standard of August 2027 required customer-managed keys for Restricted
data from the first day; its revision of November 2027 gave existing systems 18 months. Neither said anything about who owns a key or how it is recovered
*(assumed)*.

## 2. Business context and drivers

- **A direct question.** After a ransomware attack on a competitor, the board's risk committee asked which
  data the retailer could recover, how fast, and how it knew *(handbook 17.6)*.
- **A regulator's questionnaire.** A questionnaire on encryption and key control was due in six months;
  the previous one had taken six weeks to answer *(handbook 12.6)*.
- **Owners exist now.** Since October 2027 all 60 critical data sets have a named owner, who can decide
  objectives and approve keys *(handbook 3.6)*.

## 3. Current state

| Area | January 2028 |
| --- | --- |
| Recovery objectives | None set for any data set *(handbook 17.6)* |
| Database instances | About 310 on nine engines *(handbook 12.6)* |
| Encryption at rest | Nine instances not encrypted *(handbook 12.6)* |
| Restricted data | 64 instances, 41 of them on provider-managed keys only *(handbook 12.6)* |
| Connections | 23 internal connections without TLS *(handbook 12.6)* |
| Keys | Nobody could say who owned 30 % of them; no escrow inventory *(handbook 12.6)* |

## 4. The problem

*Which data must the retailer be able to recover, in what time and to which point, who decides it, and
how does the retailer prove that every copy can be read with a key it still has?*

## 5. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| Objectives set by owners | Data sets with a recovery tier in the catalog | 40 of 40 *(handbook 17.6)* |
| Proven, not assumed | Data sets restored by people who did not build the system | All 40, each round *(handbook 17.6)* |
| Keys owned and escrowed | Key groups with an owner; keys in the escrow inventory | All *(handbook 12.6)* |
| Restricted data on owned keys | Restricted instances on customer-managed keys | 64 of 64, or a dated exception *(handbook 12.6)* |
| Board informed | One-page readiness report | Month six, then quarterly *(handbook 17.6)* |

## 6. Scope

In scope: the 40 data sets that the six important business services, payroll and finance depend on, their
tiers and tests, the vault scope, the encryption standard and the ownership of keys. Out of scope: the
design of the key hierarchy and of the stores, which the data architecture cases hold, and the vault
itself.

## 7. Stakeholders

| Stakeholder | Interest | Decision rights |
| --- | --- | --- |
| Risk committee of the board | A true answer to its question | Receives the readiness report |
| Chief data officer and chief information security officer | One policy for recovery and keys | Authors; jointly accountable |
| Data owners | Objectives they can pay for | Choose the tier; own the keys |
| Central data platform team | Keys it can hold and recover | Key custodian |
| Head of infrastructure | Restores that work | Runs backups and tests |
| Head of internal audit | Evidence | Tests the controls |

## 8. Requirements

1. State the encryption standard: rules per class, key ownership, escrow and exceptions.
2. State the recovery plan: tiers and objectives per data set, backup policy, vault scope and tests.
3. Report readiness to the risk committee, including what was outside the scope.

## 9. Constraints

- Objectives are business decisions taken by owners when they see the cost per tier *(handbook 17.6)*.
- Tests are run by staff who did not build the systems, with written procedures and escrowed keys
  *(handbook 17.6)*.
- The answer to the risk committee is due within six months *(handbook 17.6)*.

## 10. Assumptions and open questions

The dates, the tier 2 data sets and several counts are illustrative;
`assumptions.yaml` lists them.

## 11. What is asked

1. A **technology standards** catalogue for encryption and keys.
2. A **continuity plan** for the 40 data sets.
3. A **presentation** of readiness for the risk committee.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| Technology standards | Requirement 1 |
| Continuity plan | Requirement 2 |
| Presentation | Requirement 3 |

## Trade-offs accepted

- Twenty analytical or historical data sets receive no tier: ordinary backup only *(handbook 17.6)*.
- Three Restricted instances stay on provider-managed keys under dated exceptions, with network isolation,
  restricted administrators and extra monitoring *(handbook 12.6)*.
- Keys for data in scope are owned by data owners who are not cryptographers; a short guide explains the
  three decisions they take *(handbook 12.6)*.

## What happened

Six data sets went to tier 1, 12 to tier 2, 14 to tier 3 and eight to tier 4 *(handbook 17.6)*. In the
first restore round 31 of 40 passed; nine failed for missing keys, undocumented dependencies, snapshot
expiry or missing procedures, and all nine passed two months later *(handbook 17.6)*. After nine months of
the encryption standard, 61 of 64 Restricted instances used customer-managed keys, every store was
encrypted at rest and every internal connection used TLS *(handbook 12.6)*.

Three months after the readiness report, ransomware hit the acquired chain's file servers, which were
outside the vault scope. Their snapshots survived, but the restore took about 31 hours, because nobody had
tested the restore of millions of small files. The forum proposed adding the servers to the vault scope, the audit committee approved it, and a file restore test was added to tier 2 *(handbook 17.6)*. And a clean-up job scheduled the deletion
of eleven keys, two of which protected backups still under retention; a monitoring rule caught it on the
second day of the key service's seven-day wait *(handbook 12.6)*.

## Provenance

The figures come from Sections 12.1, 12.2, 12.3, 12.6, 17.1, 17.4 and 17.6 of the *Data Governance Handbook*. The vault and its two
exercises are those of the security architecture cases' cyber recovery vault case. The owners come from the
first case on this site.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Security architecture cases*: [Cyber recovery vault for important business services](https://cesarcastrocuba.github.io/docforge-security-architecture/site/cyber-recovery-vault/index.html)
- *Detection and incident response cases*: [Seventy-two hours of a ransomware crisis](https://cesarcastrocuba.github.io/docforge-detection-response/site/ransomware-72-hours/index.html)
- *Enterprise architecture cases*: [Keeping important business services within tolerance](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/site/operational-resilience/index.html)
- *Data architecture cases*: [Keys for the lakehouse and a Monday of ransomware](https://cesarcastrocuba.github.io/docforge-data-architecture/site/lakehouse-keys-ransomware/index.html)
- *Data engineering cases*: [A restore is a time machine](https://cesarcastrocuba.github.io/docforge-data-engineering/site/erase-rotate-restore/index.html)
- *Enterprise cloud strategy cases*: [A landing zone that grows from 42 to 120 accounts, and a two-page answer on sovereignty](https://cesarcastrocuba.github.io/docforge-enterprise-cloud-strategy/site/landing-zone-sovereignty/index.html)
