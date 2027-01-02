# Incident Postmortem: Born on 1 January 1900

*How a placeholder birth date merged 2,300 strangers in the customer hub*

2027-12-03
<a id="sec-summary"></a>

# Summary

On 15 November 2027 the first matching run across both estates merged 2,300 accounts of unrelated customers of the acquired chain [1]. All of them had 1 January 1900 as their date of birth. The acquired chain had stored that date for every customer whose birth date it did not know. The probabilistic step of matching treated the placeholder as a real value. With a common surname and the same "birthday", strangers became one person [1].

The golden records had not left the hub. A steward found the clusters the next morning, publication was frozen and the run rolled back [2]. Had the run published directly to the privacy tool, an access request could have returned another person's orders.

<a id="tbl-postmortem-metrics"></a>**Table 1.** Incident metrics

| Metric | Interval | Duration |
| :--- | :--- | ---: |
| Time to detect | Started → Detected | 11h 40m |
| Time to mitigate | Detected → Mitigated | 5h 20m |
| Time to resolve | Mitigated → Resolved | 7d 15h |
| Total duration | Started → Resolved | 8d 8h |
| Impact duration | Started → Mitigated | 17h |

This document follows [Google SRE book, chapter 15 and appendix D](https://sre.google/sre-book/postmortem-culture/) and [The Site Reliability Workbook, chapter 10](https://sre.google/workbook/postmortem-culture/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-impact"></a>

# Impact

- **Customers:** none. No golden record was published outside the hub's staging area [2].
- **Privacy:** the go-live of the enterprise identifier for access and erasure requests moved from 22 to 29 November 2027.
- **People:** three days of the master data team and one day of each of two stewards [2].
- **What it could have been:** an access request answered with the data of up to 60 strangers, which is a personal data breach to report within 72 hours under Article 33 of the GDPR unless it is unlikely to result in a risk to the people concerned [3]. The merge in staging was itself recorded in the breach register as an integrity incident without notification, as Article 33(5) requires documentation of every breach [3]. The data protection officer advised on 16 November that the incident was unlikely to result in a risk to the people concerned, because nothing had left staging, the commerce director decided not to notify, and the privacy office recorded it the same day [2].

<a id="sec-contributing_factors"></a>

# Contributing Factors

- The test run used the first 50,000 acquired accounts loaded, which happened to be the newest ones, created after the acquired chain began to ask for birth dates [2].
- The data architecture named date of birth as a matching attribute, with the loyalty system as its source of truth, and said nothing about invalid values.
- The hub had no limit on the size of a golden record.

<a id="sec-root_causes"></a>

# Root Causes

**Data was matched on before it was profiled.** The chapter on data quality asks for validity rules on critical data elements [4]. Date of birth was not yet treated as one, because it was not a critical element for any report. It became critical the moment it entered matching.

**A placeholder looks like a value.** A missing value is ignored by matching. A placeholder is a value, and a frequent one. In the acquired chain, about one account in nine carried it [2].

<a id="sec-trigger"></a>

# Trigger

The full run over 7.2 million accounts on 15 November, the first one that included accounts the acquired chain had created before it asked for birth dates.

<a id="sec-resolution"></a>

# Resolution

The commerce director froze publication on 16 November, and the master data team rolled the run back the next day. A profile of every matching attribute found three placeholder dates and two placeholder phone numbers. Validity rules now treat all five as missing. The rerun on 24 November produced no golden record with more than eight accounts, and the largest ones were checked by hand [2].

<a id="sec-detection"></a>

# Detection

A steward's personal habit was to sort the golden records by the number of linked accounts each morning. Sixty-one records had more than 20 accounts each. Detection depended on that habit; there was no automatic limit (MD-03) [2].

<a id="sec-action_items"></a>

# Action Items

<a id="tbl-postmortem-actions"></a>**Table 2.** Action items

| ID and action | Priority and type |
| :--- | :--- |
| MD-01 · Profile every attribute used in matching for defaults and placeholders before each full run; verified by the profiling report attached to the run | P0 · Prevent |
| MD-02 · Reject 1900-01-01 and the other placeholder values as missing; verified by a test record with each value | P0 · Prevent |
| MD-03 · Stop publication automatically when any golden record links more than 20 accounts; verified by a planted cluster in the test run | P0 · Detect |
| MD-04 · Test runs use a sample drawn from every source and every value pattern, not the first accounts loaded; verified by the sampling report | P1 · Prevent |
| MD-06 · Add the daily check of golden records by number of linked accounts to the stewardship procedure, so it no longer depends on one steward's habit; verified by the procedure and the steward log | P1 · Detect |
| MD-07 · Review and update the data protection impact assessment of cross-estate matching for the placeholder risk, the validity rules and the size limit (GDPR Art. 35(11)); the data protection officer advises and the commerce director approves | P1 · Process |
| MD-05 · Record the acquired chain's placeholder values with the owner of the acquired chain's shop archive, the system of record for its account records, so that every reader of the archive treats them as missing | P2 · Mitigate |

<a id="tbl-postmortem-action-owners"></a>**Table 3.** Action ownership

| ID | Owner | Due | Status | Ticket |
| :--- | :--- | :--- | :--- | :--- |
| MD-01 | Master data team | 2027-11-24 | Done | MDM-121 |
| MD-02 | Master data team | 2027-11-24 | Done | MDM-122 |
| MD-03 | Master data team | 2027-11-30 | Done | MDM-125 |
| MD-04 | Master data team | 2028-01-31 | Open | MDM-127 |
| MD-06 | Customer data steward | 2027-12-17 | Open | MDM-131 |
| MD-07 | Commerce director | 2027-12-31 | Open | MDM-132 |
| MD-05 | Customer data steward | 2028-03-31 | Open | MDM-130 |

<a id="sec-lessons_learned"></a>

# Lessons Learned

<a id="sec-went_well"></a>

## What went well

- Consolidation left the sources unchanged, so a rollback of the hub undid everything.
- The privacy go-live waited for the hub, not the other way round.
- Publication outside the hub was gated by design: the run could write only to the staging area, so the false golden records reached no privacy request and no loyalty balance.

<a id="sec-went_wrong"></a>

## What went wrong

- The test sample was not representative of the oldest accounts.
- Nobody asked the acquired chain's former data team how it stored unknown values; two of them still worked in customer service.

<a id="sec-got_lucky"></a>

## Where we got lucky

- A steward happened to sort the golden records by size that morning, out of personal habit; that check will be part of the stewardship procedure by 17 December (MD-06) and is already backed by an automatic limit (MD-03).

**Profile data for defaults and placeholders before matching on them** [1].

<a id="sec-timeline"></a>

# Timeline

<a id="tbl-postmortem-timeline"></a>**Table 4.** Incident timeline

| Offset and time | Event | Source |
| :--- | :--- | :--- |
| -851:00 2027-10-11 11:00+01:00 | Data architecture 1.0.0 approved; matching keys include date of birth in the probabilistic step | Data architecture 1.0.0 |
| -517:00 2027-10-25 09:00+01:00 | Test run on a sample of 50000 acquired accounts; the sample held no placeholder birth date | Test record |
| -178:00 2027-11-08 12:00+01:00 | Data protection impact assessment of cross-estate matching approved by the commerce director on the data protection officer's advice | DPIA record |
| +0:00 22:00+01:00 | First cross-estate run starts over 7.2 million accounts | Hub run log |
| +4:40 2027-11-16 02:40+01:00 | Run ends; golden records published to the hub's staging area only | Hub run log |
| +11:40 2027-11-16 09:40+01:00 | A steward's morning check shows 61 golden records with more than 20 accounts each; all share 1 January 1900 as birth date | Steward ticket MDM-118 |
| +13:30 2027-11-16 11:30+01:00 | Master data team confirms 2300 accounts merged on name similarity and the placeholder date | Analysis notes |
| +17:00 2027-11-16 15:00+01:00 | Publication frozen; privacy go-live of 22 November postponed by one week | Decision of the commerce director |
| +19:30 2027-11-16 17:30+01:00 | Data protection officer advises; the commerce director decides not to notify; privacy office records the incident under Art. 33(5) | Breach register |
| +44:00 2027-11-17 18:00+01:00 | Run rolled back to the state before 15 November | Hub run log |
| +158:00 2027-11-22 12:00+01:00 | Profile of all matching attributes finds three placeholder dates and two placeholder phone numbers | Profiling report |
| +200:00 2027-11-24 06:00+01:00 | Rerun with validity rules; no golden record above eight accounts | Hub run log |
| +322:00 2027-11-29 08:00+01:00 | Enterprise identifier live for privacy requests | Release record |

<a id="sec-supporting_information"></a>

# Supporting Information

Steward ticket MDM-118, the hub's run logs, the profiling report of 22 November and tickets MDM-121 and MDM-122. Data architecture 1.0.1 of 24 November records their validity rules. The data protection impact assessment of 8 November is reviewed under Article 35(11) of the GDPR, because the risk of the processing changed with the placeholder finding (MD-07) [3].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 8.6: Worked Example — One Customer after the Acquisition*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch08-master-and-reference-data.qmd
2. DocForge data governance examples (2026). *One customer behind two accounts: illustrative assumptions (cases/one-customer/assumptions.yaml)*.
3. European Union (2016). *Regulation (EU) 2016/679 (General Data Protection Regulation)*. https://eur-lex.europa.eu/eli/reg/2016/679/oj
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 7.2: Rules, Thresholds and Critical Data Elements*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch07-data-quality-management.qmd
