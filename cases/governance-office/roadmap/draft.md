---
title: "Data Governance Roadmap: The First Year"
subtitle: "Five decisions that hurt, sixty owners and one short policy set"
doc_type: "roadmap"
baseline: "A data policy from 2019 that nobody followed, no named owners, 46 pages of rules in five documents and maturity at level 1 to 2"
target: "Sixty critical data sets with owners, one policy and eight standards, and five decisions taken that people can see"
horizon: "2027-Q2 to 2028-Q1"
language: "en"
date: "2027-04-12"
diagram_style: classic
data:
  work_packages: "data/work_packages.csv"
document_control:
  version: "1.0.0"
  status: "Approved"
  owner: "Chief data officer"
  reviewers:
    - "Domain owners of Commerce, Merchandising, Supply Chain and Finance"
    - "Data protection officer"
    - "Chief information security officer"
    - "Head of internal audit"
  approvers:
    - "Executive committee (12 April 2027)"
  history:
    - version: "0.9.0"
      date: "2027-03-26"
      author: "Chief data officer"
      changes: "Assessment of 34 interviews; eleven pain points with rough costs"
    - version: "0.10.0"
      date: "2027-04-05"
      author: "Chief data officer"
      changes: "Five decisions first; glossary cut from 120 to 40 terms; interim retention rule added; sent to the executive committee"
    - version: "1.0.0"
      date: "2027-04-12"
      author: "Chief data officer"
      changes: "Approved by the executive committee without changes"
---

# Context and Drivers {#sec-context_and_drivers}

On 22 February 2027 the chief operating officer asked for a plan within six weeks [@gov-assumptions]. Three events in one quarter had made the question urgent [@gov-handbook-1-6]:

- **Two figures for one thing.** The board saw two different numbers for active loyalty members, from two reports that both looked official.
- **A deadline we missed.** A data protection authority asked how long we keep order histories. Nobody could answer within its deadline.
- **A request we cannot decide.** The store assistant is about to search the whole procedures library. Nobody knows what else lies in the same shared drives, and no rule says who decides.

Each event is a decision that nobody had the right to take. This roadmap therefore starts from decisions and only then names roles. It is written for the executive committee, which approves the money and the first rules, and for the four domain owners, who will carry most of the work.

<!-- standards -->

# Baseline Architecture {#sec-baseline_architecture}

A new chief data officer and two analysts interviewed 34 people in four weeks. They read incidents, audit findings and the privacy team's data inventory [@gov-handbook-1-6]. They scored us at level 1 to 2 on the components of the DCAM model [@gov-handbook-1-6].

| Area | What we found |
| :--- | :--- |
| Policy | One data policy from 2019; 46 pages of data rules in five documents [@gov-handbook-4-6] |
| Ownership | No data set has a named owner; most people answered "IT" when asked [@gov-assumptions] |
| Classification | Three schemes that do not match: three levels, two levels and a list of record types [@gov-handbook-4-6] |
| Retention | No schedule; order histories kept "forever" by default [@gov-assumptions] |
| Audit | Two open findings on retention and one on access reviews [@gov-handbook-4-6] |
| AI | No rule for documents or data that an assistant may read [@gov-handbook-1-6] |

