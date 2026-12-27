---
title: "Migration Plan: Ending Keep-Everything"
subtitle: "Defaults, owners and evidence for the deletion of data nobody needs"
doc_type: "migration-plan"
program: "Lifecycle programme 2028-2029"
version: "1.1.0"
status: "Approved"
owner: "Chief data officer"
start: "2028-07-03"
end: "2029-03-30"
language: "en"
date: "2028-09-04"
diagram_style: classic
data:
  workloads: "data/workloads.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Chief data officer"
  reviewers:
    - "Records manager"
    - "Head of legal"
    - "Data protection officer"
    - "Data platform team lead"
  approvers:
    - "Data governance forum"
  history:
    - version: "1.0.0"
      date: "2028-06-30"
      author: "Chief data officer"
      changes: "Three defaults, three waves, disposal with hold check; approved with the retention schedule"
    - version: "1.1.0"
      date: "2028-09-04"
      author: "Chief data officer"
      changes: "The files wave (wave 1 in 1.0.0) paused in July and restarted as wave 2: eight weeks' notice, reminders through managers, 30-day recycle period of the suite confirmed for deleted files"
---

# Context and Scope {#sec-context_and_scope}

Until now we deleted data rarely, and only ad hoc [@ret-handbook-15-6]. This plan changes that for the lakehouse, the main databases and about 12 million files, under the retention schedule approved on 30 June 2028 [@ret-assumptions]. It is a migration in an unusual direction: most workloads do not move anywhere. They end.

Legal set one condition, and we keep it: no deletion without an approved schedule and a working legal hold process [@ret-handbook-15-6]. Both exist since June.

The goal comes from the forum: within two years of the start of the programme, all critical data sets and all file collections have an owner, a retention class and a working disposal rule [@ret-handbook-15-6]. The programme also serves the storage goal of a third less cost over two years [@ret-handbook-18-7].

<!-- standards -->

# Baseline {#sec-baseline}

| Area | Size | State |
| :--- | :--- | :--- |
| Files | About 12 million in 3,400 collections, 0.3 PB | Every collection has an owner and a class since the scan of the winter [@ret-handbook-6-6] |
| Files untouched for seven years | About 4.3 million | Nobody has looked at them [@ret-handbook-15-6] |
| Lakehouse raw zone | Every load kept; the history migrated from the Hadoop cluster sits in curated tables under its own classes, not here | No expiry [@ret-handbook-15-6] [@ret-assumptions] |
| Order data | Since 2005, including customers who left nine years ago | No rule applied [@ret-handbook-15-6] |

: The baseline in June 2028 {#tbl-baseline}

# Target {#sec-target}

Three defaults do most of the work [@ret-handbook-15-6]:

1. Every data set without a class keeps its existing period under the interim rule until its owner chooses a class, and no new store keeps data indefinitely.
2. Raw data in the lakehouse expires after 13 months, enough for a year-on-year comparison, unless an owner approves longer.
3. Files not modified for seven years are reviewed by their owners and deleted unless kept.

**Defaults change behaviour more than appeals do.** An owner who does nothing gets the default, and every exception is a decision with a name on it [@ret-handbook-15-6].

# Strategy by Workload {#sec-strategy_by_workload}

The workloads are the categories of data we decide about. Retire means delete, retain means keep under rules, relocate means move to a managed repository. The tables come from `data/workloads.csv`.

<!-- migration-inventory -->

<!-- migration-strategy-summary -->

# Waves and Schedule {#sec-waves_and_schedule}

<!-- migration-waves -->

| Wave | Dates | What happens |
| :--- | :--- | :--- |
| 1 | From 1 September 2028 | Raw zone expiry and order data of closed accounts; first runs small and supervised |
| 2 | Notice 4 September to 30 October; deletion from 6 November 2028 | Files untouched for seven years; active personal data labelled |
| 3 | December 2028 to March 2029 | Records to managed repositories; disposal jobs for the other critical data sets |

: Waves {#tbl-waves}

*Changed in version 1.1.0.* In version 1.0.0 the files came first, with a four-week notice from 10 July. It was the week before the summer holidays, and most owners did not reply. Deletion by default would have applied to their files. We paused on 24 July. The files now form wave 2 and restart today with eight weeks' notice and reminders through managers [@ret-handbook-15-6] [@ret-assumptions].

# Dependencies {#sec-dependencies}

- The hold register must answer every job; a job that cannot reach it stops [@ret-handbook-16-3].
- Each critical data set needs its class in the catalog before its job runs.
- WL-05 depends on WL-03: owners mark the records with legal retention during the wave 2 review of their old files, and only marked records move to managed repositories in wave 3 [@ret-assumptions].
- The retirement of the online division's cluster is a separate project of the data platform team. Its unread data is deleted there, not here.

# Cutover {#sec-cutover}

A disposal run is the cutover of this plan. Each run follows the same path.

```diagram
type: swimlane
orientation: landscape
id: fig-run
title: "One disposal run"
alt: "Swimlane with three lanes. The disposal job selects records past their period. It asks the hold register, which returns held records. The job skips held records, deletes or moves the rest and writes a report. The owner reviews the report, or asks for a restore within the 30-day recycle period."
lanes:
  - {id: job, label: Disposal job}
  - {id: legal, label: Hold register}
  - {id: owner, label: Owner}
steps:
  - {id: select, lane: job, kind: task, label: "Select records past period", at: 0}
  - {id: holds, lane: legal, kind: task, label: "Return held records", at: 1}
  - {id: act, lane: job, kind: task, label: "Skip held; delete; report", at: 2}
  - {id: sign, lane: owner, kind: task, label: "Review, or ask a restore in 30 days", at: 3}
flows:
  - {from: select, to: holds}
  - {from: holds, to: act}
  - {from: act, to: sign}
```

# Rollback {#sec-rollback}

Deletion is trusted when it is consistent, reported and reversible for a short time [@ret-handbook-15-6]. Files deleted in the collaboration suite stay in its recycle period for 30 days, and owners can ask for them back. Lakehouse tables keep their snapshots for 35 days after a run, and a table is restored from its snapshot. After those periods there is no rollback, apart from backups: central backups expire after 35 days, and the vault's monthly copies after a year, never restored into production without the deletions being applied again [@ret-assumptions].

# Validation and Acceptance {#sec-validation_and_acceptance}

Every run writes a report by owner and by rule. From month 8 of the retention programme, the monthly deletion report covers every mapped data set. Each quarter, 50 sample accounts that should be gone are traced through every copy [@ret-handbook-16-6]. A wave is accepted when its report is signed by the owners and the held records are listed as held.

# Risks {#sec-risks}

The risks of this plan are kept in the retention risk register, which also holds the risks of keeping data too long.

# Communication {#sec-communication}

Owners receive a list of their collections with size, date of last change and the findings of the classification scan [@ret-handbook-15-6]. Notices go out eight weeks before deletion, never in July or August, with two reminders through managers [@ret-assumptions].
