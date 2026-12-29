---
title: "Incident Postmortem: Born on 1 January 1900"
subtitle: "How a placeholder birth date merged 2,300 strangers in the customer hub"
doc_type: "postmortem"
incident_id: "DGI-2027-04"
service: "Customer master data hub"
severity: "sev3"
status: "final"
authors:
  - "Master data team lead"
  - "Customer data steward"
date: "2027-12-03"
started: "2027-11-15T22:00:00+01:00"
detected: "2027-11-16T09:40:00+01:00"
mitigated: "2027-11-16T15:00:00+01:00"
resolved: "2027-11-24T06:00:00+01:00"
language: "en"
diagram_style: classic
data:
  timeline: "data/timeline.csv"
  actions: "data/actions.csv"
document_control:
  version: "1.0.0"
  status: "Final"
  owner: "Master data team lead"
  reviewers:
    - "Commerce director"
    - "Customer data stewards"
    - "Data protection officer"
  approvers:
    - "Data governance forum"
  history:
    - version: "1.0.0"
      date: "2027-12-03"
      author: "Master data team lead"
      changes: "Blameless review of the first cross-estate run"
---

# Summary {#sec-summary}

On 15 November 2027 the first matching run across both estates merged 2,300 accounts of unrelated customers of the acquired chain [@cus-handbook-8-6]. All of them had 1 January 1900 as their date of birth. The acquired chain had stored that date for every customer whose birth date it did not know. The probabilistic step of matching treated the placeholder as a real value. With a common surname and the same "birthday", strangers became one person [@cus-handbook-8-6].

The golden records had not left the hub. A steward found the clusters the next morning, publication was frozen and the run rolled back [@cus-assumptions]. Had the run published directly to the privacy tool, an access request could have returned another person's orders.

<!-- postmortem-metrics -->

<!-- standards -->

# Impact {#sec-impact}

- **Customers:** none. No golden record was published outside the hub's staging area [@cus-assumptions].
- **Privacy:** the go-live of the enterprise identifier for access and erasure requests moved from 22 to 29 November 2027.
- **People:** three days of the master data team and one day of each of two stewards [@cus-assumptions].
- **What it could have been:** an access request answered with the data of up to 60 strangers, which is a personal data breach to report within 72 hours under Article 33 of the GDPR unless it is unlikely to result in a risk to the people concerned [@cus-gdpr]. The merge in staging was itself recorded in the breach register as an integrity incident without notification, as Article 33(5) requires documentation of every breach [@cus-gdpr]. The data protection officer advised on 16 November that the incident was unlikely to result in a risk to the people concerned, because nothing had left staging, the commerce director decided not to notify, and the privacy office recorded it the same day [@cus-assumptions].

# Contributing Factors {#sec-contributing_factors}

- The test run used the first 50,000 acquired accounts loaded, which happened to be the newest ones, created after the acquired chain began to ask for birth dates [@cus-assumptions].
- The data architecture named date of birth as a matching attribute, with the loyalty system as its source of truth, and said nothing about invalid values.
- The hub had no limit on the size of a golden record.

# Root Causes {#sec-root_causes}

**Data was matched on before it was profiled.** The chapter on data quality asks for validity rules on critical data elements [@cus-handbook-7-2]. Date of birth was not yet treated as one, because it was not a critical element for any report. It became critical the moment it entered matching.

**A placeholder looks like a value.** A missing value is ignored by matching. A placeholder is a value, and a frequent one. In the acquired chain, about one account in nine carried it [@cus-assumptions].

# Trigger {#sec-trigger}

The full run over 7.2 million accounts on 15 November, the first one that included accounts the acquired chain had created before it asked for birth dates.

# Resolution {#sec-resolution}

The commerce director froze publication on 16 November, and the master data team rolled the run back the next day. A profile of every matching attribute found three placeholder dates and two placeholder phone numbers. Validity rules now treat all five as missing. The rerun on 24 November produced no golden record with more than eight accounts, and the largest ones were checked by hand [@cus-assumptions].

# Detection {#sec-detection}

A steward's personal habit was to sort the golden records by the number of linked accounts each morning. Sixty-one records had more than 20 accounts each. Detection depended on that habit; there was no automatic limit (MD-03) [@cus-assumptions].

# Action Items {#sec-action_items}

<!-- postmortem-actions -->

# Lessons Learned {#sec-lessons_learned}

## What went well {#sec-went_well}

- Consolidation left the sources unchanged, so a rollback of the hub undid everything.
- The privacy go-live waited for the hub, not the other way round.
- Publication outside the hub was gated by design: the run could write only to the staging area, so the false golden records reached no privacy request and no loyalty balance.

## What went wrong {#sec-went_wrong}

- The test sample was not representative of the oldest accounts.
- Nobody asked the acquired chain's former data team how it stored unknown values; two of them still worked in customer service.

## Where we got lucky {#sec-got_lucky}

- A steward happened to sort the golden records by size that morning, out of personal habit; that check will be part of the stewardship procedure by 17 December (MD-06) and is already backed by an automatic limit (MD-03).

**Profile data for defaults and placeholders before matching on them** [@cus-handbook-8-6].

# Timeline {#sec-timeline}

<!-- postmortem-timeline -->

# Supporting Information {#sec-supporting_information}

Steward ticket MDM-118, the hub's run logs, the profiling report of 22 November and tickets MDM-121 and MDM-122. Data architecture 1.0.1 of 24 November records their validity rules. The data protection impact assessment of 8 November is reviewed under Article 35(11) of the GDPR, because the risk of the processing changed with the placeholder finding (MD-07) [@cus-gdpr].
