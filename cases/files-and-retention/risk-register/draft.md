---
title: "Risk Register: Retention and Disposal"
subtitle: "What can go wrong when a retailer starts to delete, and when it keeps too long"
doc_type: "risk-register"
initiative: "Retention schedule and lifecycle programme"
version: "1.2.0"
status: "active"
owner: "Records manager"
review_date: "2029-02-26"
scale: 5
language: "en"
date: "2029-01-22"
data:
  items: "data/items.csv"
document_control:
  version: "1.2.0"
  status: "Approved"
  owner: "Records manager"
  reviewers:
    - "Head of legal"
    - "Data protection officer"
    - "Data platform team lead"
    - "Head of internal audit"
  approvers:
    - "Data governance forum"
  history:
    - version: "1.0.0"
      date: "2028-06-30"
      author: "Records manager"
      changes: "First register with the retention schedule"
    - version: "1.1.0"
      date: "2028-10-16"
      author: "Records manager"
      changes: "Issue I-01 after the year-end close; owner sign-off for every first run; runs avoid close periods"
    - version: "1.2.0"
      date: "2029-01-22"
      author: "Records manager"
      changes: "Results of two quarterly tests across copies; R-03 and R-05 closed; R-04 raised; R-09 on the review and release of holds added"
---

# Context and Scope {#sec-context_and_scope}

Deleting data has two kinds of risk. We can delete something that the law, a dispute or the business still needs. Or we can keep something we promised to delete [@ret-handbook-16-6]. Until 2028 we had mostly the second kind. This register holds both, for the retention schedule of 64 classes and the lifecycle programme that applies it [@ret-assumptions].

It covers the lakehouse, the main databases and the files of the file shares and the collaboration suite. Backups are in scope only as an assumption (A-01).

<!-- standards -->

# Risk Criteria {#sec-risk_criteria}

Likelihood and impact are scored from 1 to 5. Impact 5 means a sanction by a court or an authority, or exposure of Restricted data. Impact 4 means a wrong figure in the books or a broken promise to customers. A score of 12 or more is reported to the forum each month; 20 or more goes to the executive committee. Any risk with impact 5 goes to the forum each month whatever its likelihood, because one occurrence is enough [@ret-assumptions].

| Score | Treatment by | Review |
| :--- | :--- | :--- |
| 20 to 25 | Executive committee | Weekly |
| 12 to 19 | Data governance forum | Monthly |
| Below 12, impact 5 | Data governance forum | Monthly |
| Other below 12 | Owner | Quarterly |

: Escalation by score [@ret-assumptions] {#tbl-criteria}

# Register Summary {#sec-register_summary}

<!-- risk-summary -->

The highest impact has the lowest likelihood: R-01. A deletion under the franchisee hold would cost more than every other item together, so the hold check is tested before every new kind of run [@ret-handbook-16-6].

<!-- risk-matrix -->

# Risks {#sec-risks}

<!-- risk-register -->

# Issues {#sec-issues}

<!-- raid-log -->

**I-01, the year-end close.** The first large lakehouse run took place on the same weekend as the year-end close, which follows the end of the budget year in September. Finance found on Monday that a reconciliation table had been mapped to the wrong class and emptied. It was restored from backup within hours [@ret-handbook-16-6]: from the snapshot the lakehouse keeps for 35 days after a run. Each kind of data has its own way back: a lakehouse table from its snapshot, a file from the recycle bin of the suite, and the central backups only as a last resort [@ret-assumptions]. Two rules came from it. The first run for each data set needs the owner's sign-off, and large runs avoid close periods [@ret-handbook-16-6].

**I-02, the copies.** The quarterly test traces 50 accounts that should be gone through every copy we know. At the first test, in September, 43 survived somewhere [@ret-handbook-16-6]. Most sat in extracts for marketing, in a test environment and in old report caches. In December, 19 survived [@ret-assumptions]. The test is the only evidence that a promise to delete is true, so its result goes to the forum every quarter.

# Treatment Plan {#sec-treatment_plan}

| Item | Action | Owner | Due |
| :--- | :--- | :--- | :--- |
| R-01, D-01 | Hold check tested before every new kind of run; a job without an answer from the register stops | Data platform team lead | Each run |
| R-02 | Owner signs the first run of each data set; the report shows what will be deleted before it is deleted | Records manager | From 16 October 2028 |
| R-04 | Extracts and test copies registered in the catalog with a class; untracked copies removed | Chief data officer | 29 June 2029 |
| R-06, TD-01 | The three unmapped data sets split by purpose, each part with its own class | Records manager | 30 March 2029 |
| R-09 | Quarterly review of every legal hold with its matter; release recorded in the register and passed to the jobs | Head of legal | Each quarter, first by 30 March 2029 |
| R-10 | Residual risk accepted by the forum with the schedule; country rules reviewed when a limitation period changes | Head of legal | Each year |
| R-07 | Monthly check of permissions on the 120 folders locked after the scan | Collection owners | Monthly |

: Treatment plan [@ret-assumptions] {#tbl-treatment}

# Monitoring and Review {#sec-monitoring_and_review}

The records manager reviews this register monthly with the platform team, and the forum sees the items scored 12 or more. The measures are the monthly deletion report, the quarterly test across copies and the share of data held beyond its retention period [@ret-handbook-16-6]. The register is next reviewed on 26 February 2029. The authority's letter of 8 January 2029 announced an inspection, with a submission due on 5 February; the monthly deletion reports and the quarterly test results may be requested as evidence [@ret-assumptions]. R-08 was carried over from the file scan of the winter, where it was closed before this register began; it stays as a lesson for the next scan. The ransomware of 18 September 2028 on the acquired chain's head-office file servers came before the first file deletions of 6 November, so its restore from snapshots brought back no deleted file; any restore since then has the deletions applied again (A-01) [@ret-assumptions].
