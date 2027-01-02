# Architecture Review: The Loyalty Platform's New Operating Model

*Two new routes out of Europe for the data of 4.6 million members*

2028-10-23
<a id="sec-executive_summary"></a>

# Executive Summary

Our loyalty programme has about 4.6 million members. It runs on a provider's platform in a European region, and it is one of nineteen data sets at sovereignty level 3: European residency, support from EU staff only and customer-managed keys [1]. The provider announced a new operating model with three months' notice. Analytics would move to a region on another continent, and second-level support to a centre outside the European Economic Area. It offered standard contractual clauses and a short summary of its own assessment [1].

**Verdict: the change is not accepted as announced.** Analytics stays in the European region. Support from abroad is accepted only through a pseudonymized view. Six findings: one critical, three high, two medium. On the draft results, the provider agreed to the first two conditions on 20 October 2028, at a modest surcharge for the rest of the contract [1] [2]. The four findings that need work stay open until their actions are done.

| Question the commerce director asked | Answer |
| :--- | :--- |
| Can we accept the clauses the provider offers? | Not for analytics: the clauses do not remove the destination's power to compel disclosure, and no technical measure fits the purpose (LR-01) |
| Can support move abroad? | Yes, with a pseudonymized view for most tickets and EU staff for the rest (LR-02, LR-03) |
| Do members need to be told? | Yes, the notice is revised to describe support from abroad with pseudonymized data |

