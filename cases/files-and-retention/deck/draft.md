# We delete by rule now, and we measure what still survives

*Retention and lifecycle programme, results*

Records management and data governance office · 2029-04-23
# We delete by rule now, and we measure what still survives

<sub>DATA GOVERNANCE FORUM · 23 APRIL 2029</sub>

Retention and lifecycle programme, results

<details>
<summary>Speaker notes</summary>

In March 2027 we could not tell an authority how long we keep order histories. Today: what was deleted, what was kept, two mistakes, and what still outlives its period.

</details>

<sub>THE FILES, WINTER 2027-2028</sub>

## Most of the risk sat in 120 folders

<a id="fig-deck-scan"></a>

![Key figures. 12 million files, about 960,000 with personal data, 2,100 with card numbers, 120 folders open to all employees holding 41,000 files with personal data, fewer than 200 such files after six months.](draft_files/diagram-1.svg)

Figure 1. Key figures diagram: What the file scan found

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 6.6: Worked Example — Classifying Twelve Million Files*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch06-classification-and-sensitivity.qmd

<details>
<summary>Speaker notes</summary>

The card numbers were old call centre exports from a process retired years ago; legal approved their deletion. The open folders held salary lists and sickness notes. They were locked within a week.

</details>

<sub>THE SCHEDULE</sub>

## One schedule of 64 classes replaced three documents nobody applied

| Measure | January 2028 | Today |
|:--- |:--- |:--- |
| Retention documents | 3 | 1 schedule |
| Record series or classes | About 180 | 64 |
| Critical data sets with a class | 0 of 60 | 57 of 60 |
| Critical data sets with automated disposal | 0 | 54 |
| Answer to "how long do you keep orders?" | Weeks | The same day |

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 16.6: Worked Example — The Retention Schedule in Practice*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch16-retention-schedules-and-legal-hold.qmd

<details>
<summary>Speaker notes</summary>

Order details of closed accounts are kept two years, and last month's deletion report proves it. Holds worked first: a test showed records under the franchisee hold skipped and reported as held. The three unmapped data sets serve two purposes each; they are being split.

</details>

<sub>THE FILES WE NEVER LOOKED AT</sub>

## 2.9 million old files deleted, 95 terabytes freed

| Files untouched for seven years | Files |
|:--- |:--- |
| Deleted after owner review | About 2.9 million |
| Archived | About 0.6 million |
| Kept by their owners | About 0.8 million |
| Total | About 4.3 million |

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 15.6: Worked Example — Ending Keep-Everything*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch15-data-lifecycle-management.qmd

<details>
<summary>Speaker notes</summary>

Raw lakehouse loads older than 13 months now expire; the history migrated from the Hadoop cluster sits in curated tables under its classes, and the cluster's unread data was deleted by its own retirement project (assumed, see assumptions). Deletion also serves the storage goal of a third less over two years; its saving is measured at the end of year two.

</details>

## Two mistakes

And the rules they left behind

<sub>WHAT WENT WRONG</sub>

## A notice before the holidays, and a run on closing weekend

### July 2028

- Notice the week before holidays
- Most owners did not answer
- Programme paused two weeks later

### October 2028

- Large run on closing weekend
- Reconciliation table emptied
- Restored from backup within hours

### Rules now

- Eight weeks' notice, never July or August
- Owner signs every first run
- No large run in a close period

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 16.6: Worked Example — The Retention Schedule in Practice*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch16-retention-schedules-and-legal-hold.qmd

<details>
<summary>Speaker notes</summary>

The July notice comes from handbook 15.6; the rule of no notices in July or August is assumed (see assumptions). The table came back from the run's lakehouse snapshot; files come back from the recycle bin; backups are the last resort. In the first sweep, 31 owners asked for files back from the recycle period. All were restored. Deletion is trusted when it is consistent, reported and reversible for a short time.

</details>

<sub>WHAT STILL OUTLIVES ITS PERIOD</sub>

## Fewer deleted accounts survive in copies each quarter

| Quarterly test | Sample accounts found in some copy |
|:--- |:--- |
| September 2028 | 43 of 50 |
| December 2028 | 19 of 50 |
| March 2029 | 7 of 50 |

Source: DocForge data governance examples (2026). *Twelve million files and one retention schedule: illustrative assumptions (cases/files-and-retention/assumptions.yaml)*.

<details>
<summary>Speaker notes</summary>

The survivors sit in marketing extracts, test environments and report caches. The test is our only evidence that a promise to delete is true. Backups are not edited: central ones expire within 35 days, vault copies within a year. The deletion reports and test results are among the evidence the authority may ask for in the inspection announced on 8 January (submission 5 February, visit 5-6 March); its closing letter has not arrived yet.

</details>

<sub>DECISIONS</sub>

## Two decisions for the forum today

- Require every extract and test copy to be registered with a class by 29 June
- Split the three unmapped data sets by purpose by 29 June; March slipped

Source: DocForge data governance examples (2026). *Twelve million files and one retention schedule: illustrative assumptions (cases/files-and-retention/assumptions.yaml)*.

<details>
<summary>Speaker notes</summary>

Unregistered copies are the largest remaining risk of keeping what we promised to delete. Registration costs owners about an hour per copy; the platform removes untracked ones after notice.

</details>
