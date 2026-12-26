---
title: "Recovery Plan: Forty Critical Data Sets"
doc_type: bcdr
subtitle: "Which data we recover, how fast, to which point, and how we know"
organisation: "Quillmere Retail Group"
version: "1.1.0"
status: Approved
owner: "Chief data officer"
review_date: "2028-10-30"
language: en
date: "2028-07-24"
data:
  services: "data/services.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Chief data officer"
  reviewers:
    - "Chief information security officer"
    - "Head of infrastructure"
    - "Owners of the 40 data sets"
    - "Head of internal audit"
  approvers:
    - "Data governance forum"
  history:
    - version: "1.0.0"
      date: "2028-04-28"
      author: "Chief data officer"
      changes: "Tiers chosen by owners for 40 data sets; backup policy; vault scope"
    - version: "1.1.0"
      date: "2028-07-24"
      author: "Chief data officer"
      changes: "Results of the first round (31 of 40) and of the second (all nine retested pass); snapshot expiry aligned with the backup promise"
---

# Scope and Context {#sec-scope_and_context}

On 10 January 2028, after a ransomware attack on a competitor, the risk committee asked three questions. Which data could we recover, how fast, and how do we know? It asked the chief data officer and the chief information security officer to answer within six months [@rec-handbook-17-6] [@rec-assumptions].

We started from the six important business services and the 60 critical data sets. With their owners we found the 40 data sets that the important services, payroll and finance depend on. The other 20 are analytical or historical and stay at the default tier [@rec-handbook-17-6].

<!-- standards -->

# Business Impact Analysis {#sec-business_impact_analysis}

Owners placed their data sets in tiers after seeing a cost estimate per tier [@rec-handbook-17-6]. The tier sets the objectives; the owner decides the tier.

| Tier | Data sets | Recovery point | Recovery time | Cyber recovery from the vault | Cost per TB a year |
| :--- | ---: | :--- | :--- | :--- | :--- |
| 1 | 6 | 5 minutes operational; point in time | 1 hour by failover; 4 hours from backup | Within 24 hours | Highest |
| 2 | 12 | 1 hour to 24 hours | 8 hours | Within 72 hours | High |
| 3 | 14 | 24 hours | 3 days | Not in the vault | Medium |
| 4 | 8 | 7 days | 2 weeks | Not in the vault | Low |

: Tiers and objectives [@rec-handbook-17-1] [@rec-assumptions] {#tbl-tiers}

Tier 1 has three numbers because three different events need them. A failed node or zone is a failover to the replica in about an hour. Corruption needs a point-in-time restore from backup within four hours. A destructive attack needs the vault, within 24 hours [@rec-handbook-17-1]. The table below lists the 18 data sets of tiers 1 and 2; tiers 3 and 4 are in the catalog [@rec-assumptions].

<!-- bcdr-bia -->

The payroll export is tier 1 for its consequence, not for its speed: staff must be paid on the day. Its software package runs under a dated key exception until May 2029 [@rec-handbook-17-6].

# Risk Assessment {#sec-risk_assessment}

| Risk | Why it matters for recovery |
| :--- | :--- |
| A copy cannot be decrypted | A key created after the vault scope was set stopped the first vault exercise for nine hours [@rec-handbook-17-6] |
| A dependency nobody wrote down | Available stock is rebuilt from events buffered in the store systems; without them it restores empty, and the central store sales events (tier 2) are not fast enough to replace them |
| Snapshots expire before the promise | Two lakehouse tables could not be restored to the asked date: snapshots expired after 7 days, the backup promise was 35 [@rec-assumptions] |
| Data outside the vault | Anything outside tiers 1 and 2 recovers only from production backups that an attacker may reach |

: What can stop a recovery {#tbl-risks}

# Continuity Strategies {#sec-continuity_strategies}

**Backup policy.** Tiers 1 to 3 follow the 3-2-1-1-0 rule: three copies, on two kinds of media, one off-site, one immutable or isolated, and zero errors in the last restore check. Tier 4 follows a simpler rule of two copies, one off-site [@rec-handbook-17-2].

**Vault scope.** Tiers 1 and 2, with their configuration, identity data and escrowed keys [@rec-handbook-17-6]. The scope follows the tiers: a data set that moves to tier 2 enters the vault the next month.

**Software as a service.** Fourteen applications were reviewed; six received a third-party backup, among them the loyalty platform [@rec-handbook-17-6].

**Every objective is in the catalog**, with the owner who chose it and the date of the last test [@rec-handbook-17-6].

# Recovery Procedures {#sec-recovery_procedures}

Every data set has a written procedure that names its backup, its keys in the escrow inventory, its dependencies and the check that proves the data is right after the restore. A procedure that only its author can follow is not a procedure [@rec-handbook-17-4].

# Roles and Communication {#sec-roles_and_communication}

| Role | In a recovery |
| :--- | :--- |
| Data owner | Decides what is acceptable data loss; confirms the restored data |
| Head of infrastructure | Runs the restore |
| Central data platform team | Provides keys from escrow |
| Chief information security officer | Declares a cyber recovery and opens the vault |
| Chief data officer | Reports readiness to the risk committee |

: Roles {#tbl-roles}

# Exercising and Testing {#sec-exercising_and_testing}

The first round of restore tests covered all 40 data sets in May 2028. Staff who had not built the systems used the written procedures and escrowed keys [@rec-handbook-17-6]. Thirty-one passed. Nine failed: keys missing from escrow, undocumented dependencies, snapshot expiry shorter than the promise, or no procedure at all. All nine passed in the second round, two months later [@rec-handbook-17-6].

<!-- bcdr-tests -->

| Cause | Data sets in the first round | Fix |
| :--- | ---: | :--- |
| Key not in escrow | 3 | Keys escrowed; the encryption standard now requires a test before go-live |
| Undocumented dependency | 3 | Dependencies written into the procedure and the catalog |
| Snapshot expiry shorter than the promise | 2 | 35-day retention on critical lakehouse tables |
| No written procedure | 1 | Procedure written by the person who restored it |

: Why nine failed [@rec-assumptions] {#tbl-failures}

**Tests by people who did not build the system find what experts take for granted** [@rec-handbook-17-6].

# Maintenance and Review {#sec-maintenance_and_review}

The readiness report to the risk committee on 26 June 2028 showed 40 data sets with objectives, the date and result of each last test and the achieved times. It is now quarterly [@rec-handbook-17-6] [@rec-assumptions]. Tier 1 and 2 data sets are tested every quarter, tiers 3 and 4 once a year. The plan is reviewed on 30 October 2028.
