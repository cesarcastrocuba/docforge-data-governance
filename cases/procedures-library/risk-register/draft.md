---
title: "Risk Register: Data Risks above Appetite"
subtitle: "The ten that go to the audit committee, the two accepted for a year, and the inspection"
doc_type: "risk-register"
initiative: "Data risk register of the governance office"
version: "1.2.0"
status: "active"
owner: "Head of the governance office"
review_date: "2029-02-19"
scale: 5
language: "en"
date: "2029-01-22"
data:
  items: "data/items.csv"
document_control:
  version: "1.2.0"
  status: "Approved"
  owner: "Head of the governance office"
  reviewers:
    - "Data protection officer"
    - "Chief information security officer"
    - "Records manager"
    - "Head of internal audit"
  approvers:
    - "Data governance forum"
  history:
    - version: "1.0.0"
      date: "2028-04-24"
      author: "Head of the governance office"
      changes: "First register: 38 risks from workshops, ten above appetite, two accepted for a year; issue I-01 from the pilot of the store assistant"
    - version: "1.1.0"
      date: "2028-10-16"
      author: "Head of the governance office"
      changes: "R-03 raised after the ransomware at the acquired chain's file servers; vault extension proposed to the audit committee; issue I-03, the superseded procedure cited by the store assistant in September, logged and closed"
    - version: "1.2.0"
      date: "2029-01-22"
      author: "Head of the governance office"
      changes: "Issue I-02 and assumption A-01 after the authority's letter of 8 January; R-05 and R-06 raised after the self-check; R-03 re-scored from 15 to 10 once the file servers were in the vault in November 2028; I-01 completed with its entry in the breach log"
---

# Context and Scope {#sec-context_and_scope}

The first data risk register had 38 risks, collected in workshops with owners, security, privacy and internal audit. Ten were rated above appetite, and two were accepted for a year with a recorded decision [@lib-handbook-21-1]. The counts do not overlap: the ten above appetite and under treatment are R-01 to R-10; the two accepted, R-11 and R-12, scored above appetite too, but an accepted risk leaves that count until its acceptance expires [@lib-assumptions]. This document therefore holds twelve risks, the issues, the dependency and the assumption that the audit committee follows. The other 26 risks stay with their owners and are reviewed every quarter.

The programme registers keep their own risks: the retention programme, for instance, has a register for deleting and keeping. A programme risk enters this register when it is above appetite for the group [@lib-assumptions].

<!-- standards -->

# Risk Criteria {#sec-risk_criteria}

Likelihood and impact are scored from 1 to 5. Impact 5 means a sanction, exposure of Restricted data or an important business service stopped for more than a day. Impact 4 means exposure of Confidential data, a missed statutory deadline or a broken promise to customers [@lib-assumptions].

| Score | Appetite | Reported to |
| :--- | :--- | :--- |
| 15 or more | Above appetite | Audit committee every quarter, executive committee at once |
| 8 to 14, with impact 4 or 5 | Above appetite | Audit committee every quarter |
| 9 to 14, with impact 3 | Above appetite | Audit committee every quarter |
| Below these | Within appetite | Owner; forum every quarter |

