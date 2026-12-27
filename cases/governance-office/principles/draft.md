---
title: "Data Policy Principles and Standards: Quillmere Retail Group"
subtitle: "Six principles, eight standards and the rule for exceptions"
doc_type: principles
scope: "Quillmere Retail Group and its acquired chain: all data the group creates, buys or holds, in any system, store or supplier"
owner: "Executive committee (policy owner); maintained by the chief data officer"
language: en
date: "2027-11-15"
diagram_style: classic
data:
  principles: "data/principles.yaml"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Chief data officer (maintains the document for the executive committee, which owns the policy)"
  reviewers:
    - "Data governance forum"
    - "Head of legal"
    - "Head of internal audit"
  approvers:
    - "Executive committee (policy, 14 June 2027)"
    - "Data governance forum (standards)"
  history:
    - version: "1.0.0"
      date: "2027-08-30"
      author: "Chief data officer"
      changes: "Policy of three pages approved on 14 June; eight standards with 76 numbered requirements published; exception process live, low-risk exceptions decided by owners"
    - version: "1.1.0"
      date: "2027-11-15"
      author: "Chief data officer"
      changes: "Protection standard: 18-month transition for existing systems; exception levels made to depend on the class of data first, with Restricted data under a compensating control at medium risk; a fourth level, above risk appetite, decided by the executive committee; use of the principles in design reviews"
---

# Purpose and Scope {#sec-purpose}

In March 2027 we had 46 pages of data rules in five documents, with 208 statements. Thirty-seven said the same thing twice and twelve contradicted each other [@gov-handbook-4-6]. Nobody followed them, and nobody could have.

This document replaces all five. It states the six principles of the data policy that the executive committee approved on 14 June 2027 [@gov-assumptions], and the eight standards that turn them into requirements an auditor can test. A principle guides a decision where no rule exists. A requirement says what must be true, who makes it true and who checks it [@gov-handbook-4-2]. The executive committee owns the policy; the chief data officer maintains this document for it.

The policy set took less than four months, from 6 May to 30 August 2027 [@gov-assumptions].

The policy applies to all data the group creates, buys or holds, in every country and in the acquired chain. It does not repeat the law or external standards; it points to them [@gov-handbook-4-3].

<!-- standards -->

# Principles {#sec-principles}

The principles below are generated from the data file that also feeds the catalog's help page, so both quote the same words. Each one passed a test: it must change at least one decision we would otherwise take differently [@gov-handbook-1-4]. In the first quarter after the policy was approved, design reviews cited the principles 41 times; the most frequent was "one accountable owner", and four new data sets were held back until an owner signed [@gov-handbook-1-4].

<!-- principles -->

# Standards and Guidelines {#sec-standards}

```diagram
type: pyramid
id: fig-hierarchy
title: "From one policy to 76 requirements"
alt: "Four levels from top to base. One data policy of three pages. Six principles. Eight standards with 76 numbered requirements. Guidelines and procedures, which explain and are not mandatory."
items:
  - {label: "Policy", text: "Three pages, executive committee"}
  - {label: "Six principles", text: "Guide decisions without a rule"}
  - {label: "Eight standards", text: "76 numbered, testable requirements"}
  - {label: "Guidelines", text: "Explain how; not mandatory"}
```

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

: The eight standards [@gov-handbook-4-6] {#tbl-standards}

Working groups wrote the standards in ten weeks. Every requirement has a number, a role that meets it and a role that checks it, for example: *DS-CLS-07. The data owner assigns a class to each data set before it is published. The catalog blocks publication without a class. Checked by: the data office, monthly* [@gov-handbook-4-2] [@gov-assumptions].

The classification standard unified the three earlier schemes into four classes: Public, Internal, Confidential and Restricted [@gov-handbook-4-6]. The retention standard adopted the format of a retention schedule and keeps the dated interim rule of the roadmap until the schedule exists: existing periods stay, and no new store keeps data indefinitely [@gov-handbook-1-6].

**Automated controls.** 41 of the 76 requirements are to be checked by code within the first year, mostly in the lakehouse's publication workflow and in storage scans [@gov-handbook-4-6]. The rest need judgement, such as whether a purpose is legitimate, and stay with people.

# Exceptions and Waivers Process {#sec-exceptions}

*Changed in version 1.1.0.*

Version 1.0.0 of the protection standard required customer-managed keys for all Restricted data from the first day. Forty-two legacy systems could not comply. The exceptions arrived in bulk, and the forum spent two meetings on them [@gov-handbook-4-6] [@gov-assumptions]. The standard now applies at once to new systems and gives existing systems 18 months, until 15 May 2029 [@gov-assumptions]. An existing system with a compensating control in place is a medium-risk exception, which its owner decides, so these cases no longer reach the forum [@gov-assumptions].

| Level | When | Decided by | Within | Lasts at most |
| :--- | :--- | :--- | :--- | :--- |
| Low | Internal data, with a compensating control in place | Data owner | Five working days | Twelve months |
| Medium | Confidential data; Internal data without a compensating control; Restricted data with a compensating control in place, such as a legacy system in transition | Data owner, advised by security or privacy; for Restricted data or a requirement of the protection standard, with the agreement of the chief information security officer and the data protection officer's opinion | Ten working days | Twelve months |
| High | Restricted data without a compensating control | Data governance forum, with the data protection officer's recorded opinion; executive committee informed | Next meeting | Six months |
| Above risk appetite | Any exception that puts the risk above the group's risk appetite | Executive committee, on the forum's proposal | Next meeting | Six months |

: Exception levels [@gov-handbook-4-5] [@gov-assumptions] {#tbl-exceptions}

A requirement that implements a legal obligation allows no exception at any level; only the way it is met can be varied, and that variation follows the levels above [@gov-assumptions]. Risk is rated with the group's risk method [@gov-handbook-4-5].

Every exception names the requirement, the compensating measure, the owner and an end date. The data office reports exceptions per requirement each quarter. **Many exceptions to one requirement mean that the requirement or the platform must change** [@gov-handbook-4-5].

# Governance and Review {#sec-governance}

The executive committee owns the policy and reviews it every two years. The forum owns the standards and reviews each one yearly, or earlier when its exceptions pile up. New rules run in warning mode for one month before they block [@gov-handbook-4-4] [@gov-assumptions].
