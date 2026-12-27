---
title: "We delete by rule now, and we measure what still survives"
subtitle: "Retention and lifecycle programme, results"
author: "Records management and data governance office"
doc_type: "presentation"
language: "en"
template: "modern"
date: "2029-04-23"
topic: "Data retention"
variants: [full, condensed]
---

<!-- layout: title -->
Kicker: Data governance forum · 23 April 2029
# We delete by rule now, and we measure what still survives
Retention and lifecycle programme, results

Note:
In March 2027 we could not tell an authority how long we keep order histories. Today: what was deleted, what was kept, two mistakes, and what still outlives its period.

---

<!-- layout: content -->
Kicker: The files, winter 2027-2028
# Most of the risk sat in 120 folders

```diagram
type: stats
id: fig-deck-scan
title: "What the file scan found"
alt: "Key figures. 12 million files, about 960,000 with personal data, 2,100 with card numbers, 120 folders open to all employees holding 41,000 files with personal data, fewer than 200 such files after six months."
items:
  - {value: "12 M", label: Files scanned}
  - {value: "960 k", label: With personal data}
  - {value: "2,100", label: With card numbers}
  - {value: "120", label: Open folders at risk}
  - {value: "41 k", label: Exposed files}
  - {value: "< 200", label: Exposed after six months}
```

Source: [@ret-handbook-6-6]

Note:
The card numbers were old call centre exports from a process retired years ago; legal approved their deletion. The open folders held salary lists and sickness notes. They were locked within a week.

---

<!-- layout: comparison -->
Kicker: The schedule
# One schedule of 64 classes replaced three documents nobody applied

| Measure | January 2028 | Today |
| :--- | :--- | :--- |
| Retention documents | 3 | 1 schedule {.highlight} |
| Record series or classes | About 180 | 64 |
| Critical data sets with a class | 0 of 60 | 57 of 60 |
| Critical data sets with automated disposal | 0 | 54 |
| Answer to "how long do you keep orders?" | Weeks | The same day |

Source: [@ret-handbook-16-6]

Note:
Order details of closed accounts are kept two years, and last month's deletion report proves it. Holds worked first: a test showed records under the franchisee hold skipped and reported as held. The three unmapped data sets serve two purposes each; they are being split.

---

<!-- layout: comparison -->
Kicker: The files we never looked at
# 2.9 million old files deleted, 95 terabytes freed

| Files untouched for seven years | Files |
| :--- | :--- |
| Deleted after owner review | About 2.9 million {.highlight} |
| Archived | About 0.6 million |
| Kept by their owners | About 0.8 million |
| Total | About 4.3 million |

Source: [@ret-handbook-15-6]

Note:
Raw lakehouse loads older than 13 months now expire; the history migrated from the Hadoop cluster sits in curated tables under its classes, and the cluster's unread data was deleted by its own retirement project (assumed, see assumptions). Deletion also serves the storage goal of a third less over two years; its saving is measured at the end of year two.

---

<!-- layout: section -->
# Two mistakes
And the rules they left behind

---

<!-- layout: cards -->
Kicker: What went wrong
# A notice before the holidays, and a run on closing weekend

## July 2028
- Notice the week before holidays
- Most owners did not answer
- Programme paused two weeks later

## October 2028
- Large run on closing weekend
- Reconciliation table emptied
- Restored from backup within hours

## Rules now
- Eight weeks' notice, never July or August
- Owner signs every first run
- No large run in a close period

Source: [@ret-handbook-16-6]

Note:
The July notice comes from handbook 15.6; the rule of no notices in July or August is assumed (see assumptions). The table came back from the run's lakehouse snapshot; files come back from the recycle bin; backups are the last resort. In the first sweep, 31 owners asked for files back from the recycle period. All were restored. Deletion is trusted when it is consistent, reported and reversible for a short time.

---

<!-- layout: comparison -->
Kicker: What still outlives its period
# Fewer deleted accounts survive in copies each quarter

| Quarterly test | Sample accounts found in some copy |
| :--- | :--- |
| September 2028 | 43 of 50 |
| December 2028 | 19 of 50 |
| March 2029 | 7 of 50 {.highlight} |

Source: [@ret-assumptions]

Note:
The survivors sit in marketing extracts, test environments and report caches. The test is our only evidence that a promise to delete is true. Backups are not edited: central ones expire within 35 days, vault copies within a year. The deletion reports and test results are among the evidence the authority may ask for in the inspection announced on 8 January (submission 5 February, visit 5-6 March); its closing letter has not arrived yet.

---

<!-- layout: content -->
Kicker: Decisions
# Two decisions for the forum today

- Require every extract and test copy to be registered with a class by 29 June
- Split the three unmapped data sets by purpose by 29 June; March slipped

Source: [@ret-assumptions]

Note:
Unregistered copies are the largest remaining risk of keeping what we promised to delete. Registration costs owners about an hour per copy; the platform removes untracked ones after notice.
