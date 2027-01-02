# Gap Analysis: One Retention Schedule

*Three retention documents that no system applied, against one schedule that systems delete by*

2028-06-30
<a id="sec-purpose_scope"></a>

# Purpose and Scope

On 3 January 2028 the data governance forum asked the records manager, legal and the data protection officer for one retention schedule. It must cover nine countries and be usable by systems within a year [1] [2]. The head of legal, with the records manager, decides the retention period for orders [3]. Legal decides the other legal minimum periods; the records manager owns the schedule; the forum approves it, and the data protection officer advises on maximum periods for personal data [2]. This analysis compares what we had on that day with what the schedule approved today requires, block by block, and gives each gap to a work package.

We had three retention documents. One came from the original company, one from the acquired chain, and the third was a records list from finance. None covered digital data well, and no system applied any of them [1]. Until now, every data set without a rule has kept its existing period under the interim rule of the data policy, and some of those periods are indefinite [3] [4].

This document follows The TOGAF Standard, 10th Edition: ADM Techniques, Gap Analysis (The Open Group, 2022) and [TOGAF 9.2, chapter 23 Gap Analysis (The Open Group, 2018)](https://pubs.opengroup.org/architecture/togaf9-doc/arch/chap23.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-baseline"></a>

# Baseline Architecture

<a id="tbl-baseline"></a>**Table 1.** The baseline

| Element | January 2028 |
| :--- | :--- |
| Record series | About 180 in three documents, with different names for the same records [1] |
| Countries | Rules for some countries, none for others; the acquired chain's document covered only its own two countries [2] |
| Personal data | No maximum periods enforced; order histories of customers who left nine years earlier [1]. The interim answer on order data sent to the authority in 2027 set a period that no system applied yet [2] |
| Legal holds | E-mails from legal to IT; about twelve active at any time, the longest the dispute with a former franchisee [5] |
| Systems | No rule-based disposal; deletion rare and ad hoc; files back to the 1990s [4] |

The split of the 180 series between the three documents is approximate, because some series appear in two of them [2].

<a id="sec-target"></a>

# Target Architecture

The schedule has 64 classes. Each class has a period, a trigger, the countries and laws it rests on, the action at the end and a rule for erasure requests [6].

<a id="tbl-classes"></a>**Table 2.** Five of the 64 classes [1] [2]

| Class (examples) | Period | Trigger | Action at the end | Erasure request |
| :--- | :--- | :--- | :--- | :--- |
| Order personal data, closed accounts | Two years | Account closed | Delete | Delete, unless a warranty claim or dispute is open |
| Order data needed for claims, country rule | The country's longer limitation period | Account closed | Delete | Keep only the fields claims need |
| Accounting records | Longest statutory period of the nine countries | End of financial year | Delete | Keep, with customer identity reduced to what tax law needs |
| Payroll records | Longest statutory period for payroll | End of the tax year of payment | Delete | Keep |
| Store sensor readings | Two years for aggregates | Reading taken | Delete | Not personal data |
| Recruitment files, unsuccessful | Six months | Decision | Delete | Delete |

Three rules decided most of the design:

- **The longest period wins, and fields go.** Where countries differ, the class takes the longest period. Fields that this period does not need are removed from what is kept. Order data of closed accounts is the one exception, below [1].
- **Two years for orders of closed accounts.** It covers warranty claims and most disputes. Where a country's limitation period is longer, a country rule keeps the order data needed for claims, and the forum records the residual risk [1]. A blanket longer period for all countries was asked for "in case", and refused [2].
- **Holds before deletion.** No job deletes anything until legal's active holds are in the register and the job asks it [5].

The first draft had 71 classes. The forum asked the platform team to map ten data sets with it, and the team disagreed with the stewards on four of them. Seven classes were merged [2]. **Fewer classes delete more data than precise ones that nobody can map** [1].

<a id="sec-gap_matrix"></a>

# Gap Matrices

<a id="tbl-gap-summary"></a>**Table 3.** Gap summary by architecture domain

| Architecture domain | Included | Eliminated | New | Gaps |
| :--- | ---: | ---: | ---: | ---: |
| Business | 0 | 4 | 2 | 6 |
| Data | 0 | 0 | 3 | 3 |
| Application | 0 | 1 | 2 | 3 |
| Technology | 0 | 0 | 1 | 1 |
| **Total** | **0** | **5** | **8** | **13** |

<a id="tbl-gap-matrix-business"></a>**Table 4.** Gap matrix: Business Architecture

| Baseline ↓ / Target → | One retention schedule of 64 classes for nine countries | Erasure rule per class (delete; restrict; keep minimized) | Eliminated |
| :--- | :--- | :--- | :--- |
| **Retention rules of the original company (about 90 series)** |   |   | Correctly eliminated |
| **Retention rules of the acquired chain (about 60 series)** |   |   | Correctly eliminated |
| **Finance records list (about 30 series)** |   |   | Correctly eliminated |
| **Interim rule (existing periods kept)** |   |   | Correctly eliminated |
| **New** | Develop | Develop |   |

<a id="tbl-gap-matrix-data"></a>**Table 5.** Gap matrix: Data Architecture

| Baseline ↓ / Target → | Retention class recorded for each critical data set | Retention labels for files in the collaboration suite | Monthly deletion report and quarterly test across copies | Eliminated |
| :--- | :--- | :--- | :--- | :--- |
| **New** | Develop | Develop | Develop |   |

<a id="tbl-gap-matrix-application"></a>**Table 6.** Gap matrix: Application Architecture

| Baseline ↓ / Target → | Legal hold register queried by every disposal job | Disposal jobs for the lakehouse and the main databases | Eliminated |
| :--- | :--- | :--- | :--- |
| **Legal holds in a spreadsheet** |   |   | Correctly eliminated |
| **New** | Develop | Develop |   |

<a id="tbl-gap-matrix-technology"></a>**Table 7.** Gap matrix: Technology Architecture

| Baseline ↓ / Target → | Default policies of the collaboration suite | Eliminated |
| :--- | :--- | :--- |
| **New** | Develop |   |

<a id="sec-consolidated"></a>

# Consolidated Gaps, Solutions and Dependencies

<a id="tbl-gap-consolidated"></a>**Table 8.** Consolidated gaps, solutions and dependencies

| No. | Architecture | Gap | Potential solutions | Dependencies |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Business | Eliminated: Retention rules of the original company (about 90 series) (process) | Correctly eliminated. Replaced by the group schedule; each series mapped to a class (work package WP-1 Requirements and classes) | One retention schedule of 64 classes for nine countries |
| 2 | Business | Eliminated: Retention rules of the acquired chain (about 60 series) (process) | Correctly eliminated. Replaced by the group schedule; each series mapped to a class (work package WP-1 Requirements and classes) | One retention schedule of 64 classes for nine countries |
| 3 | Business | Eliminated: Finance records list (about 30 series) (process) | Correctly eliminated. Accounting classes in the schedule with the longest statutory period of the nine countries (work package WP-1 Requirements and classes) | One retention schedule of 64 classes for nine countries |
| 4 | Business | New: One retention schedule of 64 classes for nine countries (process) | Develop. Records manager with legal and the privacy officer; 214 cited requirements (work package WP-1 Requirements and classes) | — |
| 5 | Business | New: Erasure rule per class (delete; restrict; keep minimized) (process) | Develop. Privacy team looks up the class instead of debating each request (work package WP-1 Requirements and classes) | One retention schedule of 64 classes for nine countries |
| 6 | Business | Eliminated: Interim rule (existing periods kept) (process) | Correctly eliminated. Applies only to data sets that have no class yet (work package WP-2 Mapping) | Retention class recorded for each critical data set |
| 7 | Data | New: Retention class recorded for each critical data set (information) | Develop. Catalog field set by the owner; publication blocked without it (work package WP-2 Mapping) | One retention schedule of 64 classes for nine countries |
| 8 | Data | New: Retention labels for files in the collaboration suite (information) | Develop. Default label per collection from its class; records moved to managed repositories (work package WP-2 Mapping) | One retention schedule of 64 classes for nine countries |
| 9 | Data | New: Monthly deletion report and quarterly test across copies (information) | Develop. One report by owner and rule; 50 sample accounts traced through every copy each quarter (work package WP-5 Evidence) | Disposal jobs for the lakehouse and the main databases, Default policies of the collaboration suite |
| 10 | Application | Eliminated: Legal holds in a spreadsheet | Correctly eliminated. Moved to the hold register before any deletion (work package WP-3 Hold register) | Legal hold register queried by every disposal job |
| 11 | Application | New: Legal hold register queried by every disposal job | Develop. Legal owns the entries; the platform owns the query (work package WP-3 Hold register) | — |
| 12 | Application | New: Disposal jobs for the lakehouse and the main databases | Develop. Built by the platform team; each run checks holds and writes a report (work package WP-4 Disposal) | Retention class recorded for each critical data set, Legal hold register queried by every disposal job |
| 13 | Technology | New: Default policies of the collaboration suite | Develop. Retention policies applied from the labels; recycle period kept (work package WP-4 Disposal) | Retention labels for files in the collaboration suite, Legal hold register queried by every disposal job |

<a id="sec-impact"></a>

# Stakeholder Concerns and Impact

Legal asked that nothing covered by the franchisee dispute disappear. The answer is B-09: a test confirms that records under the hold are skipped and reported as held before the first real run [1]. Finance asked for the accounting classes to keep identity where tax law needs it, and nothing more. Owners asked how they would know what was deleted; the forum decided that the report of each run goes to the data owner, who can ask for a restore: a file from the recycle bin of the suite within 30 days, a lakehouse table from the snapshot kept 35 days after the run, and central backups only as a last resort [2].

The privacy team handles about 1,100 erasure requests a year. With an erasure rule per class, a request becomes a lookup instead of a debate [1].

<a id="sec-next_steps"></a>

# Transition and Next Steps

<a id="tbl-next"></a>**Table 9.** Work packages; month 1 is January 2028 [1]

| Work package | Months of the programme | Output |
| :--- | :--- | :--- |
| WP-1 Requirements and classes | 1 to 3 for requirements, 3 to 6 for classes | 214 cited requirements; 64 classes; erasure rules |
| WP-2 Mapping | 3 to 6 | A class for each of the 60 critical data sets; labels for file collections |
| WP-3 Hold register | 4 to 6 | All active holds in the register; jobs query it |
| WP-4 Disposal | 6 to 12 | Automated disposal for most critical data sets |
| WP-5 Evidence | From month 8 | Monthly deletion report; quarterly test across copies |

Backups are not edited. Central backups expire after 35 days; the monthly copies in the recovery vault expire after a year and are never restored into production without the deletions being applied again. The deletion report says both, and counts a deletion complete only when the lakehouse snapshots have expired (35 days) and the vault copies too (a year) [2]. The schedule is reviewed every year and when a law changes; the records manager owns it.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 16.6: Worked Example — The Retention Schedule in Practice*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch16-retention-schedules-and-legal-hold.qmd
2. DocForge data governance examples (2026). *Twelve million files and one retention schedule: illustrative assumptions (cases/files-and-retention/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 1.6: Worked Example — Scoping Governance for the Retailer*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch01-data-governance-foundations.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 15.6: Worked Example — Ending Keep-Everything*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch15-data-lifecycle-management.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 16.3: Legal Hold and eDiscovery*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch16-retention-schedules-and-legal-hold.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 16.2: Building a Retention Schedule*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch16-retention-schedules-and-legal-hold.qmd