: The baseline in March 2027 {#tbl-baseline}

The team listed eleven pain points with rough costs. The cost figures are bands, not estimates, and are kept in the assessment file [@gov-assumptions].

# Target Architecture {#sec-target_architecture}

We will not design a structure first. We will write each pain point as a decision, find who should take it, and measure the first result [@gov-handbook-1-6].

| Pain point | Decision | Proposed owner | First measure |
| :--- | :--- | :--- | :--- |
| Two loyalty figures | Definition of active member | Commerce director | One published figure |
| Unknown order retention | Retention period for orders | Head of legal, with records manager | Data held beyond retention |
| Product data errors | Quality threshold for product attributes | Merchandising director | Returns caused by wrong data |
| Personal data in file shares | Handling rule per class for files | Data owners, advised by privacy | Share of files classified |
| Documents for assistants | Rule for documents exposed to AI | Data owners, with AI governance | Indexed documents with an owner |

: The five first decisions [@gov-handbook-1-6] {#tbl-decisions}

The target at the end of the first year is minimum viable governance, and nothing more [@gov-handbook-1-6]:

- owners for the 60 most critical data sets;
- one data policy of at most three pages, with standards for the detail;
- one classification scheme of four levels;
- a glossary of the 40 most disputed terms;
- a dated interim retention rule until a schedule exists: existing periods are kept and no new store may keep data indefinitely;
- one data governance forum of the four domain owners, the chief data officer and the chief information security officer, with the data protection officer as an advisory, non-voting member who gives a recorded opinion.

```diagram
type: pyramid
id: fig-mvg
title: "Minimum viable governance, from the forum down"
alt: "Four levels from top to base. The data governance forum decides. Sixty critical data sets get owners. A short policy and a four-level classification set the rules. A glossary of 40 terms and an interim retention rule cover the basics."
items:
  - {label: "One forum", text: "Four domain owners, CDO, privacy, security"}
  - {label: "60 owners", text: "One per critical data set"}
  - {label: "Policy and classes", text: "Three pages; four levels"}
  - {label: "Basics", text: "40 terms; interim retention rule"}
```

# Gap Analysis {#sec-gap_analysis}

| Element | Today | End of the first year | How we close it |
| :--- | :--- | :--- | :--- |
| Owners | None | 60 named business owners | Default rule, then the forum, then the executive committee |
| Policy | 46 pages, 208 statements | One policy and standards with testable requirements | Inventory of statements, conflicts resolved, rewrite |
| Classification | Three schemes | One scheme, four levels | Classification standard |
| Definitions | Disputed in reports | 40 terms with an owner | Glossary, one domain at a time |
| Evidence | Assembled by hand for each audit | Most requirements evidenced from logs | Controls linked to requirements |

: Gaps to close {#tbl-gaps}

We assessed ourselves in four weeks instead of the six months a consultancy had proposed [@gov-handbook-1-5]. Three options were then discussed with the chief operating officer. A large programme with a consultancy would have produced a complete framework in a year and owners at the end. A policy-only approach would have been cheap and changed nothing. We chose the smallest set that takes real decisions within 100 days [@gov-assumptions].

# Transition Plateaus {#sec-transition_plateaus}

| Plateau | Ends | What is true then |
| :--- | :--- | :--- |
| First 100 days | 2027-07-21 | Forum meeting monthly; owners proposed for all 60 data sets; one loyalty figure; order retention answered |
| Six months | 2027-10-12 | Policy and standards published; contested owners decided or escalated; exception process live |
| First year | 2028-04-12 | Controls automated where the platform can check them; quality threshold for product data; file shares scanned |

: Three plateaus [@gov-assumptions] {#tbl-plateaus}

# Work Packages {#sec-work_packages}

D packages take decisions, P packages write rules, Q and C packages make rules measurable. The table comes from `data/work_packages.csv`.

<!-- roadmap-plan -->

The forum meets monthly for six months and afterwards only when decisions are pending [@gov-handbook-1-6].

# Dependencies and Risks {#sec-dependencies_and_risks}

| Risk | Sign | Response |
| :--- | :--- | :--- |
| The forum talks about itself | No decision recorded in a meeting | One decision on each agenda; the chief operating officer attends twice a year |
| Data sets shared by two domains stay unowned | Contested list does not shrink in a month | Escalation to the executive committee with a two-page paper |
| Standards demand what legacy systems cannot do | Exceptions requested in bulk | Scope and transition periods written into each standard |
| Domain owners delegate the role to IT | Steward is the system administrator | Owner must be able to change the process that creates the data |
| The interim rule keeps too much | Existing periods, some indefinite, stay until the schedule | Replaced by the retention schedule in the second year |

: Dependencies and risks {#tbl-risks}

The largest dependency is time from the domain owners. We ask for four hours a month from each of them, and one to two days a week from each of about 25 stewards, who each cover several data sets of one domain [@gov-assumptions].

# Governance {#sec-governance}

The chief data officer owns this roadmap and reports progress to the executive committee each quarter, in measures of outcome and not of activity: owned data sets, decisions taken, disputes closed [@gov-handbook-1-5]. The plan is revised after the six-month plateau. The data office has five people: the chief data officer, two analysts and two governance leads from the second quarter [@gov-assumptions].

# References {#sec-references}

The method follows Sections 1.5 and 1.6 of the *Data Governance Handbook* [@gov-handbook-1-5] [@gov-handbook-1-6]. The assessment used the components of the DCAM model [@gov-handbook-1-5].
