---
title: "Architecture Review: The Loyalty Platform's New Operating Model"
subtitle: "Two new routes out of Europe for the data of 4.6 million members"
doc_type: "arch-review"
system: "Loyalty platform (software as a service)"
review_date: "2028-10-23"
reviewers:
  - "Lead reviewer (data governance office)"
  - "Data protection officer"
  - "Privacy office"
  - "Security architecture"
  - "Procurement"
scope: "The provider's announced move of analytics to a region on another continent and of second-level support outside the EEA"
method: "lightweight"
language: "en"
date: "2028-10-23"
diagram_style: classic
data:
  findings: "data/findings.csv"
  utility_tree: "data/utility-tree.csv"
document_control:
  version: "1.0.0"
  status: "Reviewed"
  owner: "Commerce director"
  reviewers:
    - "Loyalty manager"
    - "Head of legal"
  approvers:
    - "Commerce director"
  history:
    - version: "1.0.0"
      date: "2028-10-23"
      author: "Data governance office"
      changes: "Review and transfer impact assessment, seven weeks after the announcement was found"
---

# Executive Summary {#sec-executive_summary}

Our loyalty programme has about 4.6 million members. It runs on a provider's platform in a European region, and it is one of nineteen data sets at sovereignty level 3: European residency, support from EU staff only and customer-managed keys [@shr-handbook-13-6]. The provider announced a new operating model with three months' notice. Analytics would move to a region on another continent, and second-level support to a centre outside the European Economic Area. It offered standard contractual clauses and a short summary of its own assessment [@shr-handbook-13-6].

**Verdict: the change is not accepted as announced.** Analytics stays in the European region. Support from abroad is accepted only through a pseudonymized view. Six findings: one critical, three high, two medium. On the draft results, the provider agreed to the first two conditions on 20 October 2028, at a modest surcharge for the rest of the contract [@shr-handbook-13-6] [@shr-assumptions]. The four findings that need work stay open until their actions are done.

| Question the commerce director asked | Answer |
| :--- | :--- |
| Can we accept the clauses the provider offers? | Not for analytics: the clauses do not remove the destination's power to compel disclosure, and no technical measure fits the purpose (LR-01) |
| Can support move abroad? | Yes, with a pseudonymized view for most tickets and EU staff for the rest (LR-02, LR-03) |
| Do members need to be told? | Yes, the notice is revised to describe support from abroad with pseudonymized data |

<!-- standards -->

# Scope and Method {#sec-scope_and_method}

A lightweight review in the form of a transfer impact assessment. The privacy team and the provider mapped every route by which member data would leave the EEA, then assessed each route against the destination's law and the measures that could protect it [@shr-handbook-13-6]. The method follows the six steps of the European Data Protection Board's Recommendations 01/2020: know your transfers, identify the transfer tool, assess whether the tool is effective given the law and practice of the destination, adopt supplementary measures, take the procedural steps, and re-evaluate at appropriate intervals [@shr-edpb]. The assessment took seven weeks, from 4 September to 23 October 2028 [@shr-assumptions].

The commerce director, who owns the loyalty data, asked for a recommendation within eight weeks [@shr-handbook-13-6].

# Business Drivers {#sec-business_drivers}

The provider wants to use a new analytics service that exists only in its other region. For us the platform must keep running: points, offers and the app depend on it, and changing provider within three months is not possible.

# Architectural Approaches {#sec-architectural_approaches}

| Route | Data | Assessment | Decision |
| :--- | :--- | :--- | :--- |
| Nightly analytics | Purchase summaries, identifiers, segments for 4.6 M members | Clauses insufficient; no technical measure fits the purpose | Keep analytics in an EU region |
| Second-level support | About 2,000 profiles a month | Pseudonymized view answers most tickets | Allowed with pseudonymized view and logging |
| Escalated support | Clear profile for rare cases | Needs clear data | Only by EU staff under the existing model |

: The routes and the decisions [@shr-handbook-13-6] {#tbl-routes}

Encryption with keys held by us would block the analytics route: analytics needs record-level data in clear inside the service [@shr-handbook-13-6]. For support, a view with points balance, last transactions and preference flags, without name, address or e-mail, answers most tickets [@shr-handbook-13-6].

# Quality Attribute Utility Tree {#sec-quality_attribute_utility_tree}

<!-- utility-tree -->

# Findings {#sec-findings}

<!-- review-findings -->

<!-- review-summary -->

# Recommendations {#sec-recommendations}

1. Keep analytics in the European region and accept the surcharge for the rest of the contract.
2. Accept support from abroad only through the pseudonymized view, built by the provider within two months, with every view logged.
3. Require the provider to replace the ticketing sub-processor that refuses our breach-notice terms, for European customers [@shr-handbook-13-6].
4. Update the transfer register with two entries, each with this assessment, and the records of processing; revise the members' notice [@shr-handbook-13-6]. The analytics entry records that the route was assessed and refused: data categories, the destination, the reason, the decision to keep analytics in the European region and a review date, so that a later request starts from it [@shr-assumptions].
5. Test the export of the member base, so that the exit plan is a fact and not a clause.
6. Put a dated exception to level 3 for support from abroad through the pseudonymized view to the data governance forum, which approves it on the data protection officer's advice; the forum's decision is recorded with the exception's end date and reviewed each year [@shr-handbook-13-6].
7. Keep processor-to-processor standard contractual clauses (Module 3 of the clauses adopted by Commission Implementing Decision (EU) 2021/914 [@shr-scc]) between the provider and its support centre for the pseudonymized route, because pseudonymized data is still personal data [@shr-handbook-13-6].

Until the pseudonymized view is live and the ticketing sub-processor is replaced (LR-04 closed), second-level support stays with EU staff, whatever date the new operating model starts [@shr-assumptions].

# Action Plan {#sec-action_plan}

| Action | Owner | Due |
| :--- | :--- | :--- |
| Contract amendment for the European region | Procurement (responsible); commerce director (accountable) | 30 November 2028 |
| Pseudonymized support view live; logging checked | Loyalty manager | 19 December 2028 |
| Sub-processor replaced for European customers (LR-04); support from abroad starts only after this | Procurement | 29 December 2028 |
| Notice revised; register and records updated | Privacy office | 30 November 2028 |
| Full export tested and timed | Loyalty manager | 29 December 2028 |
| Exception for support from abroad approved by the forum on the data protection officer's advice; decision recorded; first annual review set | Data governance office | 30 November 2028 |

: Actions [@shr-assumptions] {#tbl-actions}

**How we nearly missed it.** The announcement reached us through the provider's newsletter, not through the contract's notice process. A loyalty manager found it by chance. Had she missed it, analytics would have moved on the announced date [@shr-handbook-13-6]. Procurement has since added the change notices of every level 3 service to the transfer register's watched mailbox (LR-05). **Leverage is highest before the change takes effect** [@shr-handbook-13-6].
