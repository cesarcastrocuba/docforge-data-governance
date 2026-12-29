---
title: Twelve million files and one retention schedule
summary: A retailer that had deleted data only rarely and ad hoc classifies twelve million files, writes one retention schedule for nine countries and makes its systems delete by it, with legal holds that work first and reports that prove it.
source:
  title: Data Governance Handbook
  url: https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch16-retention-schedules-and-legal-hold.qmd
  section: "6.6, 15.6, 16.6"
---
# Twelve million files and one retention schedule

This is the brief the records manager, the privacy officer and the data governance office work
from. Facts marked *(handbook 16.6)* or similar come from the section of the *Data Governance
Handbook* named in brackets; figures marked *(assumed)* are illustrative and listed in
`assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group holds about 2.1 petabytes of data. The data warehouse kept every order since
2005, the online division's cluster every click since 2016, and the file shares go back to the 1990s
*(handbook 15.6)*. The first governance assessment, in March 2027, named "keep everything" as a top
liability, after a data protection authority's question revealed order histories of customers who had
left nine years earlier *(handbook 15.6; date assumed)*.

The data policy of June 2027 set four classes, Public, Internal, Confidential and Restricted, and a
dated interim rule that kept existing periods and barred new indefinite stores until a schedule existed
*(handbook 1.6, 4.6)*. This case follows the work that replaced the interim rule with real rules, from November 2027 to April 2029 *(dates assumed)*.

## 2. Business context and drivers

- **A question that took weeks.** The authority's question about order histories took weeks to answer
  *(handbook 16.6)*.
- **Files nobody looked at.** About 12 million files sat in file shares and 14 shared drives, about
  0.3 petabytes, and several drives were open to all employees *(handbook 6.6)*.
- **An assistant waiting.** The store assistant was to search the procedures library, which sat in the
  same drives *(handbook 6.6)*.
- **Cost.** The storage bill was about 1.9 million euros a year, with a goal of a third less over two
  years *(handbook 18.7)*.

## 3. Current state

| Area | November 2027 |
| --- | --- |
| Retention documents | Three: the original company's, the acquired chain's and a records list from finance; none applied by any system *(handbook 16.6)* |
| Record series | About 180 in the old documents *(handbook 16.6)* |
| Files | About 12 million in 3,400 collections; owners unknown for many *(handbook 6.6)* |
| Legal holds | E-mails from legal to IT, about twelve active at any time; the longest a dispute with a former franchisee *(handbook 16.3, 16.6)* |
| Deletion | Rare and ad hoc; never by rule *(handbook 15.6)* |

## 4. The problem

*How can a retailer that has deleted data only rarely and ad hoc start deleting it by rule, across nine
countries and every copy, without destroying what the law, a dispute or the business still needs?*

## 5. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| Know the files | Collections with an owner and a class | All of them *(handbook 6.6)* |
| Close exposure | Files with personal data open to all employees | Fewer than 200 *(handbook 6.6)* |
| One schedule | Critical data sets mapped to a retention class | 60 of 60 *(handbook 15.6)* |
| Delete by rule | Critical data sets with automated disposal | Most of them within a year *(handbook 16.6)* |
| Prove it | Sample accounts found in a copy after their period | Near zero in quarterly tests *(handbook 16.6)* |

## 6. Scope

In scope: classification of files, the retention schedule, the legal hold register, disposal in the
lakehouse, the main databases and the collaboration suite, and the evidence. Out of scope: the
disposal jobs' code (the *Data Engineering Handbook* describes it), backups, which expire by their own
retention, and the store assistant's index, which has its own case on this site.

## 7. Stakeholders

| Stakeholder | Interest | Decision rights |
| --- | --- | --- |
| Records manager | One schedule that systems apply | Owns the retention standard and the schedule; the forum approves the schedule |
| Head of legal | Nothing deleted under a hold | Decides the legal minimum periods, including order data; owns the hold register |
| Data protection officer | Maximum periods for personal data | Advises on maximum periods; monitors the schedule |
| Data owners and collection owners | Their files and data sets | Choose the class; sign off the first run |
| Data platform team | Jobs that can be trusted | Builds and runs disposal |
| Chief financial officer | Records for tax and audit; lower storage cost | Consulted on accounting classes |
| Chief data officer | Ending keep-everything across the estate | Owns the migration plan and the risks of copies and unanswered notices *(assumed)* |
| Head of internal audit | Evidence that deletion happens as promised | Reviews the risk register *(assumed)* |
| Head of infrastructure | Backups that expire as designed | Owns the backup assumption of the risk register *(assumed)* |

## 8. Requirements

1. Compare the three old retention documents with one schedule and show what must change.
2. Plan the disposal of old data and files in waves, with notice, restore and evidence.
3. Keep a register of the risks of deleting and of keeping.
4. Report the results to the data governance forum.

## 9. Constraints

- No deletion without an approved schedule and a working legal hold process *(handbook 15.6)*.
- Systems must be able to apply the schedule within a year *(handbook 16.6)*.
- The longest period among the nine countries applies to a class, with fields not needed for it removed
  *(handbook 16.6)*.
- Order personal data of closed accounts is kept two years after closure; where a country's limitation
  period is longer, a country rule keeps the order data needed for claims, and the forum records the
  residual risk *(handbook 16.6)*.

## 10. Assumptions and open questions

The dates, the waves, the risk scores and several counts are illustrative; `assumptions.yaml` lists
them.

## 11. What is asked

1. A **gap analysis** of retention: three documents against one schedule.
2. A **migration plan** for ending keep-everything.
3. A **risk register** of deletion and retention.
4. A **presentation** of the results for the forum.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| Gap analysis | Requirement 1 |
| Migration plan | Requirement 2 |
| Risk register | Requirement 3 |
| Presentation | Requirement 4 |

## Trade-offs accepted

- Fewer, broader classes: 64 instead of 180 series. Some data is kept longer than its own rule would
  need, and far more data is deleted, because people can map it *(handbook 16.6)*.
- Deletion by default for files untouched for seven years, unless the owner keeps them. Owners who do
  not answer lose files, softened by a recycle period *(handbook 15.6)*.
- Raw lakehouse data expires after 13 months. Some old analyses can no longer be repeated from raw data
  *(handbook 15.6)*.

## What happened

The file scan found personal data in about 8 percent of files, and 41,000 such files in 120 folders
open to all employees, which were locked within a week *(handbook 6.6)*. The schedule consolidated about
180 series into 64 classes; within a year 57 of 60 critical data sets were mapped and 54 had automated
disposal *(handbook 16.6)*. Of 4.3 million files untouched for seven years, about 2.9 million were
deleted and 0.6 million archived, freeing about 95 terabytes *(handbook 15.6)*.

Two things went wrong. The first notice to file owners went out the week before the summer holidays,
and the programme had to pause *(handbook 15.6)*. And the first large lakehouse run, on the weekend of
the year-end close, emptied a finance reconciliation table mapped to the wrong class; it was restored
from backup within hours *(handbook 16.6)*.

## Provenance

The figures come from Sections 6.6, 15.6 and 16.6 of the *Data Governance Handbook*. The owners, the
classes and the interim retention rule were set in the first case on this site.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Enterprise architecture cases*: [Retiring the ERP and leaving the data centre](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/site/erp-datacentre-exit/index.html)
- *Detection and incident response cases*: [Data theft at a distribution centre](https://cesarcastrocuba.github.io/docforge-detection-response/site/distribution-centre-theft/index.html)
- *Data engineering cases*: [A restore is a time machine](https://cesarcastrocuba.github.io/docforge-data-engineering/site/erase-rotate-restore/index.html)