: Appetite and reporting [@lib-assumptions] {#tbl-criteria}

A risk above appetite is either treated or accepted. Only the audit committee accepts it, with a recorded decision and an expiry date [@lib-handbook-21-1], for a year at most [@lib-assumptions].

# Register Summary {#sec-register_summary}

<!-- risk-summary -->

R-02 scores highest. The quarterly test across copies found 43 of 50 sample accounts in some copy in September 2028 [@lib-handbook-16-6] and 19 in December [@lib-assumptions]. The promise of the retention schedule is not yet true for copies.

<!-- risk-matrix -->

# Risks {#sec-risks}

<!-- risk-register -->

**The two accepted risks.** R-11 is the payroll package, which cannot use customer-managed keys and awaits replacement; its exception under the encryption standard runs until 15 May 2029 [@lib-handbook-21-1] [@lib-assumptions]. R-12 is the scanned paper archive of the acquired chain, which has no index of its contents yet. The audit committee accepted both for a year on 24 April 2028 and reviews them every quarter. R-11 will need a renewal of three weeks, to the end of its exception, unless the package is replaced earlier [@lib-assumptions].

# Issues {#sec-issues}

<!-- raid-log -->

**I-01, the HR drafts.** Six weeks into the pilot of the store assistant, it cited a draft HR procedure on shift allowances. A group named "all staff, temporary" had been added months earlier to share one approved document and gave every employee read access to a drive with about 230 drafts. The drafts were removed within a day. The forum added a monthly permission review of the 14 drives and an alert on any new group that grants access to all staff [@lib-handbook-19-6]. The privacy operations lead assessed the exposure in the breach log (IN-02) on 23 March 2028: the drafts were procedures that named no employee, so it was logged as a confidentiality incident, not a personal data breach, and nothing was notified [@lib-assumptions]. R-01 stays above appetite because file shares outside the 14 drives have no such alert yet [@lib-assumptions].

**I-02, the inspection.** The authority announced on 8 January 2029 an inspection after a rise in complaints about access requests, mostly from customers of the acquired chain. It asked for documents within four weeks and announced an on-site visit four weeks later. It named records of processing, rights handling, retention and processor contracts [@lib-handbook-21-6]. The self-check of the four areas found the two gaps now scored in R-05 and R-06. Both will be disclosed in the submission due on 5 February with their correction dates; the three records entries are due before the visit. The chief data officer leads the preparation; the data protection officer is the authority's contact point and advises.

**I-03, the superseded procedure.** In early September 2028 the store assistant cited a superseded version of a cash handling procedure. The index rule excluded drafts, but superseded versions kept their approved status and stayed in the index. They are now excluded and leave the index when a new version is approved. The issue was closed in September 2028 [@lib-assumptions].

# Treatment Plan {#sec-treatment_plan}

| Item | Action | Owner | Due |
| :--- | :--- | :--- | :--- |
| R-01 | The alert for groups that include everyone extended to file shares; posture scan of shares monthly | Head of store operations | 29 March 2029 |
| R-02 | Extracts and test copies registered in the catalog with a class; untracked copies removed | Records manager | 29 June 2029 |
| R-03 | File servers of the acquired chain in the vault since November 2028; file restore test in tier 2 | Head of infrastructure | 29 March 2029 |
| R-04 | Complaints read one by one for their cause; sample of 30 answers a month checked | Head of customer service | 29 March 2029 |
| R-05, D-01 | Three systems entered in the records; a records entry required before go-live; the data protection officer reviews the entries | Head of the governance office | 23 February 2029 |
| R-06 | Amendment of the contract; all 176 processor contracts checked for the clause | Head of legal | 19 February 2029 |
| R-10 | Every key tagged with its data set; owner approves any key deletion | Central data platform team lead | 29 March 2029 |

: Treatment plan [@lib-assumptions] {#tbl-treatment}

The audit committee approved the extension of the vault to the file servers in October 2028, in the same meeting in which it was asked [@lib-handbook-21-5]. R-03 stayed at 15 until the file servers were in the vault in November 2028; it was then re-scored to 10 [@lib-assumptions].

# Monitoring and Review {#sec-monitoring_and_review}

The quarterly report to the audit committee fits on one page: the top ten data risks, six tolerance measures, the breaches of the quarter, control test results and three items of regulatory change [@lib-handbook-21-5]. The tolerance measures are the median time to answer an access request, accounts found in copies, critical data sets restored in their tier, Restricted instances on owned keys, folders shared with all staff and records entries older than a year [@lib-assumptions]. The forum reviews the register every month, next on 19 February 2029; the audit committee sees it again in April, after the visit.
