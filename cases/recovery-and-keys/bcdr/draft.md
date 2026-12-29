---
title: "Recovery Plan: Forty Critical Data Sets"
doc_type: bcdr
subtitle: "Which data we recover, how fast, to which point, and how we know"
organisation: "Quillmere Retail Group"
version: "2.0.0"
status: Approved
owner: "Chief data officer"
review_date: "2029-04-30"
language: en
date: "2028-11-24"
data:
  services: "data/services.csv"
document_control:
  version: "2.0.0"
  status: "Approved"
  owner: "Chief data officer"
  reviewers:
    - "Chief information security officer"
    - "Head of infrastructure"
    - "Business continuity"
    - "Owners of the 40 data sets"
    - "Head of internal audit"
  approvers:
    - "Data governance forum"
    - "Audit committee (vault scope)"
  history:
    - version: "1.0.0"
      date: "2028-04-28"
      author: "Chief data officer"
      changes: "Tiers chosen by owners for 40 data sets; backup policy; vault scope"
    - version: "1.1.0"
      date: "2028-07-24"
      author: "Chief data officer"
      changes: "Results of the first round (31 of 40) and of the second (all nine retested pass); snapshot expiry aligned with the backup promise"
    - version: "2.0.0"
      date: "2028-11-24"
      author: "Chief data officer"
      changes: "After the ransomware of 18 September: the acquired chain's file servers in the vault scope, proposed by the forum and approved by the audit committee; a file restore test in tier 2; a readiness report line for data outside the vault; the quarterly round of tier 1 tests of August to October; owners of the tier 1 data sets; strategy per tier 1 data set; dual control for opening the vault"
---

# Scope and Context {#sec-scope_and_context}

On 10 January 2028, after a ransomware attack on a competitor, the risk committee asked three questions. Which data could we recover, how fast, and how do we know? It asked the chief data officer and the chief information security officer to answer within six months [@rec-handbook-17-6] [@rec-assumptions].

We started from the six important business services and the 60 critical data sets. With their owners we found the 40 data sets that the important services, payroll and finance depend on. The other 20 are analytical or historical and receive no tier: ordinary backup only, outside the recovery objectives [@rec-handbook-17-6].

<!-- standards -->

# Business Impact Analysis {#sec-business_impact_analysis}

Owners placed their data sets in tiers after seeing a cost estimate per tier [@rec-handbook-17-6]. The tier sets the objectives; the owner decides the tier.

| Tier | Data sets | Recovery point | Recovery time | Cyber recovery | Restore test |
| :--- | ---: | :--- | :--- | :--- | :--- |
| 1 | 6 | 5 minutes | 1 hour; 4 hours after the loss of the order database's region | Within 24 hours, from the vault | Quarterly, full data set |
| 2 | 12 | 4 hours | 24 hours | Within 72 hours, from the vault | Half-yearly |
| 3 | 14 | 24 hours | 72 hours | Within one week, from isolated copies | Yearly |
| 4 | 8 | 7 days | 2 weeks | Best effort | Sample every two years |

