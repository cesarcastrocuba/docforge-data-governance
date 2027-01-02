# Migration Plan: Ending Keep-Everything

*Defaults, owners and evidence for the deletion of data nobody needs*

2028-09-04
<a id="sec-context_and_scope"></a>

# Context and Scope

Until now we deleted data rarely, and only ad hoc [1]. This plan changes that for the lakehouse, the main databases and about 12 million files, under the retention schedule approved on 30 June 2028 [2]. It is a migration in an unusual direction: most workloads do not move anywhere. They end.

Legal set one condition, and we keep it: no deletion without an approved schedule and a working legal hold process [1]. Both exist since June.

The goal comes from the forum: within two years of the start of the programme, all critical data sets and all file collections have an owner, a retention class and a working disposal rule [1]. The programme also serves the storage goal of a third less cost over two years [3].

This document follows [AWS 7 Rs migration strategies](https://docs.aws.amazon.com/prescriptive-guidance/latest/large-migration-guide/migration-strategies.html) and [TOGAF Standard, 10th Edition, ADM phase F](https://www.opengroup.org/togaf). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-baseline"></a>

# Baseline

<a id="tbl-baseline"></a>**Table 1.** The baseline in June 2028

| Area | Size | State |
| :--- | :--- | :--- |
| Files | About 12 million in 3,400 collections, 0.3 PB | Every collection has an owner and a class since the scan of the winter [4] |
| Files untouched for seven years | About 4.3 million | Nobody has looked at them [1] |
| Lakehouse raw zone | Every load kept; the history migrated from the Hadoop cluster sits in curated tables under its own classes, not here | No expiry [1] [2] |
| Order data | Since 2005, including customers who left nine years ago | No rule applied [1] |

<a id="sec-target"></a>

# Target

Three defaults do most of the work [1]:

1. Every data set without a class keeps its existing period under the interim rule until its owner chooses a class, and no new store keeps data indefinitely.
2. Raw data in the lakehouse expires after 13 months, enough for a year-on-year comparison, unless an owner approves longer.
3. Files not modified for seven years are reviewed by their owners and deleted unless kept.

**Defaults change behaviour more than appeals do.** An owner who does nothing gets the default, and every exception is a decision with a name on it [1].

<a id="sec-strategy_by_workload"></a>

# Strategy by Workload

The workloads are the categories of data we decide about. Retire means delete, retain means keep under rules, relocate means move to a managed repository. The tables come from `data/workloads.csv`.

<a id="tbl-migration-inventory"></a>**Table 2.** Workload inventory

| ID | Workload | Strategy | Wave | Complexity | Owner | Target | Depends on |
| :--- | :--- | :--- | ---: | :--- | :--- | :--- | :--- |
| WL-01 | Order data of closed accounts older than two years | Retire | 1 | Medium | Commerce data owner | Deleted by the disposal job each month; report of each run to the owner | — |
| WL-02 | Raw zone of the lakehouse | Retire | 1 | Low | Data platform team lead | Expiry after 13 months unless the owner approved longer | — |
| WL-03 | Files not modified for seven years or more (about 4.3 million) | Retire | 2 | High | Collection owners | Deleted after eight weeks' notice unless the owner keeps them; 30-day recycle period | — |
| WL-04 | Active files holding personal data (about 0.6 million) | Retain | 2 | Medium | Collection owners | Labelled by class; access reduced to the people who need it | — |
| WL-05 | Records with legal retention (about 0.4 million) | Relocate | 3 | Medium | Records manager | Moved to managed repositories with retention labels from the schedule | WL-03 |
| WL-06 | Remaining active files (about 6.7 million) | Retain | 3 | Low | Collection owners | Default label per collection; retention applied from now on | — |
| WL-07 | Other critical data sets with a class | Retain | 3 | High | Data owners | Kept under its class; a disposal job per data set deletes expired records; monthly report | WL-01 |

<a id="tbl-migration-strategies"></a>**Table 3.** Workloads per migration strategy

| Strategy | Workloads | Share |
| :--- | ---: | ---: |
| Retire | 3 | 42.9% |
| Retain | 3 | 42.9% |
| Rehost | 0 | 0.0% |
| Relocate | 1 | 14.3% |
| Repurchase | 0 | 0.0% |
| Replatform | 0 | 0.0% |
| Refactor | 0 | 0.0% |
| **Total** | **7** | **100.0%** |

<a id="sec-waves_and_schedule"></a>

# Waves and Schedule

<a id="tbl-migration-waves"></a>**Table 4.** Migration waves

| Wave | Workloads | Count |
| ---: | :--- | ---: |
| 1 | WL-01 — Order data of closed accounts older than two years; WL-02 — Raw zone of the lakehouse | 2 |
| 2 | WL-03 — Files not modified for seven years or more (about 4.3 million); WL-04 — Active files holding personal data (about 0.6 million) | 2 |
| 3 | WL-05 — Records with legal retention (about 0.4 million); WL-06 — Remaining active files (about 6.7 million); WL-07 — Other critical data sets with a class | 3 |

<a id="tbl-waves"></a>**Table 5.** Waves

| Wave | Dates | What happens |
| :--- | :--- | :--- |
| 1 | From 1 September 2028 | Raw zone expiry and order data of closed accounts; first runs small and supervised |
| 2 | Notice 4 September to 30 October; deletion from 6 November 2028 | Files untouched for seven years; active personal data labelled |
| 3 | December 2028 to March 2029 | Records to managed repositories; disposal jobs for the other critical data sets |

*Changed in version 1.1.0.* In version 1.0.0 the files came first, with a four-week notice from 10 July. It was the week before the summer holidays, and most owners did not reply. Deletion by default would have applied to their files. We paused on 24 July. The files now form wave 2 and restart today with eight weeks' notice and reminders through managers [1] [2].

<a id="sec-dependencies"></a>

# Dependencies

- The hold register must answer every job; a job that cannot reach it stops [5].
- Each critical data set needs its class in the catalog before its job runs.
- WL-05 depends on WL-03: owners mark the records with legal retention during the wave 2 review of their old files, and only marked records move to managed repositories in wave 3 [2].
- The retirement of the online division's cluster is a separate project of the data platform team. Its unread data is deleted there, not here.

<a id="sec-cutover"></a>

# Cutover

A disposal run is the cutover of this plan. Each run follows the same path.

<a id="fig-run"></a>

![Swimlane with three lanes. The disposal job selects records past their period. It asks the hold register, which returns held records. The job skips held records, deletes or moves the rest and writes a report. The owner reviews the report, or asks for a restore within the 30-day recycle period.](draft_files/diagram-1.svg)

Figure 1. Swimlane diagram: One disposal run

<a id="sec-rollback"></a>

# Rollback

Deletion is trusted when it is consistent, reported and reversible for a short time [1]. Files deleted in the collaboration suite stay in its recycle period for 30 days, and owners can ask for them back. Lakehouse tables keep their snapshots for 35 days after a run, and a table is restored from its snapshot. After those periods there is no rollback, apart from backups: central backups expire after 35 days, and the vault's monthly copies after a year, never restored into production without the deletions being applied again [2].

<a id="sec-validation_and_acceptance"></a>

# Validation and Acceptance

Every run writes a report by owner and by rule. From month 8 of the retention programme, the monthly deletion report covers every mapped data set. Each quarter, 50 sample accounts that should be gone are traced through every copy [6]. A wave is accepted when its report is signed by the owners and the held records are listed as held.

<a id="sec-risks"></a>

# Risks

The risks of this plan are kept in the retention risk register, which also holds the risks of keeping data too long.

<a id="sec-communication"></a>

# Communication

Owners receive a list of their collections with size, date of last change and the findings of the classification scan [1]. Notices go out eight weeks before deletion, never in July or August, with two reminders through managers [2].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 15.6: Worked Example — Ending Keep-Everything*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch15-data-lifecycle-management.qmd
2. DocForge data governance examples (2026). *Twelve million files and one retention schedule: illustrative assumptions (cases/files-and-retention/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 18.7: Worked Example — Aiming to Cut the Storage Bill by a Third*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch18-storage-strategy-and-cost-governance.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 6.6: Worked Example — Classifying Twelve Million Files*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch06-classification-and-sensitivity.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 16.3: Legal Hold and eDiscovery*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch16-retention-schedules-and-legal-hold.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 16.6: Worked Example — The Retention Schedule in Practice*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch16-retention-schedules-and-legal-hold.qmd
