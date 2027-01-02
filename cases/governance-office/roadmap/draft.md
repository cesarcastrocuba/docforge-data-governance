# Data Governance Roadmap: The First Year

*Five decisions that hurt, sixty owners and one short policy set*

2027-04-12
<a id="sec-context_and_drivers"></a>

# Context and Drivers

On 22 February 2027 the chief operating officer asked for a plan within six weeks [1]. Three events in one quarter had made the question urgent [2]:

- **Two figures for one thing.** The board saw two different numbers for active loyalty members, from two reports that both looked official.
- **A deadline we missed.** A data protection authority asked how long we keep order histories. Nobody could answer within its deadline.
- **A request we cannot decide.** The store assistant is about to search the whole procedures library. Nobody knows what else lies in the same shared drives, and no rule says who decides.

Each event is a decision that nobody had the right to take. This roadmap therefore starts from decisions and only then names roles. It is written for the executive committee, which approves the money and the first rules, and for the four domain owners, who will carry most of the work.

This document follows [TOGAF Standard, 10th Edition, ADM phases E and F](https://www.opengroup.org/togaf). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-baseline_architecture"></a>

# Baseline Architecture

A new chief data officer and two analysts interviewed 34 people in four weeks. They read incidents, audit findings and the privacy team's data inventory [2]. They scored us at level 1 to 2 on the components of the DCAM model [2].

<a id="tbl-baseline"></a>**Table 1.** The baseline in March 2027

| Area | What we found |
| :--- | :--- |
| Policy | One data policy from 2019; 46 pages of data rules in five documents [3] |
| Ownership | No data set has a named owner; most people answered "IT" when asked [1] |
| Classification | Three schemes that do not match: three levels, two levels and a list of record types [3] |
| Retention | No schedule; order histories kept "forever" by default [1] |
| Audit | Two open findings on retention and one on access reviews [3] |
| AI | No rule for documents or data that an assistant may read [2] |

The team listed eleven pain points with rough costs. The cost figures are bands, not estimates, and are kept in the assessment file [1].

<a id="sec-target_architecture"></a>

# Target Architecture

We will not design a structure first. We will write each pain point as a decision, find who should take it, and measure the first result [2].

<a id="tbl-decisions"></a>**Table 2.** The five first decisions [2]

| Pain point | Decision | Proposed owner | First measure |
| :--- | :--- | :--- | :--- |
| Two loyalty figures | Definition of active member | Commerce director | One published figure |
| Unknown order retention | Retention period for orders | Head of legal, with records manager | Data held beyond retention |
| Product data errors | Quality threshold for product attributes | Merchandising director | Returns caused by wrong data |
| Personal data in file shares | Handling rule per class for files | Data owners, advised by privacy | Share of files classified |
| Documents for assistants | Rule for documents exposed to AI | Data owners, with AI governance | Indexed documents with an owner |

The target at the end of the first year is minimum viable governance, and nothing more [2]:

- owners for the 60 most critical data sets;
- one data policy of at most three pages, with standards for the detail;
- one classification scheme of four levels;
- a glossary of the 40 most disputed terms;
- a dated interim retention rule until a schedule exists: existing periods are kept and no new store may keep data indefinitely;
- one data governance forum of the four domain owners, the chief data officer and the chief information security officer, with the data protection officer as an advisory, non-voting member who gives a recorded opinion.

<a id="fig-mvg"></a>

![Four levels from top to base. The data governance forum decides. Sixty critical data sets get owners. A short policy and a four-level classification set the rules. A glossary of 40 terms and an interim retention rule cover the basics.](draft_files/diagram-1.svg)

Figure 1. Pyramid diagram: Minimum viable governance, from the forum down

<a id="sec-gap_analysis"></a>

# Gap Analysis

<a id="tbl-gaps"></a>**Table 3.** Gaps to close

| Element | Today | End of the first year | How we close it |
| :--- | :--- | :--- | :--- |
| Owners | None | 60 named business owners | Default rule, then the forum, then the executive committee |
| Policy | 46 pages, 208 statements | One policy and standards with testable requirements | Inventory of statements, conflicts resolved, rewrite |
| Classification | Three schemes | One scheme, four levels | Classification standard |
| Definitions | Disputed in reports | 40 terms with an owner | Glossary, one domain at a time |
| Evidence | Assembled by hand for each audit | Most requirements evidenced from logs | Controls linked to requirements |

We assessed ourselves in four weeks instead of the six months a consultancy had proposed [4]. Three options were then discussed with the chief operating officer. A large programme with a consultancy would have produced a complete framework in a year and owners at the end. A policy-only approach would have been cheap and changed nothing. We chose the smallest set that takes real decisions within 100 days [1].

<a id="sec-transition_plateaus"></a>

# Transition Plateaus

<a id="tbl-plateaus"></a>**Table 4.** Three plateaus [1]

| Plateau | Ends | What is true then |
| :--- | :--- | :--- |
| First 100 days | 2027-07-21 | Forum meeting monthly; owners proposed for all 60 data sets; one loyalty figure; order retention answered |
| Six months | 2027-10-12 | Policy and standards published; contested owners decided or escalated; exception process live |
| First year | 2028-04-12 | Controls automated where the platform can check them; quality threshold for product data; file shares scanned |

<a id="sec-work_packages"></a>

# Work Packages

D packages take decisions, P packages write rules, Q and C packages make rules measurable. The table comes from `data/work_packages.csv`.

<a id="tbl-roadmap-packages"></a>**Table 5.** Work packages, in start order

| Work package | Plateau | Start | End | Depends on | Owner |
| :--- | :--- | :---: | :---: | :--- | :--- |
| D-01 — Data governance forum chartered and meeting monthly | First 100 days | 2027 Q2 | 2027 Q2 | — | Chief data officer |
| D-02 — Owners proposed for the 60 critical data sets by the default rule | First 100 days | 2027 Q2 | 2027 Q2 | D-01 | Data stewards |
| D-03 — Contested owners decided or escalated | Six months | 2027 Q2 | 2027 Q3 | D-02 | Data governance forum |
| D-04 — Definition of active loyalty member published as one figure | First 100 days | 2027 Q2 | 2027 Q2 | D-01 | Commerce director |
| D-05 — Immediate reply to the authority stating the interim rule; retention schedule for order data sent by July | First 100 days | 2027 Q2 | 2027 Q2 | — | Head of legal with records manager |
| P-01 — Data policy of three pages approved | Six months | 2027 Q2 | 2027 Q2 | D-01 | Chief data officer |
| P-02 — Eight standards with numbered requirements | Six months | 2027 Q2 | 2027 Q3 | P-01 | Standard owners |
| P-04 — Glossary of 40 disputed terms | Six months | 2027 Q2 | 2027 Q4 | D-02 | Data stewards |
| C-01 — Controls and automated evidence for the requirements | First year | 2027 Q3 | 2028 Q1 | P-02 | Data platform team |
| P-03 — Four-level classification replacing three schemes | Six months | 2027 Q3 | 2027 Q3 | P-01 | Data office |
| P-05 — Exception process with expiry dates | Six months | 2027 Q3 | 2027 Q3 | P-02 | Data office |
| Q-01 — Quality threshold for product attributes and supplier interface fix | First year | 2027 Q3 | 2028 Q1 | D-02 | Merchandising director |
| C-02 — Scan of file shares and shared drives for personal data | First year | 2027 Q4 | 2028 Q1 | P-03 | Data office with privacy office |

<a id="tbl-roadmap-timeline"></a>**Table 6.** Transition timeline

| ID | 2027 Q2 | 2027 Q3 | 2027 Q4 | 2028 Q1 |
| :--- | :---: | :---: | :---: | :---: |
| D-01 | ■ |  |  |  |
| D-02 | ■ |  |  |  |
| D-03 | ■ | ■ |  |  |
| D-04 | ■ |  |  |  |
| D-05 | ■ |  |  |  |
| P-01 | ■ |  |  |  |
| P-02 | ■ | ■ |  |  |
| P-04 | ■ | ■ | ■ |  |
| C-01 |  | ■ | ■ | ■ |
| P-03 |  | ■ |  |  |
| P-05 |  | ■ |  |  |
| Q-01 |  | ■ | ■ | ■ |
| C-02 |  |  | ■ | ■ |

The forum meets monthly for six months and afterwards only when decisions are pending [2].

<a id="sec-dependencies_and_risks"></a>

# Dependencies and Risks

<a id="tbl-risks"></a>**Table 7.** Dependencies and risks

| Risk | Sign | Response |
| :--- | :--- | :--- |
| The forum talks about itself | No decision recorded in a meeting | One decision on each agenda; the chief operating officer attends twice a year |
| Data sets shared by two domains stay unowned | Contested list does not shrink in a month | Escalation to the executive committee with a two-page paper |
| Standards demand what legacy systems cannot do | Exceptions requested in bulk | Scope and transition periods written into each standard |
| Domain owners delegate the role to IT | Steward is the system administrator | Owner must be able to change the process that creates the data |
| The interim rule keeps too much | Existing periods, some indefinite, stay until the schedule | Replaced by the retention schedule in the second year |

The largest dependency is time from the domain owners. We ask for four hours a month from each of them, and one to two days a week from each of about 25 stewards, who each cover several data sets of one domain [1].

<a id="sec-governance"></a>

# Governance

The chief data officer owns this roadmap and reports progress to the executive committee each quarter, in measures of outcome and not of activity: owned data sets, decisions taken, disputes closed [4]. The plan is revised after the six-month plateau. The data office has five people: the chief data officer, two analysts and two governance leads from the second quarter [1].

<a id="sec-references"></a>

# References

The method follows Sections 1.5 and 1.6 of the *Data Governance Handbook* [4] [2]. The assessment used the components of the DCAM model [4].

# References

1. DocForge data governance examples (2026). *Sixty owners and one policy set: illustrative assumptions (cases/governance-office/assumptions.yaml)*.
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 1.6: Worked Example — Scoping Governance for the Retailer*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch01-data-governance-foundations.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 4.6: Worked Example — The First Data Policy Set*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch04-policies-standards-and-controls.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 1.5: Maturity and Starting Points*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch01-data-governance-foundations.qmd
