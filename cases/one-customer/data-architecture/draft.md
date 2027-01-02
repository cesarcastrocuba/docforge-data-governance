# Data Architecture: Customer Master Data

*Seven sources, one golden record per person, and two identifiers that must never be mixed*

2028-03-06
<a id="sec-scope"></a>

# Scope

This document describes customer master data at Quillmere Retail Group after the matching of the acquired chain's accounts: the entities, their owners, how accounts become one customer, which value survives, which identifiers exist and who may see them. Decision record 0001 explains why we chose consolidation: the hub builds golden records and leaves the seven source systems unchanged [1].

A customer is a natural person or organization with at least one account in any channel of either chain. The data governance forum approved this definition on 6 September 2027 [2] [1].

This document follows DAMA-DMBOK, 2nd edition (revised 2024). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-data_domains_and_ownership"></a>

# Data Domains and Ownership

Customer data belongs to the Commerce domain, and the commerce director owns it. Consent data is owned by the commerce director too; the data protection officer advises on its validity and monitors it, and decides nothing about how it is processed. A household is a marketing view, owned by the marketing director [1].

<a id="tbl-data-ownership"></a>**Table 1.** Entities per domain

| Domain | Entities | Owners | Stewards |
| :--- | ---: | :--- | :--- |
| Customer | 7 | Commerce director, Marketing director | Commerce consent steward, Customer data steward, Data platform team, Marketing data steward, Master data team |
| **Total** | **7** |  |  |

<a id="sec-conceptual_model"></a>

# Conceptual Model

<a id="fig-customer-model"></a>

![A golden record has one or many cross-references, each pointing to one source account. A match decision links two source accounts and records who decided and why. A golden record has zero or one analytics key and zero or many consents.](draft_files/diagram-1.svg)

Figure 1. Entity-relationship diagram: One person, many accounts

A household groups people for marketing without merging them [2]. It lives in the marketing platform, outside this model, and references source accounts, never the enterprise identifier [1].

<a id="tbl-data-catalog"></a>**Table 2.** Data entity catalog

| Entity | Domain | Owner | Steward |
| :--- | :--- | :--- | :--- |
| Analytics customer key | Customer | Commerce director | Data platform team |
| Consent | Customer | Commerce director | Commerce consent steward |
| Cross-reference | Customer | Commerce director | Master data team |
| Golden record | Customer | Commerce director | Customer data steward |
| Household | Customer | Marketing director | Marketing data steward |
| Match decision | Customer | Commerce director | Customer data steward |
| Source account | Customer | Commerce director | Customer data steward |

<a id="tbl-data-classification"></a>**Table 3.** Entity classification and lifecycle

