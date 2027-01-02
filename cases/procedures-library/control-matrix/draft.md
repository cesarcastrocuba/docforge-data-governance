# Control Matrix: The 52 Controls of the Register of Data Obligations

*State on 2 February 2029, to be submitted to the data protection authority with the inspection documents*

2029-02-02
<a id="sec-scope_and_context"></a>

# Scope and Context

Until 2028 our data duties were tracked in five lists: privacy, security, finance, AI governance and legal. Each was accurate in its own terms, and none was complete. An auditor's question about one data set, the customer data product, took two weeks to answer from all five [1].

The forum merged the lists into one register of obligations in the first quarter of 2028. About 150 data obligations from 24 laws and rules in nine countries remained. Most come from the GDPR and national privacy laws, then from tax and labour laws. NIS2, PCI DSS, the Data Act, the Digital Services Act and the AI Act supply the rest [1]. This matrix lists the 52 controls that meet them, with an owner, evidence and status for each.

This document follows [ISO/IEC 27001:2022 (clause 6.1.3 and Annex A)](https://www.iso.org/standard/27001) and [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework). It is aligned with their structure and vocabulary; it is not a certification of conformance.

The format is that of a statement of applicability. The control set is our own, and the matrix is no statement of applicability for ISO/IEC 27001. The evidence index of the governance office starts from these 52 controls [2].

<a id="sec-method"></a>

# Method

**One rule for granularity.** An obligation is the smallest duty that one control can meet and one test can check. The rule ended two weeks of argument between a first mapping with one obligation per article of the GDPR and the privacy team's finer split [1].

**Duty types.** Each obligation is mapped to one of eleven duty types, and each type to the controls that meet it. Access duties from the GDPR, the Data Act and national laws, for example, share one request process [1].

<a id="tbl-duty-types"></a>**Table 1.** Obligations and controls by duty type [3]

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

The first five rows are those of the handbook. The split of the other 36 obligations among six types is ours [3].

**Owners.** Each control is owned by the process owner who runs it: records of processing by the head of the governance office, requests by the head of customer service, transfers and processor contracts by the head of legal, the processor register by the head of procurement, customer notices and the breach log by the privacy operations lead of the privacy office, and employee notices by the head of human resources. The data protection officer owns no control. Under Articles 38 and 39 of the GDPR the officer advises on the controls, monitors them, reviews this matrix and sits in the forum without a vote [3].

**Status.** The owner proposes a status and internal audit opens the evidence. A control returns from implemented to partial when its evidence is older than its interval, or when a test finds a case that it does not cover.

<a id="tbl-status"></a>**Table 2.** What each status means [3]

| Status | Meaning |
| :--- | :--- |
| Implemented | It works for every case in scope, and someone other than the owner has seen the evidence |
| Partial | It works, and a test or a self-check found cases it does not yet cover |
| Planned | It has an owner and a date |
| Not implemented | It does not exist |

<a id="sec-statement_of_applicability"></a>

# Statement of Applicability

All 52 controls apply. On 2 February 2029, 48 are implemented and four are partial; none is planned [3].

<a id="tbl-control-matrix"></a>**Table 3.** Statement of Applicability

| ID | Control | Applicable | Implementation | Owner | NIST CSF 2.0 | Evidence |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| RD-01 | Retention schedule of 64 classes with a legal basis per class | Yes | Implemented | Records manager | — | Schedule approved by the forum on 30 June 2028 |
| RD-02 | Disposal runs by class in the lakehouse, databases and files | Yes | Implemented | Data platform team lead | — | Monthly deletion reports since October 2028 |
| RD-03 | Legal hold register checked before every disposal run | Yes | Implemented | Head of legal | — | Run logs show the check on every job; hold test of December 2028 |
| RD-04 | Quarterly deletion test across copies on 50 sample accounts | Yes | Partially implemented | Records manager | — | Tests of September and December 2028: 43, then 19 of 50 sample accounts past their retention found in a copy other than backups |
| RD-05 | Retention class for trader data of the marketplace | Yes | Implemented | Head of marketplace | — | Class added to the schedule in June 2028; first disposal run in October 2028 |
| RD-06 | Index entries of AI assistants deleted within 24 hours of source deletion | Yes | Implemented | AI platform team lead | — | Monthly deletion test since February 2028 |
| RD-07 | Raw zone of the lakehouse expires after 13 months | Yes | Implemented | Data platform team lead | — | Expiry rule active since September 2028 |
| PS-01 | Protection baseline per class for every store | Yes | Implemented | Chief information security officer | — | Posture scan, monthly |
| PS-02 | Encryption at rest for every store and TLS on every internal connection | Yes | Implemented | Chief information security officer | — | Encryption report of October 2028: 0 stores and 0 connections without |
| PS-03 | Customer-managed keys for Restricted data, owned and escrowed | Yes | Partially implemented | Central data platform team lead | — | 61 of 64 instances; three under dated exceptions: two instances of the payroll package and the object database of the warehouse management system |
| PS-04 | Quarterly access review of Restricted and Confidential data by owners | Yes | Implemented | Data owners | — | Reviews of December 2028; three reviews by delegates redone after the internal audit |
| PS-05 | Monthly posture scan of file shares and shared drives | Yes | Implemented | Head of infrastructure | — | Scan reports since January 2028 |
| PS-06 | Monthly permission review of the 14 drives and alert on groups for all staff | Yes | Implemented | Head of store operations | — | Reviews since April 2028; alert tested in May 2028 |
| PS-07 | Masking of personal data outside production | Yes | Implemented | Data platform team lead | — | Masking report per environment, quarterly |
| PS-08 | Card data confined to the payment zone | Yes | Implemented | Head of payments | — | Assessment report of September 2028 |
| PS-09 | Backup and recovery tiers for 40 data sets, tested by staff who did not build them | Yes | Implemented | Head of infrastructure | — | Second restore round of July 2028: all pass |
| RA-01 | Records of processing kept in the catalog and reviewed when a system changes | Yes | Partially implemented | Head of the governance office | — | 112 activities; three systems of 2028 not yet reviewed |
| RA-02 | Data catalog with owner, class and retention for every critical data set | Yes | Implemented | Head of the governance office | — | 60 of 60 critical data sets owned |
| RA-03 | Data policy and eight standards, reviewed every year | Yes | Implemented | Chief data officer | — | Policy set reviewed in June 2028 |
| RA-04 | Data protection impact assessment for new processing that needs one | Yes | Implemented | Privacy operations lead | — | Screening log; 31 full assessments |
| RA-05 | Register of obligations with watch owners and a monthly change summary | Yes | Implemented | Head of the governance office | — | Register 1.1; monthly summaries since April 2028 |
| RA-06 | Data risk register with the top ten reported to the audit committee | Yes | Implemented | Head of the governance office | — | Quarterly report of January 2029 |
| AR-01 | One request process for access, rectification, erasure and portability | Yes | Implemented | Head of customer service | — | Request log; median 9 days in the second half of 2028 |
| AR-02 | Data map of the 43 systems that hold customer data | Yes | Implemented | Head of customer service | — | 37 of 43 systems answer requests automatically |
| AR-03 | Erasure requests carried out across every data set that holds customer data | Yes | Implemented | Data platform team lead | — | Deletion orchestrator live since 2 May 2028 across 23 data sets; mean time to erase 4 days (19 before); index entries by RD-06; backups expire after 35 days |
| AR-04 | Identity check for requests | Yes | Implemented | Head of customer service | — | Procedure of October 2027 |
| IN-01 | One incident process with a legal clock sheet for each law and deadline | Yes | Implemented | Chief information security officer | — | Exercise of 2028: early warning in 19 hours, GDPR notice in 60 |
| IN-02 | Breach log with a decision for every breach | Yes | Implemented | Privacy operations lead | — | 41 breaches in 2028, each with a decision |
| IN-03 | Scoping of a breach with lineage and the posture scans | Yes | Implemented | Chief data officer | — | Exercise of 2028: scoping in four hours, after 14 in 2027 |
| IN-04 | Notification of people affected when the risk is high | Yes | Implemented | Chief information security officer | — | One notification in 2028 |
| TR-01 | Register of transfers outside the European Economic Area with their mechanism | Yes | Implemented | Head of legal | — | Transfer register, reviewed in September 2028 |
| TR-02 | Transfer impact assessment for each transfer that needs one | Yes | Implemented | Head of legal | — | Assessments for nine transfers |
| TR-03 | Data location rule per class, checked in the posture scan | Yes | Implemented | Chief data officer | — | Posture scan rule since March 2028 |
| SH-01 | Processor register with contract, location and sub-processors | Yes | Implemented | Head of procurement | — | Processor register; 176 processors |
| SH-02 | Processor contracts with the required terms, including breach notification | Yes | Partially implemented | Head of legal | — | One contract without a breach clause found in January 2029 |
| SH-03 | Sharing agreement and approval for every data set shared with a partner | Yes | Implemented | Data owners | — | Sharing register; supplier analysis through aggregates and a clean room |
| SH-04 | Data access for users of connected equipment | Yes | Implemented | Head of facilities | — | Access requests to two equipment makers answered |
| SH-05 | Marketplace terms checked for unfair data terms on smaller sellers | Yes | Implemented | Head of legal | — | Two clauses revised in 2028 |
| CO-01 | Consent records for marketing, by channel | Yes | Implemented | Head of marketing | — | Consent store; audit of November 2028 |
| CO-02 | Withdrawal of consent effective in all channels within 48 hours | Yes | Implemented | Head of marketing | — | Monthly test |
| CO-03 | Age of digital consent per country in the loyalty sign-up | Yes | Implemented | Head of loyalty | — | Sign-up check per country |
| CO-04 | Cookie consent on web and app, logged | Yes | Implemented | Head of digital | — | Consent log; scan of the web shop, quarterly |
| NT-01 | Privacy notices for customers, current in nine countries | Yes | Implemented | Privacy operations lead | — | Notice review of September 2028 |
| NT-02 | Privacy notice for employees, including monitoring and AI tools | Yes | Implemented | Head of human resources | — | Notice of July 2028 |
| NT-03 | Employee monitoring notice under the national rule of one country | Yes | Implemented | Head of human resources | — | Notice issued in August 2028 |
| AI-01 | AI use rules per data class applied in every AI approval | Yes | Implemented | Chief data officer | — | Gate records of the AI governance board |
| AI-02 | Logs of high-risk AI systems kept for at least six months | Yes | Implemented | AI platform team lead | — | Retention class for AI logs added in July 2028 |
| AI-03 | Collection record and readiness gate before a collection is indexed | Yes | Implemented | Stewards of the indexed collections | — | Collection record of the procedures library |
| AI-04 | Prompts and answers kept 30 days; de-identified samples one year | Yes | Implemented | AI platform team lead | — | Configuration check of May 2028 |
| AI-05 | Register of data sets used to train or tune each model and version | Yes | Implemented | AI platform team lead | — | Register entries for the models in use |
| EM-01 | Rules for employee data in analytics, with the works councils | Yes | Implemented | Head of human resources | — | Agreement with the works councils of 2028, extended in May 2028 to the logs of the store assistant |
| EM-02 | Access to personnel files, including sick leave and occupational health records, limited and logged | Yes | Implemented | Head of human resources | — | Access log review, quarterly |

The NIST CSF column is empty on purpose: these controls serve data obligations, and the security controls keep their own mapping in the security management system.

<a id="sec-exclusions"></a>

# Exclusions

_No control is excluded._

Three groups of sector duties were checked against what the group does, not against the label "retailer": a sector rule follows an activity. The parts that our activities trigger are mapped to controls; the rest were found not to apply and have no control. The legal team repeats the activity check once a year with the register [4] [3].

<a id="tbl-not-applicable"></a>**Table 4.** Sector duties checked against our activities [3]

| Duty | Activity check and result |
| :--- | :--- |
| Data Act duties of manufacturers of connected products | No connected product is sold under our own brands; we are a user of refrigeration equipment, covered by SH-04. Not applicable |
| Health data rules for providers of care and for health records | We keep no patient or prescription records and run no optician service. Pharmacy counters in 24 stores sell over-the-counter medicines: their sales lines linked to loyalty accounts are special category data, classified Restricted and kept out of personalization (PS-01, AI-01). Sick leave and occupational health records are covered by EM-02. Rules for care providers not applicable |
| Financial sector and anti-money laundering rules | No company of the group is a financial entity, and we offer no credit of our own; instalments at checkout are provided by the payment provider under its licence. Gift cards are redeemable only in our stores and web shop; legal assessed them under the limited network exclusion of Article 3(k) of Directive (EU) 2015/2366, so we issue no electronic money and the duties of Regulation (EU) 2024/1624 do not apply. Gift card balances are finance records under RD-01. Reassessed if a partner accepts our cards |

<a id="sec-implementation_status"></a>

# Implementation Status

[Figure 1](#fig-status) shows the duty types and their state. A type is partial when one of its controls is.

<a id="fig-status"></a>

![Four columns. Retention and rights: retention and deletion is partial because sample accounts past their retention still survive in some copies; access and rectification is in place. Protection: protection and security is partial because three Restricted instances remain on provider-managed keys under dated exceptions; incident notification and transfers are in place. Records and sharing: records and accountability is partial because three systems are missing from the records of processing; sharing and processors is partial because of one contract. Other duties: consent, notices, AI duties and employee data are in place.](draft_files/diagram-1.svg)

Figure 1. Coverage matrix diagram: Duty types and their controls, 2 February 2029

**The twelve that had no control.** The first matrix found twelve obligations with no control at all. Among them were the retention of trader data of the marketplace, the retention of logs of AI systems and a national rule on employee monitoring notices [1]. Four controls were created for them: RD-05, SH-05, NT-03 and AI-02. All twelve were closed by January 2029, within nine months. The last to close was SH-05, the review of marketplace terms, whose second revised clause took effect in January 2029 [3].

**What internal audit found.** In the autumn of 2028, internal audit tested the design of all 52 controls and the operation of twelve. Three access reviews had been completed by delegates who did not know the users. The reviews were redone, and the description of PS-04 now requires the owner or a named deputy who manages the users [5].

**What the self-check found.** When the authority announced its inspection on 8 January 2029, internal audit ran a quick review of the four areas it named [6]. It found two gaps, which lowered RA-01 and SH-02 to partial:

- the records of processing were out of date for three systems introduced in 2028;
- one processor contract had no breach notification clause.

<a id="sec-gaps_and_treatment"></a>

# Gaps and Treatment

<a id="tbl-gaps"></a>**Table 5.** Gaps on 2 February 2029 [3]

| Control | What is missing | Treatment | Due |
| :--- | :--- | :--- | :--- |
| RA-01 | Three systems of 2028 not in the records of processing | Entries written by the system owners, reviewed by the data protection officer | 2029-02-23 |
| SH-02 | One processor contract without a breach notification clause | Amendment sent on 24 January; signature expected | 2029-02-19 |
| RD-04 | Data past its retention survives in copies: 19 of 50 sample accounts in an extract, a test environment or an old export in December, after 43 in September | Extracts and test copies registered in the catalog with a class; untracked copies removed | 2029-06-29 |
| PS-03 | Three Restricted instances on provider-managed keys: two of the payroll package, one the object database of the warehouse management system | Dated exceptions with isolation, restricted administrators and monitoring. Payroll package replaced by 15 May; the object database cannot use external keys and has no replacement date, so its exception goes to the forum for renewal before it ends | 2029-05-15 |

**Disclosure.** RA-01 and SH-02 will be disclosed in the submission to the authority with their correction dates. RD-04 belongs to retention, one of the named areas, so the submission will also give the results of the quarterly tests across copies, their trend from 43 to 19 of 50 and the treatment due on 29 June. Inspectors find known gaps anyway, and a gap that we name with its correction is a smaller finding than one they find [6].

The tests across copies sample accounts whose retention period has ended: a survivor is a storage limitation gap, not a failed erasure request [7]. Erasure requests are AR-03. Since 2 May 2028 the deletion orchestrator erases a customer across the 23 data sets that hold customer data, with a mean of four days instead of 19; backups are not edited and expire after 35 days [7] [3].

PS-03 is outside the four areas the authority named. Like the other gaps, it stays in the register, the risk register and the quarterly report to the audit committee [8].

<a id="sec-approval"></a>

# Approval

Approved by the data governance forum on 2 February 2029, to be submitted to the authority with the inspection documents on 5 February. The matrix is read again after the inspection and then every quarter with the register of obligations. Each new item of regulatory change is assessed against the duty types and the controls before it is closed [9].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 20.6: Worked Example — One Map of Data Obligations*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch20-the-regulatory-landscape-for-data.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 21.3: Audits and Certifications*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch21-data-risk-and-compliance-assurance.qmd
3. DocForge data governance examples (2026). *Ready before the assistant reads, and before the inspector asks: illustrative assumptions (cases/procedures-library/assumptions.yaml)*.
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 20.2: The Data Act and the Data Governance Act*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch20-the-regulatory-landscape-for-data.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 21.2: Testing Data Controls*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch21-data-risk-and-compliance-assurance.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 21.6: Worked Example — Preparing for the Regulator's Visit*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch21-data-risk-and-compliance-assurance.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 16.6: Worked Example — The Retention Schedule in Practice*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch16-retention-schedules-and-legal-hold.qmd
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 21.1: The Data Risk Register*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch21-data-risk-and-compliance-assurance.qmd
9. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 20.5: Tracking Regulatory Change*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch20-the-regulatory-landscape-for-data.qmd
