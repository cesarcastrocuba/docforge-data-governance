---
title: "Technology Standards: Encryption and Keys"
doc_type: "tech-standards"
subtitle: "One standard for every store that holds classified data"
scope: "About 310 database instances on nine engines, object storage in two cloud regions, the lakehouse, file shares and backups of Quillmere Retail Group"
version: "1.1.0"
status: "Approved"
owner: "Chief information security officer"
review_date: "2029-01-31"
language: "en"
date: "2028-10-30"
data:
  standards: "data/standards.yaml"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Chief information security officer"
  reviewers:
    - "Chief data officer"
    - "Central data platform team"
    - "Database team"
    - "Head of internal audit"
  approvers:
    - "Data governance forum"
  history:
    - version: "1.0.0"
      date: "2028-01-31"
      author: "Chief information security officer"
      changes: "One page of rules and one table per class, from the inventory of January; replaces the encryption rules of the protection standard"
    - version: "1.1.0"
      date: "2028-10-30"
      author: "Chief information security officer"
      changes: "ENC-08 after the scheduled deletion of eleven keys; ENC-02 and ENC-07: Restricted keys generated in the hardware security module, imported into each regional key service and escrowed per region, under dual control; ENC-09 only under a dated exception; results after nine months; three dated exceptions"
---

# Purpose and Scope {#sec-purpose_scope}

We had a protection standard with an 18-month transition. Early in the transition, nobody could show where it was met [@rec-handbook-12-6]. The vault exercise showed what that meant: nobody had a complete list of keys, and one missing key stopped a recovery for nine hours [@rec-handbook-12-6]. This standard covers every store that holds data of the classes Internal, Confidential or Restricted; the table of rules per class lists Public for completeness. **An encryption standard is mostly about keys and ownership, not about algorithms** [@rec-handbook-12-6].

The rules are short. Data owners own keys, and the central data platform team holds them as custodian [@rec-handbook-12-3]. Restricted data uses customer-managed keys. No store goes live without its keys in the escrow inventory and one test restore that used them. Exceptions are dated, owned and reviewed quarterly [@rec-handbook-12-6]. Escrowed copies sit in a dedicated partition of the hardware security module in the recovery vault, and access to them needs dual control [@rec-handbook-12-3]. Because cloud keys usually cannot be exported, Restricted keys are generated in our hardware security module and imported into each regional key service, so each region's key has its escrowed copy [@rec-assumptions].

<!-- standards -->

# Standards Lifecycle {#sec-lifecycle}

Entries move from trial to active, and from active to deprecated and obsolete. A deprecated entry is allowed only under a dated exception; an obsolete one is not allowed [@rec-assumptions].

<!-- standards-summary -->

# Standards Catalogue {#sec-catalog}

<!-- standards-catalog -->

## Rules per class {#sec-classes}

| Class | At rest | Keys | In transit | Escrow and test |
| :--- | :--- | :--- | :--- | :--- |
| Public | Platform default | Provider-managed | TLS where offered | Not required |
| Internal | Required | Provider-managed allowed | TLS 1.2 or later | Backup keys escrowed |
| Confidential | Required | Platform default for most; customer-managed where the owner asks | TLS 1.2 or later | Escrow and yearly test |
| Restricted | Required | Customer-managed; most sensitive in the hardware-backed ring | TLS 1.2 or later; mutual TLS between services | Escrow, test before go-live, quarterly |

: One row per class; the baseline of Section 12.1 [@rec-handbook-12-1] [@rec-handbook-12-2] [@rec-assumptions] {#tbl-classes}

## Results after nine months {#sec-results}

| Finding in January 2028 | Rule | State on 30 October 2028 |
| :--- | :--- | :--- |
| 9 instances without encryption at rest | ENC-01 | 9 of 9 encrypted; the object database at volume level with provider keys, under its exception |
| 41 Restricted instances on provider keys only | ENC-02 | 38 of 41 moved; 3 on dated exceptions |
| 23 internal connections without TLS | ENC-05 | 23 of 23 on TLS |
| 30 % of keys without an owner | ENC-12 | All key groups owned |
| No escrow inventory | ENC-07 | Inventory complete; tests quarterly |

: Findings, rules and results [@rec-handbook-12-6] {#tbl-results}

Sixty-one of the 64 Restricted instances now use customer-managed keys [@rec-handbook-12-6]. The regulator's questionnaire was answered with this standard, the inventory and the test reports in two days, instead of the six weeks the previous one took [@rec-handbook-12-6].

**What owners decide.** Several owners were surprised to learn that they owned anything cryptographic. They decide three things: the key type, any disablement or destruction, and who may use the key [@rec-handbook-12-6].

# Phase-Out and Replacement {#sec-transitions}

<!-- standards-transitions -->

The migration to customer-managed keys ran in waves by engine. Cloud databases came first, where a setting and a re-encryption were enough. The lakehouse followed, with one key-encryption key per domain and class, as the *Data Architecture Handbook*, Chapter 17, describes [@rec-handbook-12-6].

# Exemptions {#sec-exemptions}

| Store | Why it cannot move | Compensating controls | Ends |
| :--- | :--- | :--- | :--- |
| Payroll package, two instances | Awaiting replacement | Network isolation; restricted administrators; extra monitoring | 15 May 2029 |
| Object database of the warehouse management system | Engine cannot use external keys | Network isolation; restricted administrators; extra monitoring | 15 May 2029 |

: Dated exceptions [@rec-handbook-12-6] [@rec-assumptions] {#tbl-exceptions}

The end dates follow the transition of the protection standard. An exception that reaches its date goes to the forum, never quietly on [@rec-assumptions].

# Governance and Review {#sec-governance}

*ENC-08 added in version 1.1.0.* A clean-up job of one platform team scheduled the deletion of eleven keys tagged with the name of a closed project. Two of them protected backups still under retention. The key service waits seven days before deletion, and an alert from the new monitoring rule caught it on the second day [@rec-handbook-12-6]. Every key now carries the identifier of its data set, and deletion needs the owner's approval.

The chief information security officer owns this standard and reviews it every year; the forum approves changes. Exceptions are reviewed quarterly.
