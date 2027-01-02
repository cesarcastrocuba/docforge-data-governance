# Technology Standards: Encryption and Keys

*One standard for every store that holds classified data*

2028-10-30
<a id="sec-purpose_scope"></a>

# Purpose and Scope

We had a protection standard with an 18-month transition. Early in the transition, nobody could show where it was met [1]. The vault exercise showed what that meant: nobody had a complete list of keys, and one missing key stopped a recovery for nine hours [1]. This standard covers every store that holds data of the classes Internal, Confidential or Restricted; the table of rules per class lists Public for completeness. **An encryption standard is mostly about keys and ownership, not about algorithms** [1].

The rules are short. Data owners own keys, and the central data platform team holds them as custodian [2]. Restricted data uses customer-managed keys. No store goes live without its keys in the escrow inventory and one test restore that used them. Exceptions are dated, owned and reviewed quarterly [1]. Escrowed copies sit in a dedicated partition of the hardware security module in the recovery vault, and access to them needs dual control [2]. Because cloud keys usually cannot be exported, Restricted keys are generated in our hardware security module and imported into each regional key service, so each region's key has its escrowed copy [3].

This document follows The TOGAF Standard, 10th Edition: Architecture Repository, Standards Information Base (The Open Group, 2022) and [TOGAF 9.1, chapter 41.4 Standards Information Base (The Open Group, 2011)](https://pubs.opengroup.org/architecture/togaf91-doc/m/chap41.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-lifecycle"></a>

# Standards Lifecycle

Entries move from trial to active, and from active to deprecated and obsolete. A deprecated entry is allowed only under a dated exception; an obsolete one is not allowed [3].

<a id="tbl-standards-summary"></a>**Table 1.** Standards by domain and lifecycle stage

| Domain | Trial | Active | Deprecated | Obsolete |
| :--- | ---: | ---: | ---: | ---: |
| Data | 1 | 3 | 0 | 0 |
| Technology | 0 | 4 | 2 | 2 |

<a id="sec-catalog"></a>

# Standards Catalogue

<a id="tbl-standards-data"></a>**Table 2.** Data standards

| Category | Standard | Class | Status | Next review |
| :--- | :--- | :--- | :--- | :--- |
| Key lifecycle | **Crypto-shredding per data set and per backup generation** | Organizational | Provisional (trial) | 2029-04-30 |
| Key lifecycle | **Key tagged with its data set; deletion approved by the data owner** | Organizational | Standard (active) | 2029-01-31 |
| Key ownership | **A data owner and a custodian named for every key group** | Organizational | Standard (active) | 2029-01-31 |
| Key recovery | **Key escrow in the recovery vault and one test restore before go-live** | Organizational | Standard (active) | 2029-01-31 |

<a id="tbl-standards-technology"></a>**Table 3.** Technology standards

| Category | Standard | Class | Status | Next review |
| :--- | :--- | :--- | :--- | :--- |
| Encryption at rest | **Encryption at rest for every store AES-256 by the platform's storage service** | Industry | Standard (active) | 2029-01-31 |
| Encryption at rest | **Transparent database encryption with keys held by the database server alone** | Organizational | Phasing out (deprecated) | 2029-05-15 |
| Encryption at rest | **Disk encryption of the data centre as the only protection of file shares** | Organizational | Retired (obsolete) | — |
| Encryption in transit | **TLS 1.2 or later for Internal data and above** | Industry | Standard (active) | 2029-01-31 |
| Encryption in transit | **Unencrypted internal connections and TLS 1.0 or 1.1** | Industry | Retired (obsolete) | — |
| Key management | **Customer-managed keys in the cloud key service for Restricted data** | Organizational | Standard (active) | 2029-01-31 |
| Key management | **Hardware-backed key ring for the most sensitive keys** | Organizational | Standard (active) | 2029-01-31 |
| Key management | **Provider-managed keys only for Restricted data** | Organizational | Phasing out (deprecated) | 2029-05-15 |

<a id="sec-classes"></a>

## Rules per class

<a id="tbl-classes"></a>**Table 4.** One row per class; the baseline of Section 12.1 [4] [5] [3]

| Class | At rest | Keys | In transit | Escrow and test |
| :--- | :--- | :--- | :--- | :--- |
| Public | Platform default | Provider-managed | TLS where offered | Not required |
| Internal | Required | Provider-managed allowed | TLS 1.2 or later | Backup keys escrowed |
| Confidential | Required | Platform default for most; customer-managed where the owner asks | TLS 1.2 or later | Escrow and yearly test |
| Restricted | Required | Customer-managed; most sensitive in the hardware-backed ring | TLS 1.2 or later; mutual TLS between services | Escrow, test before go-live, quarterly |

<a id="sec-results"></a>

## Results after nine months

<a id="tbl-results"></a>**Table 5.** Findings, rules and results [1]

| Finding in January 2028 | Rule | State on 30 October 2028 |
| :--- | :--- | :--- |
| 9 instances without encryption at rest | ENC-01 | 9 of 9 encrypted; the object database at volume level with provider keys, under its exception |
| 41 Restricted instances on provider keys only | ENC-02 | 38 of 41 moved; 3 on dated exceptions |
| 23 internal connections without TLS | ENC-05 | 23 of 23 on TLS |
| 30 % of keys without an owner | ENC-12 | All key groups owned |
| No escrow inventory | ENC-07 | Inventory complete; tests quarterly |

Sixty-one of the 64 Restricted instances now use customer-managed keys [1]. The regulator's questionnaire was answered with this standard, the inventory and the test reports in two days, instead of the six weeks the previous one took [1].

**What owners decide.** Several owners were surprised to learn that they owned anything cryptographic. They decide three things: the key type, any disablement or destruction, and who may use the key [1].

<a id="sec-transitions"></a>

# Phase-Out and Replacement

<a id="tbl-standards-transitions"></a>**Table 6.** Standards being phased out or retired

| Standard | Status | Replaced by | Rationale |
| :--- | :--- | :--- | :--- |
| **Provider-managed keys only for Restricted data** | Phasing out (deprecated) | Customer-managed keys in the cloud key service for Restricted data | 41 Restricted instances in January 2028; 3 remain on dated exceptions |
| **Unencrypted internal connections and TLS 1.0 or 1.1** | Retired (obsolete) | TLS 1.2 or later for Internal data and above | 23 internal connections in January 2028; two old reporting drivers replaced |
| **Transparent database encryption with keys held by the database server alone** | Phasing out (deprecated) | Customer-managed keys in the cloud key service for Restricted data | Keys cannot be escrowed or owned; allowed only under a dated exception, for an Internal store that has no backups, until the engine moves; Confidential and Restricted stores and any store with backups need escrowed keys |
| **Disk encryption of the data centre as the only protection of file shares** | Retired (obsolete) | Encryption at rest for every store AES-256 by the platform's storage service | Protects against stolen disks only |

The migration to customer-managed keys ran in waves by engine. Cloud databases came first, where a setting and a re-encryption were enough. The lakehouse followed, with one key-encryption key per domain and class, as the *Data Architecture Handbook*, Chapter 17, describes [1].

<a id="sec-exemptions"></a>

# Exemptions

<a id="tbl-exceptions"></a>**Table 7.** Dated exceptions [1] [3]

| Store | Why it cannot move | Compensating controls | Ends |
| :--- | :--- | :--- | :--- |
| Payroll package, two instances | Awaiting replacement | Network isolation; restricted administrators; extra monitoring | 15 May 2029 |
| Object database of the warehouse management system | Engine cannot use external keys | Network isolation; restricted administrators; extra monitoring | 15 May 2029 |

The end dates follow the transition of the protection standard. An exception that reaches its date goes to the forum, never quietly on [3].

<a id="sec-governance"></a>

# Governance and Review

*ENC-08 added in version 1.1.0.* A clean-up job of one platform team scheduled the deletion of eleven keys tagged with the name of a closed project. Two of them protected backups still under retention. The key service waits seven days before deletion, and an alert from the new monitoring rule caught it on the second day [1]. Every key now carries the identifier of its data set, and deletion needs the owner's approval.

The chief information security officer owns this standard and reviews it every year; the forum approves changes. Exceptions are reviewed quarterly.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 12.6: Worked Example — An Encryption Standard for All Stores*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch12-protection-and-encryption-policy.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 12.3: Key Ownership and Custody*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch12-protection-and-encryption-policy.qmd
3. DocForge data governance examples (2026). *Which data can we recover, and with which keys?: illustrative assumptions (cases/recovery-and-keys/assumptions.yaml)*.
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 12.1: Protection Requirements per Class*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch12-protection-and-encryption-policy.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 12.2: Encryption Policy at Rest, in Transit and in Use*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch12-protection-and-encryption-policy.qmd
