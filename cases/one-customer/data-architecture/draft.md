---
title: "Data Architecture: Customer Master Data"
doc_type: data-architecture
subtitle: "Seven sources, one golden record per person, and two identifiers that must never be mixed"
organisation: "Quillmere Retail Group, Commerce domain"
language: en
date: "2028-03-06"
diagram_style: classic
data:
  entities: "data/entities.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Commerce director"
  reviewers:
    - "Data protection officer"
    - "Master data team lead"
    - "Customer data steward"
    - "Data platform team lead"
  approvers:
    - "Data governance forum"
  history:
    - version: "1.0.0"
      date: "2027-10-11"
      author: "Master data team lead"
      changes: "Model, matching keys, survivorship, identifiers and the consent rule of the commerce director, on the data protection officer's advice, before the first run"
    - version: "1.1.0"
      date: "2028-03-06"
      author: "Master data team lead"
      changes: "Validity rules after the first run of 15 November; results of the steward review; lawful basis, notice and impact assessment recorded; consent kept per purpose and brand; match decisions removed on erasure; consent proof kept against the source account or a pseudonymised reference after the golden record is deleted"
---

# Scope {#sec-scope}

This document describes customer master data at Quillmere Retail Group after the matching of the acquired chain's accounts: the entities, their owners, how accounts become one customer, which value survives, which identifiers exist and who may see them. Decision record 0001 explains why we chose consolidation: the hub builds golden records and leaves the seven source systems unchanged [@cus-assumptions].

A customer is a natural person or organization with at least one account in any channel of either chain. The data governance forum approved this definition on 6 September 2027 [@cus-handbook-8-6] [@cus-assumptions].

<!-- standards -->

# Data Domains and Ownership {#sec-data_domains_and_ownership}

Customer data belongs to the Commerce domain, and the commerce director owns it. Consent data is owned by the commerce director too; the data protection officer advises on its validity and monitors it, and decides nothing about how it is processed. A household is a marketing view, owned by the marketing director [@cus-assumptions].

<!-- data-ownership -->

# Conceptual Model {#sec-conceptual_model}

```diagram
type: er-diagram
id: fig-customer-model
title: "One person, many accounts"
alt: "A golden record has one or many cross-references, each pointing to one source account. A match decision links two source accounts and records who decided and why. A golden record has zero or one analytics key and zero or many consents."
entities:
  - {id: gold, name: golden_record, attributes: ["PK enterprise_id", "name, postal address", "e-mail, phone", "date of birth [0..1]", "state"], at: [1, 1]}
  - {id: xref, name: cross_reference, attributes: ["PK enterprise_id, source, account_id", "linked_at", "rule"], at: [1, 0]}
  - {id: acc, name: source_account, attributes: ["PK source, account_id", "attributes as in source", "loaded_at"], at: [0, 0]}
  - {id: dec, name: match_decision, attributes: ["PK decision_id", "FK two accounts", "score", "decided_by", "decided_at", "merge or split"], at: [0, 1]}
  - {id: key, name: analytics_key, attributes: ["PK analytics_id", "FK enterprise_id (hub only)"], at: [2, 1]}
  - {id: cons, name: consent, attributes: ["PK consent_id", "FK enterprise_id [0..1]", "source account or pseudonymised ref", "purpose, channel", "wording version", "given_at, withdrawn_at [0..1]"], at: [2, 0]}
relations:
  - {from: gold, to: xref, from_cardinality: one, to_cardinality: one-or-many, label: links}
  - {from: acc, to: xref, from_cardinality: one, to_cardinality: zero-or-one, label: is linked by}
  - {from: acc, to: dec, from_cardinality: one, to_cardinality: zero-or-many, label: is judged in}
  - {from: gold, to: key, from_cardinality: one, to_cardinality: zero-or-one, label: is known to analytics as}
  - {from: gold, to: cons, from_cardinality: one, to_cardinality: zero-or-many, label: has}
```

A household groups golden records for marketing without merging them; it lives in the marketing platform, outside this model [@cus-handbook-8-6].

<!-- data-catalog -->

## Volumes {#sec-volumes}

| Step | Accounts or customers | Result |
| :--- | ---: | :--- |
| Accounts in both estates | 7.2 million | 5.8 million existing plus 1.4 million acquired |
| Distinct customers before matching | About 4.5 million | From the original company's consolidation |
| Matched across estates | 310,000 | Same person in both chains |
| New customers from the acquired chain | About 1.1 million | No match |
| Distinct customers after matching | About 5.6 million | One enterprise identifier each |
| Uncertain pairs reviewed by stewards | 18,000 | 1.4 % false matches found and split |

