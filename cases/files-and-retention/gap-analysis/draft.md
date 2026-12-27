---
title: "Gap Analysis: One Retention Schedule"
doc_type: "gap-analysis"
subtitle: "Three retention documents that no system applied, against one schedule that systems delete by"
scope: "Retention of all data and records of Quillmere Retail Group and its acquired chain, in nine countries"
baseline_date: "2028-01-03"
target_date: "2028-12-29"
version: "1.0.0"
status: "Approved"
owner: "Records manager"
language: "en"
date: "2028-06-30"
data:
  blocks: "data/blocks.csv"
document_control:
  version: "1.0.0"
  status: "Approved"
  owner: "Records manager"
  reviewers:
    - "Data protection officer"
    - "Chief financial officer"
    - "Data platform team lead"
  approvers:
    - "Head of legal (legal minimum periods, 30 June 2028)"
    - "Data governance forum (30 June 2028)"
  history:
    - version: "0.9.0"
      date: "2028-04-07"
      author: "Records manager"
      changes: "214 requirements cited for nine countries; first draft of 71 classes"
    - version: "1.0.0"
      date: "2028-06-30"
      author: "Records manager"
      changes: "Classes cut to 64; erasure rule per class; hold register made a condition for every disposal job; approved"
---

# Purpose and Scope {#sec-purpose_scope}

On 3 January 2028 the data governance forum asked the records manager, legal and the data protection officer for one retention schedule. It must cover nine countries and be usable by systems within a year [@ret-handbook-16-6] [@ret-assumptions]. The head of legal, with the records manager, decides the retention period for orders [@ret-handbook-1-6]. Legal decides the other legal minimum periods; the records manager owns the schedule; the forum approves it, and the data protection officer advises on maximum periods for personal data [@ret-assumptions]. This analysis compares what we had on that day with what the schedule approved today requires, block by block, and gives each gap to a work package.

We had three retention documents. One came from the original company, one from the acquired chain, and the third was a records list from finance. None covered digital data well, and no system applied any of them [@ret-handbook-16-6]. Until now, every data set without a rule has kept its existing period under the interim rule of the data policy, and some of those periods are indefinite [@ret-handbook-1-6] [@ret-handbook-15-6].

<!-- standards -->

# Baseline Architecture {#sec-baseline}

| Element | January 2028 |
| :--- | :--- |
| Record series | About 180 in three documents, with different names for the same records [@ret-handbook-16-6] |
| Countries | Rules for some countries, none for others; the acquired chain's document covered only its own two countries [@ret-assumptions] |
| Personal data | No maximum periods enforced; order histories of customers who left nine years earlier [@ret-handbook-16-6]. The interim answer on order data sent to the authority in 2027 set a period that no system applied yet [@ret-assumptions] |
| Legal holds | E-mails from legal to IT; about twelve active at any time, the longest the dispute with a former franchisee [@ret-handbook-16-3] |
| Systems | No rule-based disposal; deletion rare and ad hoc; files back to the 1990s [@ret-handbook-15-6] |

: The baseline {#tbl-baseline}

The split of the 180 series between the three documents is approximate, because some series appear in two of them [@ret-assumptions].

# Target Architecture {#sec-target}

The schedule has 64 classes. Each class has a period, a trigger, the countries and laws it rests on, the action at the end and a rule for erasure requests [@ret-handbook-16-2].

| Class (examples) | Period | Trigger | Action at the end | Erasure request |
| :--- | :--- | :--- | :--- | :--- |
| Order personal data, closed accounts | Two years | Account closed | Delete | Delete, unless a warranty claim or dispute is open |
| Order data needed for claims, country rule | The country's longer limitation period | Account closed | Delete | Keep only the fields claims need |
| Accounting records | Longest statutory period of the nine countries | End of financial year | Delete | Keep, with customer identity reduced to what tax law needs |
| Payroll records | Longest statutory period for payroll | End of the tax year of payment | Delete | Keep |
| Store sensor readings | Two years for aggregates | Reading taken | Delete | Not personal data |
| Recruitment files, unsuccessful | Six months | Decision | Delete | Delete |

: Five of the 64 classes [@ret-handbook-16-6] [@ret-assumptions] {#tbl-classes}

Three rules decided most of the design:

- **The longest period wins, and fields go.** Where countries differ, the class takes the longest period. Fields that this period does not need are removed from what is kept. Order data of closed accounts is the one exception, below [@ret-handbook-16-6].
- **Two years for orders of closed accounts.** It covers warranty claims and most disputes. Where a country's limitation period is longer, a country rule keeps the order data needed for claims, and the forum records the residual risk [@ret-handbook-16-6]. A blanket longer period for all countries was asked for "in case", and refused [@ret-assumptions].
- **Holds before deletion.** No job deletes anything until legal's active holds are in the register and the job asks it [@ret-handbook-16-3].

The first draft had 71 classes. The forum asked the platform team to map ten data sets with it, and the team disagreed with the stewards on four of them. Seven classes were merged [@ret-assumptions]. **Fewer classes delete more data than precise ones that nobody can map** [@ret-handbook-16-6].

# Gap Matrices {#sec-gap_matrix}

<!-- gap-summary -->

<!-- gap-matrix -->

# Consolidated Gaps, Solutions and Dependencies {#sec-consolidated}

<!-- gap-consolidated -->

# Stakeholder Concerns and Impact {#sec-impact}

Legal asked that nothing covered by the franchisee dispute disappear. The answer is B-09: a test confirms that records under the hold are skipped and reported as held before the first real run [@ret-handbook-16-6]. Finance asked for the accounting classes to keep identity where tax law needs it, and nothing more. Owners asked how they would know what was deleted; the forum decided that the report of each run goes to the data owner, who can ask for a restore: a file from the recycle bin of the suite within 30 days, a lakehouse table from the snapshot kept 35 days after the run, and central backups only as a last resort [@ret-assumptions].

The privacy team handles about 1,100 erasure requests a year. With an erasure rule per class, a request becomes a lookup instead of a debate [@ret-handbook-16-6].

# Transition and Next Steps {#sec-next_steps}

| Work package | Months of the programme | Output |
| :--- | :--- | :--- |
| WP-1 Requirements and classes | 1 to 3 for requirements, 3 to 6 for classes | 214 cited requirements; 64 classes; erasure rules |
| WP-2 Mapping | 3 to 6 | A class for each of the 60 critical data sets; labels for file collections |
| WP-3 Hold register | 4 to 6 | All active holds in the register; jobs query it |
| WP-4 Disposal | 6 to 12 | Automated disposal for most critical data sets |
| WP-5 Evidence | From month 8 | Monthly deletion report; quarterly test across copies |

: Work packages; month 1 is January 2028 [@ret-handbook-16-6] {#tbl-next}

Backups are not edited. Central backups expire after 35 days; the monthly copies in the recovery vault expire after a year and are never restored into production without the deletions being applied again. The deletion report says both, and counts a deletion complete only when the lakehouse snapshots have expired (35 days) and the vault copies too (a year) [@ret-assumptions]. The schedule is reviewed every year and when a law changes; the records manager owns it.