| Entity | Classification | System of record | Retention | Quality dimensions |
| :--- | :--- | :--- | :--- | :--- |
| Analytics customer key | Confidential | Customer master data hub | As long as the golden record | Uniqueness |
| Consent | Confidential | Consent service | Five years after withdrawal, as proof; kept against the source account or a pseudonymised reference once the golden record is deleted | Timeliness, Accuracy |
| Cross-reference | Restricted | Customer master data hub | As long as the source account | Completeness |
| Golden record | Restricted | Customer master data hub | While one source account exists; deleted with the last one | Accuracy, Uniqueness |
| Household | Confidential | Marketing platform, referencing source accounts | As long as one member has an account | Accuracy |
| Match decision | Restricted | Customer master data hub | Two years after the decision; deleted or pseudonymised when a linked account is erased | Accuracy |
| Source account | Confidential | Seven systems of record (CRM; web shop; app; loyalty, with both programmes as two schemes; contact centre tool; marketplace connector; acquired chain's shop, a read-only archive of its own orders and accounts since January 2026) | By the retention class of each source | Validity, Completeness |

<a id="sec-volumes"></a>

## Volumes

<a id="tbl-volumes"></a>**Table 4.** Customer matching, November 2027 to February 2028 [2]

| Step | Accounts or customers | Result |
| :--- | ---: | :--- |
| Accounts in both estates | 7.2 million | 5.8 million existing plus 1.4 million acquired |
| Distinct customers before matching | About 4.5 million | From the original company's consolidation |
| Matched across estates | 310,000 | Same person in both chains |
| New customers from the acquired chain | About 1.1 million | No match |
| Distinct customers after matching | About 5.6 million | One enterprise identifier each |
| Uncertain pairs reviewed by stewards | 18,000 | 1.4 % false matches found and split |

<a id="sec-data_flows_and_lineage"></a>

# Data Flows and Lineage

The hub reads the seven systems of record every night; the web shop's sign-in, which since November 2025 also holds the acquired chain's accounts, sends changes as events. The acquired chain's shop stays one of the seven. Switched off as a channel in January 2026, it survives as a read-only archive of the chain's orders and account records [3] [1]. The loyalty system runs both programmes as two schemes until the merge [1].

The hub matches, builds golden records and publishes three things. The enterprise identifier with its cross-references goes to the privacy office's request tool, the loyalty service and the consent service. The analytics key with a reduced record goes to the lakehouse. Every night the hub also sends the marketing platform a suppression list of withdrawn consents, keyed by source account. A refusal in either estate thus stops mail from both brands [1].

**Matching** uses four keys in order: verified e-mail, loyalty number, phone number, and probabilistic name, address and date of birth. A shared e-mail address alone never merges two accounts. It needs a second agreeing key, such as the loyalty number, the phone number, or name with address; otherwise the pair goes to stewards [4]. Pairs above the upper threshold merge automatically. Pairs between the thresholds are merged provisionally, flagged and sent to stewards; a flagged golden record is not used for privacy requests, which go to each account, until a steward confirms or splits it [1]. Pairs below the lower threshold stay apart [4].

<a id="tbl-thresholds"></a>**Table 5.** Matching thresholds [1]

| Score | Action | Share of pairs in the cross-estate run |
| :--- | :--- | :--- |
| 0.95 or more | Merge automatically | Most of the 310,000 matches |
| 0.80 to 0.95 | Provisional merge, flagged, steward review | 18,000 pairs |
| Below 0.80 | Keep apart | The rest |

<a id="sec-master_and_reference_data"></a>

# Master and Reference Data

<a id="sec-survivorship"></a>

## Survivorship

Survivorship is decided per attribute, not per record, and the commerce director approved each rule [4].

<a id="tbl-survivorship"></a>**Table 6.** Survivorship rules [4]

| Attribute | Rule | Reason |
| :--- | :--- | :--- |
| E-mail address | Most recently verified by the customer | Customers update e-mail in the channel they use |
| Postal address | Validated by address service, then most recent | Validation removes typing errors |
| Marketing consent | Not merged into one value: consent records stay per purpose, brand and wording version; a withdrawal in either estate applies to every brand's marketing | Stricter than the most recent explicit choice of Section 8.2, because old-brand consents do not cover the other brand; the latest refusal must be respected everywhere |
| Date of birth | The original company's loyalty scheme, if present and valid; the acquired chain's scheme only after the validity rules | Collected with verification for age-restricted products; the acquired scheme held placeholders |
| Name | Longest validated form | Avoids initials and nicknames |

<a id="sec-validity"></a>

## Validity rules before matching

*Added in version 1.0.1, explained in 1.1.0.* The first cross-estate run, on 15 November 2027, merged 2,300 accounts of unrelated customers who all carried the acquired chain's placeholder birth date of 1 January 1900. The postmortem tells the story [2] [1]. Every attribute used in matching is now profiled for defaults and placeholders before a run. A validity rule rejects 1900-01-01 and two other placeholder dates found in the profile; a rejected value counts as missing, never as a match.

<a id="sec-identifiers"></a>

## Two identifiers

The **enterprise identifier** names a person for privacy requests, loyalty and consent. It never leaves the hub, the privacy tool, the loyalty service and the consent service; households and the marketing platform use source accounts. The **analytics key** is a separate, pseudonymous key for the lakehouse, which analysts cannot resolve to the enterprise identifier [5]. Only the hub can link the two [1].

<a id="sec-data_quality"></a>

# Data Quality

The steward review measures the uncertain band: 1.4 % of the reviewed pairs were false matches and were split [2]. The automatic band is measured too. Each month stewards review a sample of 2,000 automatically merged pairs, which gives its false match rate [4] [1]. Each month the hub sends every source owner a report of invalid, missing and duplicate values in that source. Consolidation does not correct the sources; their owners do [6].

<a id="sec-metadata"></a>

# Metadata

Every merge and split is a match decision with the rule or the steward who decided it. A customer's golden record can always be explained back to its accounts.

<a id="sec-security_and_classification"></a>

# Security and Classification

The golden record is **Restricted**: it is a profile of about 5.6 million people [4]. Only the privacy office, the stewards and the loyalty service account can read it; hub administrators have privileged access, which is logged and reviewed. Analysts see the analytics key and a reduced record: no name, no contact data, birth year instead of date [1].

**Consent.** The acquired chain's consents were collected under different wording. About a third of them covered only the old brand's newsletters. On the data protection officer's advice, the commerce director decided that those did not transfer: matched customers kept their existing consent with the original company, and the others were asked again at their next login, checkout or store visit, never by e-mail, because a request for marketing consent sent by e-mail is itself marketing [2]. Consent is therefore not a survivorship attribute: the consent records stay per purpose and brand, under their own wording, and a withdrawal recorded in either estate stops every brand's marketing to that person [1].

**Lawful basis and transparency.** Linking accounts across the two estates needs a lawful basis and must be transparent to customers [4]. Using the enterprise identifier for access and erasure requests serves the duties of Articles 12, 15 and 17 of the GDPR. Its basis is a legal obligation under Article 6(1)(c). Since the cutover of November 2025 the group is the single controller of both customer estates [1]. Building the golden record for loyalty rests on legitimate interest (Article 6(1)(f)), with a documented balancing assessment and the customer's right to object under Article 21 [7]. Because the acquired chain collected its data for its own shop and programme, the further use was tested for compatibility under Article 6(4) [7]. The privacy notice of both brands was updated under Articles 13 and 14 to say that accounts are linked and why, before the first cross-estate run. A data protection impact assessment under Article 35 covered the matching and the golden record; the commerce director, as accountable owner, approved it on 8 November 2027 with the data protection officer's advice, a week before the run of 15 November [7] [1].

<a id="sec-retention_and_lifecycle"></a>

# Retention and Lifecycle

A golden record lives as long as one of its source accounts. When the last account is erased or expires under the retention schedule, the golden record, its cross-references and its analytics key are deleted the same night [1]. Match decisions are kept two years for audit [1], except that a decision naming an erased account is deleted, or its account reference pseudonymised, together with the cross-references when the person is erased [5].

Consent records are not deleted with the golden record. They are kept five years after withdrawal as proof of what the person agreed to and when, because the controller must be able to demonstrate consent (Article 7(1)) and erasure does not apply where the data is needed for the defence of legal claims (Article 17(3)(e)) [7]. When the golden record goes, each consent record stays linked to its source account, or to a pseudonymised reference once that account is erased, and is used for nothing else [1].

<a id="sec-integration_and_interoperability"></a>

# Integration and Interoperability

The enterprise identifier went live for privacy requests on 29 November 2027, in the second month after data architecture 1.0.0 of 11 October and before any customer-facing change [2] [1]. Access requests now reach the systems of both chains. The loyalty merge, planned for July 2028, reads the golden records to combine balances [1].

# References

1. DocForge data governance examples (2026). *One customer behind two accounts: illustrative assumptions (cases/one-customer/assumptions.yaml)*.
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 8.6: Worked Example — One Customer after the Acquisition*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch08-master-and-reference-data.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 8.1: Master Data Domains*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch08-master-and-reference-data.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 8.2: Golden Records and Survivorship*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch08-master-and-reference-data.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 8.5: Identifiers Across the Enterprise*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch08-master-and-reference-data.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 8.3: Implementation Styles and Their Governance*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch08-master-and-reference-data.qmd
7. European Union (2016). *Regulation (EU) 2016/679 (General Data Protection Regulation)*. https://eur-lex.europa.eu/eli/reg/2016/679/oj
