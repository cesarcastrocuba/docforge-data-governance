---
title: "Aggregates and a Clean Room for Supplier Analysis"
doc_type: "adr"
adr_id: 1
status: "accepted"
date: "2028-03-06"
decision_makers:
  - "Commerce director (owner of loyalty and customer data)"
consulted:
  - "Data protection officer"
  - "Commercial team"
  - "Privacy office"
  - "Data platform team"
  - "Supplier's category team"
informed:
  - "Data governance forum"
  - "Loyalty manager"
tags:
  - "data-sharing"
  - "de-identification"
  - "loyalty"
language: "en"
---

# Context and Problem Statement {#sec-context}

On 7 February 2028 a large food supplier asked for our basket data [@shr-assumptions]. It wants to see which products its customers buy together, how promotions change buying and how loyalty members in different regions respond. It offered to fund joint promotions in return. The commercial team wanted to agree within a month [@shr-handbook-11-6].

The privacy office asked the supplier what it needed. The answer was patterns, not people [@shr-handbook-11-6]. Our loyalty notice does not cover sharing with suppliers, and the supplier does not need identities.

How do we give the supplier the patterns it needs, so that no customer can be traced from what it receives?

<!-- standards -->

# Decision Drivers {#sec-drivers}

- **Purpose.** The technique follows what the recipient needs, not what it asks for [@shr-handbook-11-2].
- **Re-identification risk.** Pseudonymized data is still personal data under the GDPR; anonymous data is data no one can reasonably link back [@shr-gdpr].
- **Utility.** Promotion analysis needs our baskets and the supplier's promotion calendar together.
- **Speed.** A deal within weeks, not a programme.

# Considered Options {#sec-options}

1. Pseudonymized basket extract
2. Aggregated monthly reports
3. Clean room with approved templates
4. Synthetic basket data

# Decision Outcome {#sec-outcome}

Chosen option: **"Aggregated monthly reports"** for standard questions, together with **"Clean room with approved templates"** for promotion analysis, because together they answer the supplier's questions while no record-level data leaves the retailer [@shr-handbook-11-6].

| Option | What the supplier gets | Re-identification risk | Decision |
| :--- | :--- | :--- | :--- |
| Pseudonymized basket extract | Record-level baskets | High: 14 of 50 matched in a test | Rejected |
| Aggregated monthly reports | Fixed tables by region and segment | Low with groups of 50 or more | Accepted for standard questions |
| Clean room with templates | Approved analyses on combined data | Low with output controls | Accepted for promotion analysis |
| Synthetic basket data | Record-level synthetic baskets | Needs checks; utility uncertain | Deferred |

: The options and their evidence [@shr-handbook-11-6] {#tbl-options}

**How the clean room works.** The supplier loads its promotion calendar. We load baskets under the pseudonymous analytics key, never the enterprise identifier. Three templates are approved: promotion uplift, cross-purchase within the supplier's own categories, and regional response [@shr-assumptions]. Every output is checked for a minimum group of 50 customers, and smaller results are suppressed [@shr-handbook-11-6]. A new template should be reviewed by the privacy office before its first run [@shr-assumptions].

## Consequences {#sec-consequences}

- Good, because no record-level customer data leaves the retailer.
- Good, because the supplier gets the analyses it asked for in a form we control.
- Neutral, because producing aggregates and clean-room outputs from pseudonymized baskets is itself processing for a new purpose. The privacy office assessed it as compatible under Article 6(4) of the GDPR, with a legitimate interest assessment; the records of processing list the clean room, and the loyalty notice tells members [@shr-gdpr] [@shr-handbook-11-5].
- Bad, because the programme goes live in about seven weeks instead of four.
- Bad, because some local questions cannot be answered: results for groups below the minimum are suppressed.
- Neutral, because the contract bans re-identification attempts and onward sharing and gives us audit rights; the clean room makes the ban checkable, not unnecessary [@shr-handbook-11-6].

## Confirmation {#sec-confirmation}

The privacy office reviews every output of the first three months, and every new template before it runs [@shr-handbook-11-6]. The decision is revisited if the supplier asks for record-level data, or if synthetic baskets pass a utility and privacy test.

# Pros and Cons of the Options {#sec-pros-cons}

## Pseudonymized basket extract {#sec-option-extract}

- Good, because it is what the supplier asked for and the quickest to deliver.
- Bad, because a motivated intruder test re-identified 14 of 50 sampled baskets by combining store, date, time and a few rare products with public posts and loyalty receipts [@shr-handbook-11-6] [@shr-assumptions].
- Bad, because it would be a further purpose incompatible with the one for which loyalty data was collected, and the loyalty notice does not cover it (GDPR Articles 5(1)(b) and 6(4)) [@shr-gdpr].

## Aggregated monthly reports {#sec-option-aggregates}

- Good, because fixed tables by region and segment with groups of 50 or more carry a low risk [@shr-handbook-11-6].
- Bad, because they cannot combine our baskets with the supplier's promotions.

## Clean room with templates {#sec-option-clean-room}

- Good, because approved analyses run on combined data and only checked results come out [@shr-handbook-11-3].
- Bad, because templates and output checks need review time, and a careless template can leak small groups.

## Synthetic basket data {#sec-option-synthetic}

- Good, because it is record-level without being real.
- Bad, because nobody yet knows whether synthetic baskets keep the patterns that matter, and near-copies of real records must be found and removed [@shr-handbook-11-4].

# More Information {#sec-more}

The test followed the motivated intruder approach of the UK Information Commissioner's guidance on anonymisation [@shr-ico]. The design of the outputs is examined in the threat model of the sharing design.
