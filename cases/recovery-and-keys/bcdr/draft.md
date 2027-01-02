# Recovery Plan: Forty Critical Data Sets

*Which data we recover, how fast, to which point, and how we know*

2028-11-24
<a id="sec-scope_and_context"></a>

# Scope and Context

On 10 January 2028, after a ransomware attack on a competitor, the risk committee asked three questions. Which data could we recover, how fast, and how do we know? It asked the chief data officer and the chief information security officer to answer within six months [1] [2].

We started from the six important business services and the 60 critical data sets. With their owners we found the 40 data sets that the important services, payroll and finance depend on. The other 20 are analytical or historical and receive no tier: ordinary backup only, outside the recovery objectives [1].

This document follows [ISO 22301:2019](https://www.iso.org/standard/75106.html) and [ISO/TS 22317:2021](https://www.iso.org/standard/79073.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-business_impact_analysis"></a>

# Business Impact Analysis

Owners placed their data sets in tiers after seeing a cost estimate per tier [1]. The tier sets the objectives; the owner decides the tier.

<a id="tbl-tiers"></a>**Table 1.** Tiers and objectives; counts per tier from Section 17.6 [3] [1]

| Tier | Data sets | Recovery point | Recovery time | Cyber recovery | Restore test |
| :--- | ---: | :--- | :--- | :--- | :--- |
| 1 | 6 | 5 minutes | 1 hour; 4 hours after the loss of the order database's region | Within 24 hours, from the vault | Quarterly, full data set |
| 2 | 12 | 4 hours | 24 hours | Within 72 hours, from the vault | Half-yearly |
| 3 | 14 | 24 hours | 72 hours | Within one week, from isolated copies | Yearly |
| 4 | 8 | 7 days | 2 weeks | Best effort | Sample every two years |

Each owner saw the yearly cost per terabyte of each tier before choosing; tier 1 costs several times tier 3 [2].

Tier 1 has three recovery times because three kinds of event need them. A failed node or zone is a failover to a replica within the hour. A corruption of the order database is a point-in-time restore, also within the hour. The loss of its whole region allows four hours, the impact tolerance of online ordering, to fail over to the warm standby in the second region. The catalog records that regional objective, as the cloud network architecture cases do. Payments reconciliation reads the order database, so it records the same four hours. A destructive attack needs the vault, within 24 hours [3] [1] [2].

Click-and-collect orders are in tier 2, but the board's impact tolerance of click and collect is 8 hours (enterprise architecture cases). They therefore recover within four hours, with the order database they depend on, which is tighter than the tier's 24 hours. In a destructive attack they come back from the vault within 24 hours. The chief digital officer accepted that maximum for this scenario (detection and response cases) [2]. The table below lists the 18 data sets of tiers 1 and 2; tiers 3 and 4 are in the catalog [2].

<a id="tbl-bcdr-bia"></a>**Table 2.** Business impact analysis

| Service | Tier | MTPD | RTO | RPO | Strategy |
| :--- | :--- | ---: | ---: | ---: | :--- |
| Available stock | Tier 1 | 4h | 1h | 5m | Pilot light |
| Customer data product | Tier 1 | 24h | 1h | 5m | Warm standby |
| Order database | Tier 1 | 4h | 4h | 5m | Warm standby |
| Payments reconciliation | Tier 1 | 24h | 4h | 5m | Warm standby |
| Payroll export | Tier 1 | 48h | 1h | 5m | Pilot light |
| Product and price | Tier 1 | 4h | 1h | 5m | Warm standby |
| Carrier manifests | Tier 2 | 72h | 24h | 4h | Backup and restore |
| Click-and-collect orders | Tier 2 | 8h | 4h | 4h | Backup and restore |
| Finance ledger export | Tier 2 | 72h | 24h | 4h | Backup and restore |
| Gift card balances | Tier 2 | 72h | 24h | 4h | Backup and restore |
| Loyalty members (software as a service) | Tier 2 | 72h | 24h | 4h | Backup and restore |
| Marketplace settlements | Tier 2 | 72h | 24h | 4h | Backup and restore |
| Personnel master data | Tier 2 | 72h | 24h | 4h | Backup and restore |
| Promotions calendar | Tier 2 | 72h | 24h | 4h | Backup and restore |
| Purchase orders | Tier 2 | 72h | 24h | 4h | Backup and restore |
| Store sales events | Tier 2 | 72h | 24h | 4h | Backup and restore |
| Supplier master data | Tier 2 | 72h | 24h | 4h | Backup and restore |
| Warehouse stock | Tier 2 | 72h | 24h | 4h | Backup and restore |

Each tier 1 data set has an owner who chose its tier and confirms its restored data [1].

<a id="tbl-owners"></a>**Table 3.** Owners of the tier 1 data sets [1]

| Data set | Owner | Notes |
| :--- | :--- | :--- |
| Order database | Commerce director | Replica failover and point-in-time restore within the hour; regional failover within four hours; vault within 24 hours |
| Available stock | Supply chain director | Rebuilt from events and store systems; 60-second freshness after recovery |
| Payments reconciliation | Finance director | Assigned to Finance by the executive committee |
| Customer data product | Commerce director | Keys escrowed after the first vault exercise |
| Product and price | Merchandising director | Needed by every channel |
| Payroll export | Human resources director | Package under a dated key exception |

Available stock has no standby copy of its own: it is rebuilt from source, from the events and store systems [1]. The events are replicated to the second region, where the stock service runs at minimum size and is scaled up to replay them. The plan's four strategies have no separate entry for a rebuild from source, so the table records it as a pilot light, the nearest of them: only the replicated core runs before a recovery [2].

The payroll export is in tier 1 because staff must be paid on the day, and it keeps the tier's one-hour objective. The package that produces it awaits replacement and runs under a dated key exception until 15 May 2029, so it is kept as a pilot-light copy in the second region rather than a warm standby. A pilot light leaves less margin for a one-hour objective than a warm standby, so the human resources director holds this as a dated objective exception that ends with the key exception on 15 May 2029; each quarterly test checks the hour, and the forum reviews the exception if a test misses it [1] [2].

<a id="sec-risk_assessment"></a>

# Risk Assessment

<a id="tbl-risks"></a>**Table 4.** What can stop a recovery

| Risk | Why it matters for recovery |
| :--- | :--- |
| A copy cannot be decrypted | A key that had never been escrowed stopped the first vault exercise for nine hours [1] |
| A dependency nobody wrote down | A data set restores complete but useless when the reference data it needs was never backed up [4] |
| Snapshots expire before the promise | Two lakehouse tables could not be restored to the asked date: snapshots expired after 7 days, the backup promise was 35; both figures follow the data engineering cases [2] |
| Data outside the vault | The acquired chain's file servers were outside it in September 2028 and took about 31 hours to restore [1]; tier 3 keeps isolated copies outside the vault, with a cyber recovery objective of a week; tier 4 and untiered data have no isolated copy |

<a id="sec-continuity_strategies"></a>

# Continuity Strategies

**Backup policy.** Tiers 1 to 3 follow the 3-2-1-1-0 rule: three copies, on two kinds of media, one off-site, one immutable or isolated, and zero errors in the last restore check. Tier 4 follows a simpler rule [1]: two copies, one off-site [2].

**Vault scope.** Tiers 1 and 2, with their configuration, identity data and escrowed keys [1]. The scope follows the tiers: a data set that moves to tier 2 enters the vault the next month. Since version 2.0.0 the scope also holds the acquired chain's head-office file servers: after the ransomware of September, the forum proposed adding them and the audit committee approved it [1]. They are not one of the 40 data sets and have no tier yet, so they enter under a named scope exception. Their owner is the acquired chain's managing director; until their tier is set at the review of 30 April 2029, they follow the vault rules and the file restore test of tier 2 [2].

**Software as a service.** Fourteen applications were reviewed; six received a third-party backup [1], among them the loyalty platform [2].

**Every objective is in the catalog**, with the owner who chose it and the date of the last test [1].

<a id="sec-recovery_procedures"></a>

# Recovery Procedures

Every data set has a written procedure that names its backup, its keys in the escrow inventory, its dependencies and the check that proves the data is right after the restore. A procedure that only its author can follow is not a procedure [4].

<a id="sec-roles_and_communication"></a>

# Roles and Communication

<a id="tbl-roles"></a>**Table 5.** Roles [3] [2]

| Role | In a recovery |
| :--- | :--- |
| Data owner | Decides what is acceptable data loss; confirms the restored data |
| Head of infrastructure | Runs the restore |
| Central data platform team | Provides keys from escrow |
| Chief information security officer | Declares a cyber recovery; opens the vault together with the crisis lead, under dual control |
| Business continuity | Reviews that objectives fit the tolerances of the services |
| Chief data officer | Reports readiness to the risk committee |

<a id="sec-exercising_and_testing"></a>

# Exercising and Testing

The first round of restore tests covered all 40 data sets from 2 May to 15 June 2028; the lakehouse tables were tested last, in the quarterly drill of 15 June [2]. Staff who had not built the systems used the written procedures and escrowed keys [1]. Thirty-one passed. Nine failed: keys missing from escrow, undocumented dependencies, snapshot expiry shorter than the promise, or no procedure at all. All nine passed in the second round, in July [1] [2]. The quarterly round of tier 1 tests of August to October passed six of six [2].

The half-yearly tests of the eight tier 2 data sets last tested from 23 to 29 May 2028 fall due from 23 to 29 November 2028; those of the four tested in July fall due by 14 January 2029. The readiness report lists every data set overdue for testing [4]; this plan records no result for a test not yet run.

<a id="tbl-bcdr-tests"></a>**Table 6.** Continuity exercise record

| Service | Last test | Result |
| :--- | :--- | :--- |
| Available stock | 2028-10-10 | Pass |
| Customer data product | 2028-08-16 | Pass |
| Order database | 2028-09-14 | Pass |
| Payments reconciliation | 2028-08-16 | Pass |
| Payroll export | 2028-10-11 | Pass |
| Product and price | 2028-08-17 | Pass |
| Carrier manifests | 2028-05-29 | Pass |
| Click-and-collect orders | 2028-05-24 | Pass |
| Finance ledger export | 2028-05-25 | Pass |
| Gift card balances | 2028-05-26 | Pass |
| Loyalty members (software as a service) | 2028-07-13 | Pass |
| Marketplace settlements | 2028-05-26 | Pass |
| Personnel master data | 2028-05-25 | Pass |
| Promotions calendar | 2028-07-14 | Pass |
| Purchase orders | 2028-05-23 | Pass |
| Store sales events | 2028-05-23 | Pass |
| Supplier master data | 2028-05-24 | Pass |
| Warehouse stock | 2028-07-13 | Pass |

<a id="tbl-failures"></a>**Table 7.** Why nine failed [4]

| Cause | Data sets in the first round | Fix |
| :--- | ---: | :--- |
| Key not in escrow | 3 | Keys escrowed; the standard's rule of a restore test before go-live now enforced |
| Dependency on reference data that nobody backed up | 2 | Reference data backed up; dependencies written into the procedure and the catalog |
| Snapshot expiry shorter than the promise | 2 | 35-day retention on critical lakehouse tables |
| Recovery time exceeded for lack of a procedure | 2 | Procedures written by the people who restored them |

**Tests by people who did not build the system find what experts take for granted** [1].

Nobody had tested the restore of millions of small files, and the September restore of the file servers took about 31 hours. A file restore test is now part of tier 2 [1].

<a id="sec-maintenance_and_review"></a>

# Maintenance and Review

The readiness report to the risk committee on 26 June 2028 showed 40 data sets with objectives, the date and result of each last test and the achieved times. It is now quarterly, with a line for data outside the vault and the risk its owners accepted [1] [2]. Tests follow the tier: quarterly for tier 1, half-yearly for tier 2, yearly for tier 3 and a sample every two years for tier 4 [3]. Objectives are reviewed yearly or after a major change [3]; this plan is next reviewed on 30 April 2029, after the vault exercise of March 2029 [2].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 17.6: Worked Example — Recovery Objectives for Forty Data Sets*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch17-backup-recovery-and-continuity-policy.qmd
2. DocForge data governance examples (2026). *Which data can we recover, and with which keys?: illustrative assumptions (cases/recovery-and-keys/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 17.1: Recovery Objectives per Data Set*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch17-backup-recovery-and-continuity-policy.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 17.4: Restore Testing Requirements*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch17-backup-recovery-and-continuity-policy.qmd
