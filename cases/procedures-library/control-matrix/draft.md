---
title: "Control Matrix: The 52 Controls of the Register of Data Obligations"
subtitle: "State on 2 February 2029, submitted to the data protection authority with the inspection documents"
doc_type: "control-matrix"
scope: "Data obligations of Quillmere Retail Group in nine countries: about 150 obligations from 24 laws and rules, grouped in 11 duty types and met by 52 controls"
framework: "other"
version: "1.2.0"
status: "Approved"
owner: "Head of the governance office"
review_date: "2029-05-04"
language: "en"
date: "2029-02-02"
diagram_style: classic
data:
  controls: "data/controls.csv"
document_control:
  version: "1.2.0"
  status: "Approved"
  owner: "Head of the governance office"
  reviewers:
    - "Data protection officer"
    - "Chief information security officer"
    - "Head of legal"
    - "Head of internal audit"
  approvers:
    - "Data governance forum"
  history:
    - version: "1.0.0"
      date: "2028-04-10"
      author: "Head of the governance office"
      changes: "First matrix with the register of obligations; twelve obligations without a control, four controls planned for them"
    - version: "1.1.0"
      date: "2028-11-27"
      author: "Head of the governance office"
      changes: "Results of the internal audit of the 52 controls; access review control rewritten after three reviews by delegates"
    - version: "1.2.0"
      date: "2029-02-02"
      author: "Head of the governance office"
      changes: "Self-check for the inspection; records of processing and one processor contract lowered to partial; both, and the copies found by the deletion tests, disclosed with their correction dates"
---

# Scope and Context {#sec-scope_and_context}

Until 2028 our data duties were tracked in five lists: privacy, security, finance, AI governance and legal. Each was accurate in its own terms, and none was complete. An auditor's question about one data set, the customer data product, took two weeks to answer from all five [@lib-handbook-20-6].

The forum merged the lists into one register of obligations in the first quarter of 2028. About 150 data obligations from 24 laws and rules in nine countries remained. Most come from the GDPR and national privacy laws, then from tax and labour laws. NIS2, PCI DSS, the Data Act, the Digital Services Act and the AI Act supply the rest [@lib-handbook-20-6]. This matrix lists the 52 controls that meet them, with an owner, evidence and status for each.

<!-- standards -->

The format is that of a statement of applicability. The control set is our own, and the matrix is no statement of applicability for ISO/IEC 27001. The evidence index of the governance office starts from these 52 controls [@lib-handbook-21-3].

# Method {#sec-method}

**One rule for granularity.** An obligation is the smallest duty that one control can meet and one test can check. The rule ended two weeks of argument between a first mapping with one obligation per article of the GDPR and the privacy team's finer split [@lib-handbook-20-6].

**Duty types.** Each obligation is mapped to one of eleven duty types, and each type to the controls that meet it. Access duties from the GDPR, the Data Act and national laws, for example, share one request process [@lib-handbook-20-6].

| Duty type | Obligations | Controls | IDs |
| :--- | ---: | ---: | :--- |
| Retention and deletion | 34 | 7 | RD-01 to RD-07 |
| Protection and security | 27 | 9 | PS-01 to PS-09 |
| Records and accountability | 21 | 6 | RA-01 to RA-06 |
| Access, rectification and portability | 18 | 4 | AR-01 to AR-04 |
| Incident notification | 14 | 4 | IN-01 to IN-04 |
| International transfers | 7 | 3 | TR-01 to TR-03 |
| Sharing and processors | 9 | 5 | SH-01 to SH-05 |
| Consent and marketing | 6 | 4 | CO-01 to CO-04 |
| Transparency notices | 6 | 3 | NT-01 to NT-03 |
| AI duties | 5 | 5 | AI-01 to AI-05 |
| Employee data | 3 | 2 | EM-01, EM-02 |
| **Total** | **150** | **52** | |