: Tiers and objectives; counts per tier from Section 17.6 [@rec-handbook-17-1] [@rec-handbook-17-6] {#tbl-tiers}

Each owner saw the yearly cost per terabyte of each tier before choosing; tier 1 costs several times tier 3 [@rec-assumptions].

Tier 1 has three recovery times because three kinds of event need them. A failed node or zone is a failover to a replica within the hour. A corruption of the order database is a point-in-time restore, also within the hour. The loss of its whole region allows four hours, the impact tolerance of online ordering, to fail over to the warm standby in the second region. The catalog records that regional objective, as the cloud network architecture cases do. Payments reconciliation reads the order database, so it records the same four hours. A destructive attack needs the vault, within 24 hours [@rec-handbook-17-1] [@rec-handbook-17-6] [@rec-assumptions].

Click-and-collect orders are in tier 2, but the board's impact tolerance of click and collect is 8 hours (enterprise architecture cases). They therefore recover within four hours, with the order database they depend on, which is tighter than the tier's 24 hours. In a destructive attack they come back from the vault within 24 hours. The chief digital officer accepted that maximum for this scenario (detection and response cases) [@rec-assumptions]. The table below lists the 18 data sets of tiers 1 and 2; tiers 3 and 4 are in the catalog [@rec-assumptions].

<!-- bcdr-bia -->

Each tier 1 data set has an owner who chose its tier and confirms its restored data [@rec-handbook-17-6].

| Data set | Owner | Notes |
| :--- | :--- | :--- |
| Order database | Commerce director | Replica failover and point-in-time restore within the hour; regional failover within four hours; vault within 24 hours |
| Available stock | Supply chain director | Rebuilt from events and store systems; 60-second freshness after recovery |
| Payments reconciliation | Finance director | Assigned to Finance by the executive committee |
| Customer data product | Commerce director | Keys escrowed after the first vault exercise |
| Product and price | Merchandising director | Needed by every channel |
| Payroll export | Human resources director | Package under a dated key exception |

: Owners of the tier 1 data sets [@rec-handbook-17-6] {#tbl-owners}

Available stock has no standby copy of its own: it is rebuilt from source, from the events and store systems [@rec-handbook-17-6]. The events are replicated to the second region, where the stock service runs at minimum size and is scaled up to replay them. The plan's four strategies have no separate entry for a rebuild from source, so the table records it as a pilot light, the nearest of them: only the replicated core runs before a recovery [@rec-assumptions].

The payroll export is in tier 1 because staff must be paid on the day, and it keeps the tier's one-hour objective. The package that produces it awaits replacement and runs under a dated key exception until 15 May 2029, so it is kept as a pilot-light copy in the second region rather than a warm standby. A pilot light leaves less margin for a one-hour objective than a warm standby, so the human resources director holds this as a dated objective exception that ends with the key exception on 15 May 2029; each quarterly test checks the hour, and the forum reviews the exception if a test misses it [@rec-handbook-17-6] [@rec-assumptions].

# Risk Assessment {#sec-risk_assessment}

| Risk | Why it matters for recovery |
| :--- | :--- |
| A copy cannot be decrypted | A key that had never been escrowed stopped the first vault exercise for nine hours [@rec-handbook-17-6] |
| A dependency nobody wrote down | A data set restores complete but useless when the reference data it needs was never backed up [@rec-handbook-17-4] |
| Snapshots expire before the promise | Two lakehouse tables could not be restored to the asked date: snapshots expired after 7 days, the backup promise was 35; both figures follow the data engineering cases [@rec-assumptions] |
| Data outside the vault | The acquired chain's file servers were outside it in September 2028 and took about 31 hours to restore [@rec-handbook-17-6]; tier 3 keeps isolated copies outside the vault, with a cyber recovery objective of a week; tier 4 and untiered data have no isolated copy |

: What can stop a recovery {#tbl-risks}

# Continuity Strategies {#sec-continuity_strategies}

**Backup policy.** Tiers 1 to 3 follow the 3-2-1-1-0 rule: three copies, on two kinds of media, one off-site, one immutable or isolated, and zero errors in the last restore check. Tier 4 follows a simpler rule [@rec-handbook-17-6]: two copies, one off-site [@rec-assumptions].

**Vault scope.** Tiers 1 and 2, with their configuration, identity data and escrowed keys [@rec-handbook-17-6]. The scope follows the tiers: a data set that moves to tier 2 enters the vault the next month. Since version 2.0.0 the scope also holds the acquired chain's head-office file servers: after the ransomware of September, the forum proposed adding them and the audit committee approved it [@rec-handbook-17-6]. They are not one of the 40 data sets and have no tier yet, so they enter under a named scope exception. Their owner is the acquired chain's managing director; until their tier is set at the review of 30 April 2029, they follow the vault rules and the file restore test of tier 2 [@rec-assumptions].

**Software as a service.** Fourteen applications were reviewed; six received a third-party backup [@rec-handbook-17-6], among them the loyalty platform [@rec-assumptions].

**Every objective is in the catalog**, with the owner who chose it and the date of the last test [@rec-handbook-17-6].

# Recovery Procedures {#sec-recovery_procedures}

Every data set has a written procedure that names its backup, its keys in the escrow inventory, its dependencies and the check that proves the data is right after the restore. A procedure that only its author can follow is not a procedure [@rec-handbook-17-4].

# Roles and Communication {#sec-roles_and_communication}

| Role | In a recovery |
| :--- | :--- |
| Data owner | Decides what is acceptable data loss; confirms the restored data |
| Head of infrastructure | Runs the restore |
| Central data platform team | Provides keys from escrow |
| Chief information security officer | Declares a cyber recovery; opens the vault together with the crisis lead, under dual control |
| Business continuity | Reviews that objectives fit the tolerances of the services |
| Chief data officer | Reports readiness to the risk committee |

: Roles [@rec-handbook-17-1] [@rec-assumptions] {#tbl-roles}

# Exercising and Testing {#sec-exercising_and_testing}

The first round of restore tests covered all 40 data sets from 2 May to 15 June 2028; the lakehouse tables were tested last, in the quarterly drill of 15 June [@rec-assumptions]. Staff who had not built the systems used the written procedures and escrowed keys [@rec-handbook-17-6]. Thirty-one passed. Nine failed: keys missing from escrow, undocumented dependencies, snapshot expiry shorter than the promise, or no procedure at all. All nine passed in the second round, in July [@rec-handbook-17-6] [@rec-assumptions]. The quarterly round of tier 1 tests of August to October passed six of six [@rec-assumptions].

The half-yearly tests of the eight tier 2 data sets last tested from 23 to 29 May 2028 fall due from 23 to 29 November 2028; those of the four tested in July fall due by 14 January 2029. The readiness report lists every data set overdue for testing [@rec-handbook-17-4]; this plan records no result for a test not yet run.

<!-- bcdr-tests -->

| Cause | Data sets in the first round | Fix |
| :--- | ---: | :--- |
| Key not in escrow | 3 | Keys escrowed; the standard's rule of a restore test before go-live now enforced |
| Dependency on reference data that nobody backed up | 2 | Reference data backed up; dependencies written into the procedure and the catalog |
| Snapshot expiry shorter than the promise | 2 | 35-day retention on critical lakehouse tables |
| Recovery time exceeded for lack of a procedure | 2 | Procedures written by the people who restored them |

: Why nine failed [@rec-handbook-17-4] {#tbl-failures}

**Tests by people who did not build the system find what experts take for granted** [@rec-handbook-17-6].

Nobody had tested the restore of millions of small files, and the September restore of the file servers took about 31 hours. A file restore test is now part of tier 2 [@rec-handbook-17-6].

# Maintenance and Review {#sec-maintenance_and_review}

The readiness report to the risk committee on 26 June 2028 showed 40 data sets with objectives, the date and result of each last test and the achieved times. It is now quarterly, with a line for data outside the vault and the risk its owners accepted [@rec-handbook-17-6] [@rec-assumptions]. Tests follow the tier: quarterly for tier 1, half-yearly for tier 2, yearly for tier 3 and a sample every two years for tier 4 [@rec-handbook-17-1]. Objectives are reviewed yearly or after a major change [@rec-handbook-17-1]; this plan is next reviewed on 30 April 2029, after the vault exercise of March 2029 [@rec-assumptions].
