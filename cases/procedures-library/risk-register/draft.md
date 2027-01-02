# Risk Register: Data Risks above Appetite

*The ten that go to the audit committee, the two accepted for a year, and the inspection*

2029-01-22
<a id="sec-context_and_scope"></a>

# Context and Scope

The first data risk register had 38 risks, collected in workshops with owners, security, privacy and internal audit. Ten were rated above appetite, and two were accepted for a year with a recorded decision [1]. The counts do not overlap: the ten above appetite and under treatment are R-01 to R-10; the two accepted, R-11 and R-12, scored above appetite too, but an accepted risk leaves that count until its acceptance expires [2]. This document therefore holds twelve risks, the issues, the dependency and the assumption that the audit committee follows. The other 26 risks stay with their owners and are reviewed every quarter.

The programme registers keep their own risks: the retention programme, for instance, has a register for deleting and keeping. A programme risk enters this register when it is above appetite for the group [2].

This document follows [ISO 31000:2018](https://www.iso.org/standard/65694.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-risk_criteria"></a>

# Risk Criteria

Likelihood and impact are scored from 1 to 5. Impact 5 means a sanction, exposure of Restricted data or an important business service stopped for more than a day. Impact 4 means exposure of Confidential data, a missed statutory deadline or a broken promise to customers [2].

<a id="tbl-criteria"></a>**Table 1.** Appetite and reporting [2]

| Score | Appetite | Reported to |
| :--- | :--- | :--- |
| 15 or more | Above appetite | Audit committee every quarter, executive committee at once |
| 8 to 14, with impact 4 or 5 | Above appetite | Audit committee every quarter |
| 9 to 14, with impact 3 | Above appetite | Audit committee every quarter |
| Below these | Within appetite | Owner; forum every quarter |

A risk above appetite is either treated or accepted. Only the audit committee accepts it, with a recorded decision and an expiry date [1], for a year at most [2].

<a id="sec-register_summary"></a>

# Register Summary

<a id="tbl-risk-summary-kind"></a>**Table 2.** Items per kind

| Kind | Open | In progress | Closed | Total |
| :--- | ---: | ---: | ---: | ---: |
| Risk | 2 | 10 | 0 | 12 |
| Assumption | 1 | 0 | 0 | 1 |
| Issue | 1 | 0 | 2 | 3 |
| Dependency | 0 | 1 | 0 | 1 |
| Technical debt | 0 | 0 | 0 | 0 |
| **Total** | **4** | **11** | **2** | **17** |

<a id="tbl-risk-summary-band"></a>**Table 3.** Items per band

| Band | Open | In progress | Closed | Total |
| :--- | ---: | ---: | ---: | ---: |
| High | 0 | 1 | 0 | 1 |
| Medium | 2 | 9 | 0 | 11 |
| Low | 0 | 0 | 0 | 0 |
| Not scored | 0 | 0 | 0 | 0 |
| **Total** | **2** | **10** | **0** | **12** |

R-02 scores highest. The quarterly test across copies found 43 of 50 sample accounts in some copy in September 2028 [3] and 19 in December [2]. The promise of the retention schedule is not yet true for copies.

<a id="tbl-risk-matrix"></a>**Table 4.** Likelihood × impact matrix

| Likelihood \ Impact | 1 | 2 | 3 | 4 | 5 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 5 | — | — | — | — | — |
| 4 | — | — | — | R-02 | — |
| 3 | — | — | R-05, R-12 | R-01, R-04 | — |
| 2 | — | — | — | R-06, R-09, R-11 | R-03, R-07, R-08, R-10 |
| 1 | — | — | — | — | — |

<a id="sec-risks"></a>

# Risks

<a id="tbl-risk-register"></a>**Table 5.** Risks and technical debt by score

| ID | Title | Score | Band |
| :--- | :--- | ---: | :--- |
| R-02 | Data kept beyond its retention in copies | 16 | High |
| R-01 | Personal or draft content exposed through wrong permissions | 12 | Medium |
| R-04 | Access requests answered late or confusingly | 12 | Medium |
| R-03 | A critical data set cannot be restored in time | 10 | Medium |
| R-07 | Customer data used for AI without a decision | 10 | Medium |
| R-08 | Shared data re-identifies customers | 10 | Medium |
| R-10 | A key is lost and backups become unreadable | 10 | Medium |
| R-05 | Records of processing out of date | 9 | Medium |
| R-12 | Scanned paper archive of the acquired chain not classified | 9 | Medium |
| R-06 | Processor contract without required terms | 8 | Medium |
| R-09 | Breach scoping too slow for the deadline | 8 | Medium |
| R-11 | Payroll package on provider-managed keys | 8 | Medium |

<a id="tbl-risk-treatment"></a>**Table 6.** Treatment, ownership and status

| ID | Treatment | Owner | Due | Status |
| :--- | :--- | :--- | :--- | :--- |
| R-02 | Reduce | Records manager | 2029-06-29 | In progress |
| R-01 | Reduce | Head of store operations | 2029-03-29 | In progress |
| R-04 | Reduce | Head of customer service | 2029-03-29 | In progress |
| R-03 | Reduce | Head of infrastructure | 2029-03-29 | In progress |
| R-07 | Avoid | Chief data officer | 2029-06-29 | In progress |
| R-08 | Reduce | Commerce director | 2029-06-29 | In progress |
| R-10 | Reduce | Central data platform team lead | 2029-03-29 | In progress |
| R-05 | Reduce | Head of the governance office | 2029-02-23 | In progress |
| R-12 | Retain | Records manager | 2029-04-24 | Open |
| R-06 | Reduce | Head of legal | 2029-02-19 | In progress |
| R-09 | Reduce | Chief data officer | 2029-06-29 | In progress |
| R-11 | Retain | Head of human resources | 2029-04-24 | Open |

**The two accepted risks.** R-11 is the payroll package, which cannot use customer-managed keys and awaits replacement; its exception under the encryption standard runs until 15 May 2029 [1] [2]. R-12 is the scanned paper archive of the acquired chain, which has no index of its contents yet. The audit committee accepted both for a year on 24 April 2028 and reviews them every quarter. R-11 will need a renewal of three weeks, to the end of its exception, unless the package is replaced earlier [2].

<a id="sec-issues"></a>

# Issues

<a id="tbl-raid-assumptions"></a>**Table 7.** Recorded assumptions

| ID | Title | Owner | Due | Status |
| :--- | :--- | :--- | :--- | :--- |
| A-01 | The authority keeps to the four areas it named | Chief data officer | 2029-03-09 | Open |

<a id="tbl-raid-issues"></a>**Table 8.** Recorded issues

| ID | Title | Owner | Due | Status |
| :--- | :--- | :--- | :--- | :--- |
| I-01 | HR drafts cited by the store assistant | Head of store operations | 2028-04-30 | Closed |
| I-02 | Complaints about access requests from customers of the acquired chain | Chief data officer | 2029-03-29 | Open |
| I-03 | Superseded procedure cited by the store assistant | Head of store operations | 2028-09-30 | Closed |

<a id="tbl-raid-dependencies"></a>**Table 9.** Recorded dependencies

| ID | Title | Owner | Due | Status |
| :--- | :--- | :--- | :--- | :--- |
| D-01 | Records of processing come from the catalog | Head of the governance office | 2029-02-23 | In progress |

**I-01, the HR drafts.** Six weeks into the pilot of the store assistant, it cited a draft HR procedure on shift allowances. A group named "all staff, temporary" had been added months earlier to share one approved document and gave every employee read access to a drive with about 230 drafts. The drafts were removed within a day. The forum added a monthly permission review of the 14 drives and an alert on any new group that grants access to all staff [4]. The privacy operations lead assessed the exposure in the breach log (IN-02) on 23 March 2028: the drafts were procedures that named no employee, so it was logged as a confidentiality incident, not a personal data breach, and nothing was notified [2]. R-01 stays above appetite because file shares outside the 14 drives have no such alert yet [2].

**I-02, the inspection.** The authority announced on 8 January 2029 an inspection after a rise in complaints about access requests, mostly from customers of the acquired chain. It asked for documents within four weeks and announced an on-site visit four weeks later. It named records of processing, rights handling, retention and processor contracts [5]. The self-check of the four areas found the two gaps now scored in R-05 and R-06. Both will be disclosed in the submission due on 5 February with their correction dates; the three records entries are due before the visit. The chief data officer leads the preparation; the data protection officer is the authority's contact point and advises.

**I-03, the superseded procedure.** In early September 2028 the store assistant cited a superseded version of a cash handling procedure. The index rule excluded drafts, but superseded versions kept their approved status and stayed in the index. They are now excluded and leave the index when a new version is approved. The issue was closed in September 2028 [2].

<a id="sec-treatment_plan"></a>

# Treatment Plan

<a id="tbl-treatment"></a>**Table 10.** Treatment plan [2]

| Item | Action | Owner | Due |
| :--- | :--- | :--- | :--- |
| R-01 | The alert for groups that include everyone extended to file shares; posture scan of shares monthly | Head of store operations | 29 March 2029 |
| R-02 | Extracts and test copies registered in the catalog with a class; untracked copies removed | Records manager | 29 June 2029 |
| R-03 | File servers of the acquired chain in the vault since November 2028; file restore test in tier 2 | Head of infrastructure | 29 March 2029 |
| R-04 | Complaints read one by one for their cause; sample of 30 answers a month checked | Head of customer service | 29 March 2029 |
| R-05, D-01 | Three systems entered in the records; a records entry required before go-live; the data protection officer reviews the entries | Head of the governance office | 23 February 2029 |
| R-06 | Amendment of the contract; all 176 processor contracts checked for the clause | Head of legal | 19 February 2029 |
| R-10 | Every key tagged with its data set; owner approves any key deletion | Central data platform team lead | 29 March 2029 |

The audit committee approved the extension of the vault to the file servers in October 2028, in the same meeting in which it was asked [6]. R-03 stayed at 15 until the file servers were in the vault in November 2028; it was then re-scored to 10 [2].

<a id="sec-monitoring_and_review"></a>

# Monitoring and Review

The quarterly report to the audit committee fits on one page: the top ten data risks, six tolerance measures, the breaches of the quarter, control test results and three items of regulatory change [6]. The tolerance measures are the median time to answer an access request, accounts found in copies, critical data sets restored in their tier, Restricted instances on owned keys, folders shared with all staff and records entries older than a year [2]. The forum reviews the register every month, next on 19 February 2029; the audit committee sees it again in April, after the visit.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 21.1: The Data Risk Register*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch21-data-risk-and-compliance-assurance.qmd
2. DocForge data governance examples (2026). *Ready before the assistant reads, and before the inspector asks: illustrative assumptions (cases/procedures-library/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 16.6: Worked Example — The Retention Schedule in Practice*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch16-retention-schedules-and-legal-hold.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 19.6: Worked Example — Opening the Procedures Library to an Assistant*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch19-governing-data-for-ai.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 21.6: Worked Example — Preparing for the Regulator's Visit*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch21-data-risk-and-compliance-assurance.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 21.5: Reporting to the Board*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch21-data-risk-and-compliance-assurance.qmd
