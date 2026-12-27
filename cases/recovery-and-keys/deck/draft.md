---
title: "We can recover what we tested, and the scope must follow the risk"
subtitle: "Data recovery readiness, fourth quarter 2028"
author: "Chief data officer and chief information security officer"
doc_type: "presentation"
language: "en"
template: "modern"
date: "2028-11-27"
topic: "Data recovery"
variants: [full, condensed]
---

<!-- layout: title -->
Kicker: Risk committee · 27 November 2028
# We can recover what we tested, and the scope must follow the risk
Data recovery readiness, fourth quarter 2028

Note:
In January you asked which data we could recover, how fast and how we know. In June we answered for 40 data sets. In September the next incident landed outside them. Today: what held, what did not, and one decision.

---

<!-- layout: content -->
Kicker: Since June
# Forty data sets have objectives their owners chose and tests that passed

```diagram
type: stats
id: fig-deck-ready
title: "Readiness in November 2028"
alt: "Key figures. 40 data sets with objectives, 6 in tier 1, 12 in tier 2, 31 of 40 passed the first restore round, 40 of 40 after the second, 22 hours for the minimum viable company from the vault."
items:
  - {value: "40", label: Data sets with objectives}
  - {value: "6", label: Tier 1}
  - {value: "12", label: Tier 2}
  - {value: "31 / 40", label: First round}
  - {value: "40 / 40", label: Second round}
  - {value: "22 h", label: Minimum viable company}
```

Source: [@rec-handbook-17-6]

Note:
The 22 hours come from the vault's second exercise in November 2026, within today's 24-hour objective for tier 1; the next full exercise is planned. Nine data sets failed the first round, for keys, dependencies, snapshot expiry or a missing procedure. People who had not built the systems found them.

---

<!-- layout: comparison -->
Kicker: Keys
# Every Restricted store but three now uses keys we own and have escrowed

| Measure | January 2028 | October 2028 |
| :--- | :--- | :--- |
| Instances not encrypted at rest | 9 | 0 |
| Restricted instances on customer-managed keys | 23 of 64 | 61 of 64 {.highlight} |
| Internal connections without TLS | 23 | 0 |
| Keys without an owner | 30 % | 0 |
| Answer to the regulator's questionnaire | Six weeks | Two days |

Source: [@rec-handbook-12-6]

Note:
The three remaining are the payroll package, awaiting replacement, and the warehouse system's object database. Both are isolated and watched, with an end date in May 2029.

---

<!-- layout: section -->
# What happened in September
The incident landed where the scope was not

---

<!-- layout: content -->
Kicker: Monday 18 September 2028
# The acquired chain's file servers took 31 hours to restore

```diagram
type: incident-timeline
id: fig-deck-ransomware
title: "Ransomware at the acquired chain's file servers"
alt: "Timeline. Monday 18 September: file servers encrypted. Same day: snapshots found intact. Restore planned for about six hours. Restore took about 31 hours because of millions of small files. November: file servers added to the vault scope and a file restore test added to tier 2."
events:
  - {id: enc, time: "18 Sep", label: "File servers encrypted"}
  - {id: snap, time: "18 Sep", label: "Snapshots intact", kind: action}
  - {id: plan, time: "Plan", label: "About 6 hours"}
  - {id: actual, time: "Actual", label: "About 31 hours", kind: milestone}
  - {id: scope, time: "Nov", label: "In the vault scope", kind: action}
```

Source: [@rec-handbook-17-6]

Note:
The servers were outside the vault scope and outside the 40 data sets. Their snapshots survived, so at most a day of changes was at risk. Nobody had ever tested restoring millions of small files; the throughput plan counted bytes, not files.

---

<!-- layout: cards -->
Kicker: An incident and a near miss
# What changed after September and October

## File servers
- Added to the vault scope
- File restore test in tier 2
- Board report line for data outside the vault

## Keys
- Clean-up job scheduled 11 keys for deletion
- Two protected backups under retention
- Caught on day two of seven

## Rules now
- Every key tagged with its data set
- Owner approves any key deletion
- Scope reviewed when a dependency appears

Source: [@rec-handbook-12-6]

Note:
The key service waits seven days before it deletes a key. A monitoring rule added with the standard caught the job on the second day. Without the wait, two backup generations would have become unreadable.

---

<!-- layout: content -->
Kicker: Decision
# One decision for the committee today

- Endorse the risk that named owners accepted for the data still outside the vault, listed on the report's last line

Source: [@rec-assumptions]

Note:
Scope gaps are where the next incident lands. We will not put everything in the vault; we will make each gap visible and owned, and review the list every quarter.