: Customer matching, November 2027 to February 2028 [@cus-handbook-8-6] {#tbl-volumes}

# Data Flows and Lineage {#sec-data_flows_and_lineage}

The hub reads the seven systems of record every night; the web shop's sign-in, which since 2026 also holds the acquired chain's accounts, sends changes as events. The acquired chain's shop stays one of the seven: its sign-in moved to the web shop in 2026, but it remains the system of record for the acquired chain's own orders and account records until it is retired [@cus-handbook-8-1] [@cus-assumptions]. The hub matches, builds golden records and publishes two things: the enterprise identifier with its cross-references to the privacy office's request tool and the loyalty service, and the analytics key with a reduced record to the lakehouse [@cus-assumptions].

**Matching** uses four keys in order: verified e-mail, loyalty number, phone number, and probabilistic name, address and date of birth. Pairs above the upper threshold merge automatically. Pairs between the thresholds are merged provisionally, flagged and sent to stewards; a flagged golden record is not used for privacy requests, which go to each account, until a steward confirms or splits it [@cus-assumptions]. Pairs below the lower threshold stay apart [@cus-handbook-8-2].

| Score | Action | Share of pairs in the cross-estate run |
| :--- | :--- | :--- |
| 0.95 or more | Merge automatically | Most of the 310,000 matches |
| 0.80 to 0.95 | Provisional merge, flagged, steward review | 18,000 pairs |
| Below 0.80 | Keep apart | The rest |

: Matching thresholds [@cus-assumptions] {#tbl-thresholds}

# Master and Reference Data {#sec-master_and_reference_data}

## Survivorship {#sec-survivorship}

Survivorship is decided per attribute, not per record, and the commerce director approved each rule [@cus-handbook-8-2].

| Attribute | Rule | Reason |
| :--- | :--- | :--- |
| E-mail address | Most recently verified by the customer | Customers update e-mail in the channel they use |
| Postal address | Validated by address service, then most recent | Validation removes typing errors |
| Marketing consent | Not merged into one value: consent records stay per purpose, brand and wording version; a withdrawal in either estate applies to every brand's marketing | Stricter than the most recent explicit choice of Section 8.2, because old-brand consents do not cover the other brand; the latest refusal must be respected everywhere |
| Date of birth | Loyalty system, if present and valid | Collected with verification for age-restricted products |
| Name | Longest validated form | Avoids initials and nicknames |

: Survivorship rules [@cus-handbook-8-2] {#tbl-survivorship}

## Validity rules before matching {#sec-validity}

*Added in version 1.1.0.* The first cross-estate run, on 15 November 2027, merged 2,300 accounts of unrelated customers who all carried the acquired chain's placeholder birth date of 1 January 1900. The postmortem tells the story [@cus-handbook-8-6] [@cus-assumptions]. Every attribute used in matching is now profiled for defaults and placeholders before a run. A validity rule rejects 1900-01-01 and two other placeholder dates found in the profile; a rejected value counts as missing, never as a match.

## Two identifiers {#sec-identifiers}

The **enterprise identifier** names a person for privacy requests and loyalty. It never leaves the hub, the privacy tool and the loyalty service. The **analytics key** is a separate, pseudonymous key for the lakehouse, which analysts cannot resolve to the enterprise identifier [@cus-handbook-8-5]. Only the hub can link the two [@cus-assumptions].

# Data Quality {#sec-data_quality}

The steward review is the quality measure of matching: 1.4 % of the reviewed pairs were false matches and were split [@cus-handbook-8-6]. Each month the hub sends every source owner a report of invalid, missing and duplicate values in that source. Consolidation does not correct the sources; their owners do [@cus-handbook-8-3].

# Metadata {#sec-metadata}

Every merge and split is a match decision with the rule or the steward who decided it. A customer's golden record can always be explained back to its accounts.

# Security and Classification {#sec-security_and_classification}

The golden record is **Restricted**: it is a profile of about 5.6 million people [@cus-handbook-8-2]. Only the privacy office, the stewards and the loyalty service account can read it; hub administrators have privileged access, which is logged and reviewed. Analysts see the analytics key and a reduced record: no name, no contact data, birth year instead of date [@cus-assumptions].

**Consent.** The acquired chain's consents were collected under different wording. About a third of them covered only the old brand's newsletters. On the data protection officer's advice, the commerce director decided that those did not transfer: matched customers kept their existing consent with the original company, and the others were asked again at their next login, checkout or store visit, never by e-mail, because a request for marketing consent sent by e-mail is itself marketing [@cus-handbook-8-6]. Consent is therefore not a survivorship attribute: the consent records stay per purpose and brand, under their own wording, and a withdrawal recorded in either estate stops every brand's marketing to that person [@cus-assumptions].

**Lawful basis and transparency.** Linking accounts across the two estates needs a lawful basis and must be transparent to customers [@cus-handbook-8-2]. Using the enterprise identifier to answer access and erasure requests serves the controller's duties under Articles 12, 15 and 17 of the GDPR; building the golden record for loyalty rests on legitimate interest (Article 6(1)(f)), with a documented balancing assessment and the customer's right to object under Article 21 [@cus-gdpr]. Because the acquired chain collected its data for its own shop and programme, the further use was tested for compatibility under Article 6(4) [@cus-gdpr]. The privacy notice of both brands was updated under Articles 13 and 14 to say that accounts are linked and why, before the first cross-estate run. A data protection impact assessment under Article 35 covered the matching and the golden record; the commerce director, as accountable owner, approved it on 8 November 2027 with the data protection officer's advice, a week before the run of 15 November [@cus-gdpr] [@cus-assumptions].

# Retention and Lifecycle {#sec-retention_and_lifecycle}

A golden record lives as long as one of its source accounts. When the last account is erased or expires under the retention schedule, the golden record, its cross-references and its analytics key are deleted the same night [@cus-assumptions]. Match decisions are kept two years for audit [@cus-assumptions], except that a decision naming an erased account is deleted, or its account reference pseudonymised, together with the cross-references when the person is erased [@cus-handbook-8-5].

Consent records are not deleted with the golden record. They are kept five years after withdrawal as proof of what the person agreed to and when, because the controller must be able to demonstrate consent (Article 7(1)) and erasure does not apply where the data is needed for the defence of legal claims (Article 17(3)(e)) [@cus-gdpr]. When the golden record goes, each consent record stays linked to its source account, or to a pseudonymised reference once that account is erased, and is used for nothing else [@cus-assumptions].

# Integration and Interoperability {#sec-integration_and_interoperability}

The enterprise identifier went live for privacy requests on 29 November 2027, in the second month after data architecture 1.0.0 of 11 October and before any customer-facing change [@cus-handbook-8-6] [@cus-assumptions]. Access requests now reach the systems of both chains. The loyalty merge, planned for September 2028, reads the golden records to combine balances [@cus-assumptions].