: Obligations and controls by duty type [@lib-assumptions] {#tbl-duty-types}

The first five rows are those of the handbook. The split of the other 36 obligations among six types is ours [@lib-assumptions].

**Owners.** Each control is owned by the process owner who runs it: records of processing by the head of the governance office, requests by the head of customer service, transfers and processor contracts by the head of legal, notices and the breach log by the privacy operations lead of the privacy office. The data protection officer owns no control. Under Articles 38 and 39 of the GDPR the officer advises on the controls, monitors them, reviews this matrix and sits in the forum without a vote [@lib-assumptions].

**Status.** The owner proposes a status and internal audit opens the evidence. A control returns from implemented to partial when its evidence is older than its interval, or when a test finds a case that it does not cover.

| Status | Meaning |
| :--- | :--- |
| Implemented | It works for every case in scope, and someone other than the owner has seen the evidence |
| Partial | It works, and a test or a self-check found cases it does not yet cover |
| Planned | It has an owner and a date |
| Not implemented | It does not exist |

: What each status means [@lib-assumptions] {#tbl-status}

# Statement of Applicability {#sec-statement_of_applicability}

All 52 controls apply. On 2 February 2029, 48 are implemented and four are partial; none is planned [@lib-assumptions].

<!-- control-matrix -->

The NIST CSF column is empty on purpose: these controls serve data obligations, and the security controls keep their own mapping in the security management system.

# Exclusions {#sec-exclusions}

<!-- control-exclusions -->

Three groups of duties were examined and found not to apply, so they have no control. The legal team reviews them once a year with the register [@lib-handbook-20-2].

| Duty | Why it does not apply |
| :--- | :--- |
| Data Act duties of manufacturers of connected products | We sell no connected products of our own; we are a user of refrigeration equipment |
| Health data rules for providers of care | We provide no care; dietary preferences that may reveal health or religion are special category data under the GDPR and are kept only with explicit consent |
| Financial sector resilience rules | No company of the group is a financial entity; the payment provider is |

: Duties examined that do not apply [@lib-assumptions] {#tbl-not-applicable}

# Implementation Status {#sec-implementation_status}

@fig-status shows the duty types and their state. A type is partial when one of its controls is.

```diagram
type: coverage-matrix
id: fig-status
title: "Duty types and their controls, 2 February 2029"
alt: "Four columns. Retention and rights: retention and deletion is in place, access and rectification is partial because erasure does not yet reach every copy. Protection: protection and security is partial because three Restricted instances remain on provider-managed keys; incident notification and transfers are in place. Records and sharing: records and accountability is partial because three systems are missing from the records of processing; sharing and processors is partial because of one contract. Other duties: consent, notices, AI duties and employee data are in place."
legend: none
columns:
  - id: retention
    label: Retention and rights
    items:
      - {label: "Retention and deletion", coverage: full}
      - {label: "Access and rectification", coverage: partial}
  - id: protection
    label: Protection
    items:
      - {label: "Protection and security", coverage: partial}
      - {label: "Incident notification", coverage: full}
      - {label: "Transfers", coverage: full}
  - id: records
    label: Records and sharing
    items:
      - {label: "Records and accountability", coverage: partial}
      - {label: "Sharing and processors", coverage: partial}
  - id: other
    label: Other duties
    items:
      - {label: "Consent and marketing", coverage: full}
      - {label: "Transparency notices", coverage: full}
      - {label: "AI duties", coverage: full}
      - {label: "Employee data", coverage: full}
```

**The twelve that had no control.** The first matrix found twelve obligations with no control at all. Among them were the retention of trader data of the marketplace, the retention of logs of AI systems and a national rule on employee monitoring notices [@lib-handbook-20-6]. Four controls were created for them: RD-05, SH-05, NT-03 and AI-02. All twelve were closed by January 2029, within nine months. The last to close was SH-05, the review of marketplace terms, whose second revised clause took effect in January 2029 [@lib-assumptions].

**What internal audit found.** In the autumn of 2028, internal audit tested the design of all 52 controls and the operation of twelve. Three access reviews had been completed by delegates who did not know the users. The reviews were redone, and the description of PS-04 now requires the owner or a named deputy who manages the users [@lib-handbook-21-2].

**What the self-check found.** When the authority announced its inspection on 8 January 2029, internal audit ran a quick review of the four areas it named [@lib-handbook-21-6]. It found two gaps, which lowered RA-01 and SH-02 to partial:

- the records of processing were out of date for three systems introduced in 2028;
- one processor contract had no breach notification clause.

# Gaps and Treatment {#sec-gaps_and_treatment}

| Control | What is missing | Treatment | Due |
| :--- | :--- | :--- | :--- |
| RA-01 | Three systems of 2028 not in the records of processing | Entries written by the system owners, reviewed by the data protection officer | 2029-02-23 |
| SH-02 | One processor contract without a breach notification clause | Amendment sent on 24 January; signature expected | 2029-02-19 |
| AR-03 | Erasure does not yet reach every copy: 19 of 50 sample accounts survived in December | Extracts and test copies registered in the catalog with a class; untracked copies removed | 2029-06-29 |
| PS-03 | Three Restricted instances on provider-managed keys | Dated exceptions with compensating measures; payroll package replaced | 2029-05-15 |

: Gaps on 2 February 2029 [@lib-assumptions] {#tbl-gaps}

**Disclosure.** RA-01 and SH-02 are disclosed in the submission to the authority with their correction dates. AR-03 belongs to rights handling and retention, two of the named areas, so the submission also gives the results of the quarterly tests across copies, their trend from 43 to 19 of 50 and the treatment due on 29 June. Inspectors find known gaps anyway, and a gap that we name with its correction is a smaller finding than one they find [@lib-handbook-21-6].

PS-03 is outside the four areas the authority named. Like the other gaps, it stays in the register, the risk register and the quarterly report to the audit committee [@lib-handbook-21-1].

# Approval {#sec-approval}

Approved by the data governance forum on 2 February 2029 and submitted to the authority with the inspection documents on 5 February. The matrix is read again after the inspection and then every quarter with the register of obligations. Each new item of regulatory change is assessed against the duty types and the controls before it is closed [@lib-handbook-20-5].
