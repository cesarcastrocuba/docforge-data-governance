# We can recover what we tested, and the scope must follow the risk

*Data recovery readiness, fourth quarter 2028*

Chief data officer and chief information security officer · 2028-11-27
# We can recover what we tested, and the scope must follow the risk

<sub>RISK COMMITTEE · 27 NOVEMBER 2028</sub>

Data recovery readiness, fourth quarter 2028

<details>
<summary>Speaker notes</summary>

In January you asked which data we could recover, how fast and how we know. In June we answered for 40 data sets. In September the next incident landed outside them. Today: what held, what did not, and one decision.

</details>

<sub>SINCE JUNE</sub>

## Forty data sets have objectives their owners chose and tests that passed

<a id="fig-deck-ready"></a>

![Key figures. 40 data sets with objectives, 6 in tier 1, 31 of 40 passed the first restore round, 40 of 40 after the second, 6 of 6 tier 1 data sets passed the quarterly round of August to October, 22 hours for the minimum viable company in the vault exercise of November 2026.](draft_files/diagram-1.svg)

Figure 1. Key figures diagram: Readiness in November 2028

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 17.6: Worked Example — Recovery Objectives for Forty Data Sets*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch17-backup-recovery-and-continuity-policy.qmd

<details>
<summary>Speaker notes</summary>

The current evidence is the tier 1 quarterly tests of August to October: six of six passed (assumed). The 22 hours are older: they come from the vault's second exercise in November 2026, within the 24-hour objective for tier 1; the next full exercise is due in March 2029 and will be the first proof of the tiered scope, file servers included (assumed). The half-yearly tier 2 tests fall due from 23 November; the report lists any not run by its date as overdue. Nine data sets failed the first round, for keys, dependencies, snapshot expiry or a missing procedure. People who had not built the systems found them.

</details>

<sub>KEYS</sub>

## Every Restricted store but three now uses keys we own and have escrowed

| Measure | January 2028 | October 2028 |
|:--- |:--- |:--- |
| Instances not encrypted at rest | 9 | 0 |
| Restricted instances on customer-managed keys | 23 of 64 | 61 of 64 |
| Internal connections without TLS | 23 | 0 |
| Keys without an owner | 30 % | 0 |
| Answer to the regulator's questionnaire | Six weeks | Two days |

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 12.6: Worked Example — An Encryption Standard for All Stores*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch12-protection-and-encryption-policy.qmd

<details>
<summary>Speaker notes</summary>

The three remaining are the payroll package, awaiting replacement, and the warehouse system's object database. Both are isolated and watched, with an end date in May 2029.

</details>

## What happened in September

The incident landed where the scope was not

<sub>MONDAY 18 SEPTEMBER 2028</sub>

## The acquired chain's file servers took 31 hours to restore

<a id="fig-deck-ransomware"></a>

![Timeline. Monday 18 September: file servers encrypted. Same day: snapshots found intact. Restore planned for about six hours. Restore took about 31 hours because of millions of small files. November: the forum proposed and the audit committee approved adding the file servers to the vault scope; a file restore test was added to tier 2.](draft_files/diagram-2.svg)

Figure 2. Incident timeline diagram: Ransomware at the acquired chain's file servers

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 17.6: Worked Example — Recovery Objectives for Forty Data Sets*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch17-backup-recovery-and-continuity-policy.qmd

<details>
<summary>Speaker notes</summary>

The servers were outside the vault scope and outside the 40 data sets. Their snapshots survived; with their 24-hour recovery point (assumed), at most a day of changes was at risk. Nobody had ever tested restoring millions of small files. The throughput plan of about six hours (assumed) counted bytes, not files. The forum proposed the vault extension and the audit committee approved it. Privacy and legal owned the assessment of whether the outage was a personal data breach to notify under GDPR Article 33, with the facts of the servers' owner, the chain's managing director, and the data protection officer advising (assumed).

</details>

<sub>AN INCIDENT AND A NEAR MISS</sub>

## What changed after September and October

### File servers

- In the vault scope: forum proposed, audit committee approved
- File restore test in tier 2
- Board report line for data outside the vault

### Keys

- Clean-up job scheduled 11 keys for deletion
- Two protected backups under retention
- Caught on day two of seven

### Rules now

- Every key tagged with its data set
- Owner approves any key deletion
- Scope reviewed when a dependency appears

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 12.6: Worked Example — An Encryption Standard for All Stores*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch12-protection-and-encryption-policy.qmd

<details>
<summary>Speaker notes</summary>

The key service waits seven days before it deletes a key. A monitoring rule added with the standard caught the job on the second day. Without the wait, backups still under retention would have become unreadable.

</details>

<sub>DECISION</sub>

## One decision for the committee today

- Endorse the risk that named owners accepted for the data still outside the vault, listed on the report's last line

Source: DocForge data governance examples (2026). *Which data can we recover, and with which keys?: illustrative assumptions (cases/recovery-and-keys/assumptions.yaml)*.

<details>
<summary>Speaker notes</summary>

Scope gaps are where the next incident lands. We will not put everything in the vault; we will make each gap visible and owned, and review the list every quarter.

</details>
