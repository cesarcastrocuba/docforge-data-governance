# Risk Register: Retention and Disposal

*What can go wrong when a retailer starts to delete, and when it keeps too long*

2029-01-22
<a id="sec-context_and_scope"></a>

# Context and Scope

Deleting data has two kinds of risk. We can delete something that the law, a dispute or the business still needs. Or we can keep something we promised to delete [1]. Until 2028 we had mostly the second kind. This register holds both, for the retention schedule of 64 classes and the lifecycle programme that applies it [2].

It covers the lakehouse, the main databases and the files of the file shares and the collaboration suite. Backups are in scope only as an assumption (A-01).

This document follows [ISO 31000:2018](https://www.iso.org/standard/65694.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-risk_criteria"></a>

# Risk Criteria

Likelihood and impact are scored from 1 to 5. Impact 5 means a sanction by a court or an authority, or exposure of Restricted data. Impact 4 means a wrong figure in the books or a broken promise to customers. A score of 12 or more is reported to the forum each month; 20 or more goes to the executive committee. Any risk with impact 5 goes to the forum each month whatever its likelihood, because one occurrence is enough [2].

<a id="tbl-criteria"></a>**Table 1.** Escalation by score [2]

| Score | Treatment by | Review |
| :--- | :--- | :--- |
| 20 to 25 | Executive committee | Weekly |
| 12 to 19 | Data governance forum | Monthly |
| Below 12, impact 5 | Data governance forum | Monthly |
| Other below 12 | Owner | Quarterly |

<a id="sec-register_summary"></a>

# Register Summary

<a id="tbl-risk-summary-kind"></a>**Table 2.** Items per kind

| Kind | Open | In progress | Closed | Total |
| :--- | ---: | ---: | ---: | ---: |
| Risk | 1 | 6 | 3 | 10 |
| Assumption | 2 | 0 | 0 | 2 |
| Issue | 0 | 1 | 1 | 2 |
| Dependency | 0 | 1 | 0 | 1 |
| Technical debt | 1 | 0 | 0 | 1 |
| **Total** | **4** | **8** | **4** | **16** |

<a id="tbl-risk-summary-band"></a>**Table 3.** Items per band

| Band | Open | In progress | Closed | Total |
| :--- | ---: | ---: | ---: | ---: |
| High | 0 | 1 | 0 | 1 |
| Medium | 2 | 4 | 3 | 9 |
| Low | 0 | 1 | 0 | 1 |
| Not scored | 0 | 0 | 0 | 0 |
| **Total** | **2** | **6** | **3** | **11** |

The highest impact has the lowest likelihood: R-01. A deletion under the franchisee hold would cost more than every other item together, so the hold check is tested before every new kind of run [1].

<a id="tbl-risk-matrix"></a>**Table 4.** Likelihood × impact matrix

| Likelihood \ Impact | 1 | 2 | 3 | 4 | 5 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 5 | — | — | — | — | — |
| 4 | — | — | TD-01 | R-04 | — |
| 3 | — | — | R-05 | R-02, R-06, R-09 | — |
| 2 | — | — | R-08, R-10 | R-03 | R-07 |
| 1 | — | — | — | — | R-01 |

<a id="sec-risks"></a>

# Risks

<a id="tbl-risk-register"></a>**Table 5.** Risks and technical debt by score

| ID | Title | Score | Band |
| :--- | :--- | ---: | :--- |
| R-04 | Copies outlive the record | 16 | High |
| R-02 | Data set mapped to the wrong class | 12 | Medium |
| R-06 | Keeping personal data beyond its period | 12 | Medium |
| R-09 | Holds not reviewed or released | 12 | Medium |
| TD-01 | Three critical data sets not mapped | 12 | Medium |
| R-07 | Personal data reopened to all employees | 10 | Medium |
| R-05 | Owners do not answer notices | 9 | Medium |
| R-03 | Large run during a close period | 8 | Medium |
| R-08 | Classifier noise hides real findings | 6 | Medium |
| R-10 | Claim after order data is deleted | 6 | Medium |
| R-01 | Record deleted under a legal hold | 5 | Low |

<a id="tbl-risk-treatment"></a>**Table 6.** Treatment, ownership and status

| ID | Treatment | Owner | Due | Status |
| :--- | :--- | :--- | :--- | :--- |
| R-04 | Reduce | Chief data officer | 2029-06-29 | In progress |
| R-02 | Reduce | Records manager | 2029-03-30 | In progress |
| R-06 | Reduce | Records manager | 2029-03-30 | In progress |
| R-09 | Reduce | Head of legal | 2029-03-30 | In progress |
| TD-01 | Reduce | Records manager | 2029-03-30 | Open |
| R-07 | Reduce | Collection owners | 2029-03-30 | In progress |
| R-05 | Reduce | Chief data officer | 2028-11-30 | Closed |
| R-03 | Avoid | Data platform team lead | 2028-11-30 | Closed |
| R-08 | Reduce | Data governance office | 2028-03-31 | Closed |
| R-10 | Retain | Head of legal | 2029-06-29 | Open |
| R-01 | Reduce | Head of legal | 2029-03-30 | In progress |

<a id="sec-issues"></a>

# Issues

<a id="tbl-raid-assumptions"></a>**Table 7.** Recorded assumptions

| ID | Title | Owner | Due | Status |
| :--- | :--- | :--- | :--- | :--- |
| A-01 | Backups expire by retention | Head of infrastructure | 2029-06-29 | Open |
| A-02 | Recycle period is enough | Collection owners | 2029-03-30 | Open |

<a id="tbl-raid-issues"></a>**Table 8.** Recorded issues

| ID | Title | Owner | Due | Status |
| :--- | :--- | :--- | :--- | :--- |
| I-01 | Reconciliation table emptied at year-end close | Records manager | 2028-10-31 | Closed |
| I-02 | Copies found in the first quarterly test | Chief data officer | 2029-06-29 | In progress |

<a id="tbl-raid-dependencies"></a>**Table 9.** Recorded dependencies

| ID | Title | Owner | Due | Status |
| :--- | :--- | :--- | :--- | :--- |
| D-01 | Hold register available to every job | Data platform team lead | 2029-03-30 | In progress |

**I-01, the year-end close.** The first large lakehouse run took place on the same weekend as the year-end close, which follows the end of the budget year in September. Finance found on Monday that a reconciliation table had been mapped to the wrong class and emptied. It was restored from backup within hours [1]: from the snapshot the lakehouse keeps for 35 days after a run. Each kind of data has its own way back: a lakehouse table from its snapshot, a file from the recycle bin of the suite, and the central backups only as a last resort [2]. Two rules came from it. The first run for each data set needs the owner's sign-off, and large runs avoid close periods [1].

**I-02, the copies.** The quarterly test traces 50 accounts that should be gone through every copy we know. At the first test, in September, 43 survived somewhere [1]. Most sat in extracts for marketing, in a test environment and in old report caches. In December, 19 survived [2]. The test is the only evidence that a promise to delete is true, so its result goes to the forum every quarter.

<a id="sec-treatment_plan"></a>

# Treatment Plan

<a id="tbl-treatment"></a>**Table 10.** Treatment plan [2]

| Item | Action | Owner | Due |
| :--- | :--- | :--- | :--- |
| R-01, D-01 | Hold check tested before every new kind of run; a job without an answer from the register stops | Data platform team lead | Each run |
| R-02 | Owner signs the first run of each data set; the report shows what will be deleted before it is deleted | Records manager | From 16 October 2028 |
| R-04 | Extracts and test copies registered in the catalog with a class; untracked copies removed | Chief data officer | 29 June 2029 |
| R-06, TD-01 | The three unmapped data sets split by purpose, each part with its own class | Records manager | 30 March 2029 |
| R-09 | Quarterly review of every legal hold with its matter; release recorded in the register and passed to the jobs | Head of legal | Each quarter, first by 30 March 2029 |
| R-10 | Residual risk accepted by the forum with the schedule; country rules reviewed when a limitation period changes | Head of legal | Each year |
| R-07 | Monthly check of permissions on the 120 folders locked after the scan | Collection owners | Monthly |

<a id="sec-monitoring_and_review"></a>

# Monitoring and Review

The records manager reviews this register monthly with the platform team, and the forum sees the items scored 12 or more. The measures are the monthly deletion report, the quarterly test across copies and the share of data held beyond its retention period [1]. The register is next reviewed on 26 February 2029. The authority's letter of 8 January 2029 announced an inspection, with a submission due on 5 February; the monthly deletion reports and the quarterly test results may be requested as evidence [2]. R-08 was carried over from the file scan of the winter, where it was closed before this register began; it stays as a lesson for the next scan. The ransomware of 18 September 2028 on the acquired chain's head-office file servers came before the first file deletions of 6 November, so its restore from snapshots brought back no deleted file; any restore since then has the deletions applied again (A-01) [2].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 16.6: Worked Example — The Retention Schedule in Practice*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch16-retention-schedules-and-legal-hold.qmd
2. DocForge data governance examples (2026). *Twelve million files and one retention schedule: illustrative assumptions (cases/files-and-retention/assumptions.yaml)*.