This document follows [SEI Architecture Tradeoff Analysis Method (ATAM)](https://www.sei.cmu.edu/library/atam-method-for-architecture-evaluation/), ISO/IEC/IEEE 42010:2022 and [ISO/IEC 25010:2023](https://www.iso.org/standard/78176.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-scope_and_method"></a>

# Scope and Method

A lightweight review in the form of a transfer impact assessment. The privacy team and the provider mapped every route by which member data would leave the EEA, then assessed each route against the destination's law and the measures that could protect it [1]. The method follows the six steps of the European Data Protection Board's Recommendations 01/2020: know your transfers, identify the transfer tool, assess whether the tool is effective given the law and practice of the destination, adopt supplementary measures, take the procedural steps, and re-evaluate at appropriate intervals [3]. The assessment took seven weeks, from 4 September to 23 October 2028 [2].

The commerce director, who owns the loyalty data, asked for a recommendation within eight weeks [1].

<a id="sec-business_drivers"></a>

# Business Drivers

The provider wants to use a new analytics service that exists only in its other region. For us the platform must keep running: points, offers and the app depend on it, and changing provider within three months is not possible.

<a id="sec-architectural_approaches"></a>

# Architectural Approaches

<a id="tbl-routes"></a>**Table 2.** The routes and the decisions [1]

| Route | Data | Assessment | Decision |
| :--- | :--- | :--- | :--- |
| Nightly analytics | Purchase summaries, identifiers, segments for 4.6 M members | Clauses insufficient; no technical measure fits the purpose | Keep analytics in an EU region |
| Second-level support | About 2,000 profiles a month | Pseudonymized view answers most tickets | Allowed with pseudonymized view and logging |
| Escalated support | Clear profile for rare cases | Needs clear data | Only by EU staff under the existing model |

Encryption with keys held by us would block the analytics route: analytics needs record-level data in clear inside the service [1]. For support, a view with points balance, last transactions and preference flags, without name, address or e-mail, answers most tickets [1].

<a id="sec-quality_attribute_utility_tree"></a>

# Quality Attribute Utility Tree

<a id="tbl-review-utility-tree"></a>**Table 3.** Quality attribute utility tree

| Quality attribute | Refinement | ID | Scenario | Importance | Difficulty |
| :--- | :--- | :--- | :--- | :---: | :---: |
| **Security** | Residency | UT-01 | Purchase summaries of all members stay readable only inside the EEA under customer-managed keys | H | H |
|  | Support access | UT-02 | A support agent abroad answers a points question without seeing the member's name, address or e-mail | H | M |
|  | Breach notice | UT-04 | Every sub-processor notifies a breach to the provider within the contract's deadline | H | M |
|  | Accountability: change notice | UT-05 | A provider change to a level 3 service reaches the data owner on the day it is announced | H | L |
| **Functional suitability** | Escalations | UT-03 | A complex ticket that needs the clear profile is answered within two working days by EU staff | M | L |
| **Portability** | Exit | UT-06 | The full member base can be exported and loaded elsewhere within the time the exit plan states | M | M |

<a id="sec-findings"></a>

# Findings

<a id="tbl-review-findings"></a>**Table 4.** Architecture review findings

| ID | Title | Severity | Quality attribute | Status | Owner | Due | Recommendation |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| LR-01 | Nightly analytics would send purchase summaries of all 4.6 million members to a jurisdiction where authorities can compel disclosure from the provider | Critical | Security | Open | Commerce director (accountable); Procurement (responsible) | 2028-11-30 | Keep analytics in the provider's European region for the rest of the contract; accept the surcharge |
| LR-02 | Second-level support would open clear member profiles from outside the EEA | High | Security | Open | Loyalty manager | 2028-12-19 | Allow support from abroad only through a pseudonymized view with points, last transactions and preference flags, log every view |
| LR-04 | A ticketing sub-processor refuses the retailer's breach-notice terms | High | Security | Open | Procurement | 2028-12-29 | Ask the provider to replace the sub-processor for European customers |
| LR-05 | The change notice arrived by newsletter and not through the contract notice process | High | Security | Closed | Procurement | 2028-10-23 | Add the provider's change notices of every level 3 service to the transfer register's watched mailbox |
| LR-03 | Escalated tickets need clear profiles | Medium | Functional suitability | Accepted | Loyalty manager | 2028-12-29 | Route escalations to EU staff under the existing model |
| LR-06 | The exit plan's export of the member base has not been tested since the contract began | Medium | Portability | Open | Loyalty manager | 2028-12-29 | Run and time a full export to the retailer's platform; keep the keys with the retailer |

<a id="tbl-review-summary"></a>**Table 5.** Findings by severity and status

| Severity | Open | Accepted | Mitigated | Closed | Total | Share |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| Critical | 1 | 0 | 0 | 0 | 1 | 16.7% |
| High | 2 | 0 | 0 | 1 | 3 | 50.0% |
| Medium | 1 | 1 | 0 | 0 | 2 | 33.3% |
| Low | 0 | 0 | 0 | 0 | 0 | 0.0% |
| **Total** | **4** | **1** | **0** | **1** | **6** | **100.0%** |

<a id="sec-recommendations"></a>

# Recommendations

1. Keep analytics in the European region and accept the surcharge for the rest of the contract.
2. Accept support from abroad only through the pseudonymized view, built by the provider within two months, with every view logged.
3. Require the provider to replace the ticketing sub-processor that refuses our breach-notice terms, for European customers [1].
4. Update the transfer register with two entries, each with this assessment, and the records of processing; revise the members' notice [1]. The analytics entry records that the route was assessed and refused: data categories, the destination, the reason, the decision to keep analytics in the European region and a review date, so that a later request starts from it [2].
5. Test the export of the member base, so that the exit plan is a fact and not a clause.
6. Put a dated exception to level 3 for support from abroad through the pseudonymized view to the data governance forum, which approves it on the data protection officer's advice; the forum's decision is recorded with the exception's end date and reviewed each year [1].
7. Keep processor-to-processor standard contractual clauses (Module 3 of the clauses adopted by Commission Implementing Decision (EU) 2021/914 [4]) between the provider and its support centre for the pseudonymized route, because pseudonymized data is still personal data [1].

Until the pseudonymized view is live and the ticketing sub-processor is replaced (LR-04 closed), second-level support stays with EU staff, whatever date the new operating model starts [2].

<a id="sec-action_plan"></a>

# Action Plan

<a id="tbl-actions"></a>**Table 6.** Actions [2]

| Action | Owner | Due |
| :--- | :--- | :--- |
| Contract amendment for the European region | Procurement (responsible); commerce director (accountable) | 30 November 2028 |
| Pseudonymized support view live; logging checked | Loyalty manager | 19 December 2028 |
| Sub-processor replaced for European customers (LR-04); support from abroad starts only after this | Procurement | 29 December 2028 |
| Notice revised; register and records updated | Privacy office | 30 November 2028 |
| Full export tested and timed | Loyalty manager | 29 December 2028 |
| Exception for support from abroad approved by the forum on the data protection officer's advice; decision recorded; first annual review set | Data governance office | 30 November 2028 |

**How we nearly missed it.** The announcement reached us through the provider's newsletter, not through the contract's notice process. A loyalty manager found it by chance. Had she missed it, analytics would have moved on the announced date [1]. Procurement has since added the change notices of every level 3 service to the transfer register's watched mailbox (LR-05). **Leverage is highest before the change takes effect** [1].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 13.6: Worked Example — Moving Loyalty Data to a New Region*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch13-sovereignty-transfers-and-sharing.qmd
2. DocForge data governance examples (2026). *Patterns, not people: illustrative assumptions (cases/partner-sharing/assumptions.yaml)*.
3. European Data Protection Board (2021). *Recommendations 01/2020 on measures that supplement transfer tools to ensure compliance with the EU level of protection of personal data, version 2.0*. https://www.edpb.europa.eu/our-work-tools/our-documents/recommendations/recommendations-012020-measures-supplement-transfer_en
4. European Commission (2021). *Commission Implementing Decision (EU) 2021/914 on standard contractual clauses for the transfer of personal data to third countries*. https://eur-lex.europa.eu/eli/dec_impl/2021/914/oj
