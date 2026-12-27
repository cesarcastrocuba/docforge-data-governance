---
title: "Threat Model: Basket Insights for a Supplier"
subtitle: "What could identify a customer in what we share, and what stops it"
doc_type: "threat-model"
system: "Supplier basket insights: monthly reports and clean room"
version: "1.1.0"
language: "en"
date: "2028-06-05"
diagram_style: classic
data:
  threats: "data/threats.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Privacy office"
  reviewers:
    - "Data platform team"
    - "Security architecture"
    - "Commerce data steward"
    - "Data protection officer"
  approvers:
    - "Commerce director"
  history:
    - version: "1.0.0"
      date: "2028-03-13"
      author: "Privacy office"
      changes: "Analysis of the design of decision record 0001, before go-live"
    - version: "1.1.0"
      date: "2028-06-05"
      author: "Privacy office"
      changes: "After the template of May: T-01 and T-03 rewritten; regions below the minimum merged in every output; review of new templates made a hard gate"
---

# Scope and Assets {#sec-scope_and_assets}

Decision record 0001 gives a large food supplier patterns, not people: monthly aggregated reports for standard questions and a clean room with three approved templates for promotion analysis [@shr-handbook-11-6]. This model asks what in that design could still identify a customer. It went live on 27 March 2028, seven weeks after the supplier's request [@shr-assumptions].

**Assets.** Baskets of about 4.6 million loyalty members under the pseudonymous analytics key; the link between that key and the enterprise identifier, which stays in the customer hub; and the trust of members who never agreed to share their baskets with a supplier [@shr-handbook-13-6].

**Whom we expect.** Not a criminal. A curious analyst at the supplier who wants to know more than the template shows, a careless template, and our own team under pressure to say yes.

<!-- standards -->

# Data-Flow Diagram {#sec-data_flow_diagram}

```diagram
type: dataflow
id: fig-flow
title: "Baskets in, patterns out"
alt: "The lakehouse sends baskets under the analytics key to the clean room and to the report job. The supplier loads its promotion calendar into the clean room and runs approved templates from the template store. The clean room checks every output against the minimum group and sends results to the supplier. The report job sends monthly tables to the supplier. The privacy office approves templates and reviews outputs. Outputs are stored in the output log."
elements:
  - {id: base, kind: store, label: "D1 Baskets (analytics key)", at: [1, 0]}
  - {id: rep, kind: process, label: "1. Monthly report job", at: [0, 1]}
  - {id: clean, kind: process, label: "2. Clean room", at: [1, 1]}
  - {id: templ, kind: store, label: "D2 Template store", at: [2, 2]}
  - {id: log, kind: store, label: "D3 Output log", at: [2, 1]}
  - {id: supp, kind: external, label: "Supplier", at: [0, 2]}
  - {id: priv, kind: external, label: "Privacy office", at: [2, 3]}
boundaries:
  - {id: room, label: "Retailer's clean room", contains: [clean, templ, log]}
relations:
  - {from: base, to: rep, label: "baskets"}
  - {from: base, to: clean, label: "baskets"}
  - {from: supp, to: clean, label: "calendar, run"}
  - {from: templ, to: clean, label: "approved template"}
  - {from: clean, to: supp, label: "checked results"}
  - {from: rep, to: supp, label: "monthly tables"}
  - {from: clean, to: log, label: "every output"}
  - {from: priv, to: templ, label: "approval"}
```

# Trust Boundaries {#sec-trust_boundaries}

The clean room runs in our platform. The supplier crosses the boundary twice: it brings in its calendar and takes out checked results. The report job sends it fixed monthly tables. Nothing else crosses [@shr-assumptions].

| Crossing | What crosses | Control |
| :--- | :--- | :--- |
| Supplier into the room | Promotion calendar; a request to run an approved template | Named accounts; no query console |
| Room to the supplier | Counts and rates per group | Minimum group of 50; suppression; log |
| Report job to the supplier | Monthly tables by region and segment | Fixed tables; minimum group of 50 |
| Hub to the lakehouse | Analytics key, never the enterprise identifier | Only the hub links the two |

: Boundary crossings [@shr-assumptions] {#tbl-crossings}

# Threats {#sec-threats}

Information disclosure dominates, as it should for a design whose purpose is to disclose a little. The levels are stated before the measures, and the last column after them.

<!-- threat-table -->

## The template of May {#sec-may}

In month two the supplier asked for a new template comparing two small regions. Its output would have shown groups of about 20 customers [@shr-handbook-11-6]. The output review caught it, and the regions were merged with their neighbours. Version 1.0 had said that new templates "should" be reviewed. They now cannot run without the privacy office's approval in the template store (T-03), and every output merges regions below the minimum before the check (T-01) [@shr-assumptions].

# Mitigations {#sec-mitigations}

- **A floor for every output.** A minimum group of 50 customers in every cell of every output, reports included [@shr-handbook-11-6].
- **No free queries.** Only templates, fixed by the privacy office, so that two outputs cannot be cut to differ by one small group (T-02) [@shr-handbook-11-5].
- **One key.** Baskets arrive under the analytics key, which the room replaces at once by a clean-room key derived from it and rotated each programme year, so that data loaded into the room in one programme year cannot be linked to data loaded in another, without touching the lakehouse. The derivation is keyed with a secret held by the retailer outside the room, so neither the provider nor the supplier can recompute it. The cost is utility: analyses cannot follow the same customers across programme years [@shr-assumptions].
- **Sensitive products out.** Products on the sensitive categories list never enter a template, so that a pattern cannot reveal health or religion (T-08) [@shr-assumptions].
- **Contract.** It bans re-identification attempts and onward sharing and gives audit rights [@shr-handbook-11-6].

# Residual Risk {#sec-residual_risk}

| Threat | What remains | Who bears it |
| :--- | :--- | :--- |
| T-02 | A patient analyst could combine outputs of different months to narrow a group. Logs make it visible, not impossible | Commerce director, advised by the data protection officer |
| T-07 | We cannot see what the supplier combines on its side; only the contract and the audit reach there | Commerce director |

: Accepted residual risks, reviewed each programme year [@shr-assumptions] {#tbl-residual}

# Assumptions {#sec-assumptions}

- The hub never publishes the enterprise identifier to the lakehouse.
- Fifty customers per group is enough for counts and rates of purchases. The figure is not a law; it is our threshold, chosen with the privacy office [@shr-assumptions].

# Validation {#sec-validation}

| Test | Result |
| :--- | :--- |
| Motivated intruder test of a pseudonymized extract, February 2028 | 14 of 50 baskets matched; extract rejected [@shr-handbook-11-6] |
| Review of every output, first ten weeks of the three-month review (ongoing) | One template stopped in May; regions merged [@shr-handbook-11-6] |
| Differencing test by the privacy office on the three templates, March 2028 | No group below 50 reachable by subtracting outputs [@shr-assumptions] |
| Data protection impact assessment by the privacy office, on the data protection officer's advice | Completed on 20 March 2028, before go-live [@shr-assumptions] |

: Tests and their results {#tbl-tests}
