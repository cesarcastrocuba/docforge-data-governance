# Data Policy Principles and Standards: Quillmere Retail Group

*Six principles, eight standards and the rule for exceptions*

2027-11-15
<a id="sec-purpose"></a>

# Purpose and Scope

In March 2027 we had 46 pages of data rules in five documents, with 208 statements. Thirty-seven said the same thing twice and twelve contradicted each other [1]. Nobody followed them, and nobody could have.

This document replaces all five. It states the six principles of the data policy that the executive committee approved on 14 June 2027 [2], and the eight standards that turn them into requirements an auditor can test. A principle guides a decision where no rule exists. A requirement says what must be true, who makes it true and who checks it [3]. The executive committee owns the policy; the chief data officer maintains this document for it.

The policy set took less than four months, from 6 May to 30 August 2027 [2].

The policy applies to all data the group creates, buys or holds, in every country and in the acquired chain. It does not repeat the law or external standards; it points to them [4].

This document follows [TOGAF Standard, 10th Edition, architecture principles](https://www.opengroup.org/togaf). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-principles"></a>

# Principles

The principles below are generated from the data file that also feeds the catalog's help page, so both quote the same words. Each one passed a test: it must change at least one decision we would otherwise take differently [5]. In the first quarter after the policy was approved, design reviews cited the principles 41 times; the most frequent was "one accountable owner", and four new data sets were held back until an owner signed [5].

## DP-01 · One accountable owner

**Domain:** Data

### Statement

Every critical data set has exactly one named owner from the business, who can change the process that creates the data.

### Rationale

In March 2027 nobody owned any data set, and the definition of an active loyalty member had been disputed for a long time. A threshold without an owner is not enforced.

### Implications

No data set is published on the platform without an owner in the catalog. Shared data sets are resolved by the tie-breaking rule of the operating model, never by joint ownership. Owners spend about four hours a month on the role.

### Status

Approved

## DP-02 · Fit for purpose

**Domain:** Data

### Statement

Quality is defined for each use, agreed between the owner and the main consumers, measured and published with the data.

### Rationale

Product dimensions that were good enough for the web shop caused returns in delivery. Perfect data is too expensive, and good data is undefined.

### Implications

Every critical data set has published thresholds. A use that needs more than the threshold asks the owner, who decides whether to invest. Quality reports show measured values, not traffic lights alone.

### Status

Approved

## DP-03 · Minimize and end with purpose

**Domain:** Data

### Statement

We collect data only for a stated purpose and delete or anonymize it when the purpose ends.

### Rationale

We could not tell a data protection authority how long we keep order histories. Every record that does not exist cannot be breached, requested or migrated, and it costs nothing to store.

### Implications

Every data set has a purpose and a retention period. Until the retention schedule exists, the interim rule keeps existing periods and bars new indefinite stores. A new purpose for existing data is reviewed before use. Some analyses of old data become impossible.

### Status

Approved

## DP-04 · Protect by classification

**Domain:** Data

### Statement

Controls follow the class of the data, not the system it sits in. One scheme of four classes applies everywhere.

### Rationale

Security, privacy and records management used three different schemes. The same file was Confidential for one and unclassified for the other two.

### Implications

Public, Internal, Confidential and Restricted, with one handling rule per class for storage, sharing, encryption and deletion. Systems that cannot meet the rules of their class get a dated exception or leave.

### Status

Approved

## DP-05 · Automate the checks

**Domain:** Data

### Statement

A rule that software can check is checked by software, continuously, and the check produces the evidence.

### Rationale

Evidence for the last audit was assembled by hand in three weeks. Rules checked once a year are broken for most of the year.

### Implications

Every requirement in a standard is written with a test in mind. New rules run in warning mode before they block. Rules that need judgement stay with people and say so.

### Status

Approved

## DP-06 · Transparent and traceable

**Domain:** Data

### Statement

Anyone who uses data can see what it means, how good it is, where it came from and who owns it.

### Rationale

Two loyalty figures reached the board because nobody could see which definition each report used.

### Implications

Glossary entries, quality measures, lineage and owners are published in the catalog. A report shown to the board names the definition and the data set it uses.

### Status

Approved

<a id="sec-standards"></a>

# Standards and Guidelines

<a id="fig-hierarchy"></a>

![Four levels from top to base. One data policy of three pages. Six principles. Eight standards with 76 numbered requirements. Guidelines and procedures, which explain and are not mandatory.](draft_files/diagram-1.svg)

Figure 1. Pyramid diagram: From one policy to 76 requirements

<a id="tbl-standards"></a>**Table 1.** The eight standards [1]

| Standard | Requirements | Automated controls planned for the first year | Owner |
| :--- | ---: | ---: | :--- |
| Classification and handling | 14 | 6 | Data office |
| Quality | 9 | 4 | Data office |
| Metadata and catalog | 8 | 7 | Data office |
| Retention and deletion | 9 | 6 | Records management |
| Access and sharing | 12 | 5 | Security |
| Protection and encryption | 11 | 7 | Security |
| Backup and recovery | 7 | 4 | IT operations |
| Data for AI | 6 | 2 | Data office with AI governance |
| **Total** | **76** | **41** | |

Working groups wrote the standards in ten weeks. Every requirement has a number, a role that meets it and a role that checks it, for example: *DS-CLS-07. The data owner assigns a class to each data set before it is published. The catalog blocks publication without a class. Checked by: the data office, monthly* [3] [2].

The classification standard unified the three earlier schemes into four classes: Public, Internal, Confidential and Restricted [1]. The retention standard adopted the format of a retention schedule and keeps the dated interim rule of the roadmap until the schedule exists: existing periods stay, and no new store keeps data indefinitely [6].

**Automated controls.** 41 of the 76 requirements are to be checked by code within the first year, mostly in the lakehouse's publication workflow and in storage scans [1]. The rest need judgement, such as whether a purpose is legitimate, and stay with people.

<a id="sec-exceptions"></a>

# Exceptions and Waivers Process

*Changed in version 1.1.0.*

Version 1.0.0 of the protection standard required customer-managed keys for all Restricted data from the first day. Forty-two legacy systems could not comply. The exceptions arrived in bulk, and the forum spent two meetings on them [1] [2]. The standard now applies at once to new systems and gives existing systems 18 months, until 15 May 2029 [2]. An existing system with a compensating control in place is a medium-risk exception, which its owner decides, so these cases no longer reach the forum [2].

<a id="tbl-exceptions"></a>**Table 2.** Exception levels [7] [2]

| Level | When | Decided by | Within | Lasts at most |
| :--- | :--- | :--- | :--- | :--- |
| Low | Internal data, with a compensating control in place | Data owner | Five working days | Twelve months |
| Medium | Confidential data; Internal data without a compensating control; Restricted data with a compensating control in place, such as a legacy system in transition | Data owner, advised by security or privacy; for Restricted data or a requirement of the protection standard, with the agreement of the chief information security officer and the data protection officer's opinion | Ten working days | Twelve months |
| High | Restricted data without a compensating control | Data governance forum, with the data protection officer's recorded opinion; executive committee informed | Next meeting | Six months |
| Above risk appetite | Any exception that puts the risk above the group's risk appetite | Executive committee, on the forum's proposal | Next meeting | Six months |

A requirement that implements a legal obligation allows no exception at any level; only the way it is met can be varied, and that variation follows the levels above [2]. Risk is rated with the group's risk method [7].

Every exception names the requirement, the compensating measure, the owner and an end date. The data office reports exceptions per requirement each quarter. **Many exceptions to one requirement mean that the requirement or the platform must change** [7].

<a id="sec-governance"></a>

# Governance and Review

The executive committee owns the policy and reviews it every two years. The forum owns the standards and reviews each one yearly, or earlier when its exceptions pile up. New rules run in warning mode for one month before they block [8] [2].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 4.6: Worked Example — The First Data Policy Set*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch04-policies-standards-and-controls.qmd
2. DocForge data governance examples (2026). *Sixty owners and one policy set: illustrative assumptions (cases/governance-office/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 4.2: Writing Enforceable Data Policies*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch04-policies-standards-and-controls.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 4.3: Standards and Guidelines*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch04-policies-standards-and-controls.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 1.4: Principles of Data Governance*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch01-data-governance-foundations.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 1.6: Worked Example — Scoping Governance for the Retailer*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch01-data-governance-foundations.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 4.5: Exceptions and Waivers*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch04-policies-standards-and-controls.qmd
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 4.4: Policy as Code*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch04-policies-standards-and-controls.qmd
