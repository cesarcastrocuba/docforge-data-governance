# AI Impact Assessment: Opening the Procedures Library to the Store Assistant

*From 1,900 curated pages to 38,000 documents, after a pilot in 24 stores*

2028-09-25
<a id="sec-summary_and_decision"></a>

# Summary and Decision

The store assistant has answered from about 1,900 curated pages since 2026 [1]. The procedures library holds about 38,000 documents on food safety, returns, cash handling and safety at work [2]. Opening it would let staff find the current procedure in a minute, with a citation. It would also show every employee whatever the library holds, including what nobody meant to share.

**The benefit** is a correct procedure at the moment it is needed, and a library that improves because staff flag what is out of date. **The harms that matter** are a colleague's personal data in an answer, an outdated procedure followed as current, and a draft that reaches all staff through a wrong permission. The pilot met each of the last two once [1].

**Decision of the AI governance board, 22 May 2028: approved for the whole library from 1 June 2028 until 31 May 2029, under five conditions** [2] [1]:

1. Only documents in approved status, in folders on an allow-list curated by the stewards, enter the index, never whole drives, and none without an owner, a review date and the personal data scan.
2. Deletions reach the index within 24 hours, verified by a monthly test.
3. The 14 drives get a monthly permission review and an alert on any group that grants access to all staff.
4. A sample of 200 answers is checked for personal data every month.
5. Answers on food safety and safety at work show the cited step and link to the full procedure.

Training or tuning a model on the library is not part of this approval. It would need a new decision [2].

This document follows [ISO/IEC 42005:2025 (clause 6)](https://www.iso.org/standard/42005) and [Regulation (EU) 2024/1689 (AI Act), Article 27](https://eur-lex.europa.eu/eli/reg/2024/1689/oj). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="tbl-impact-summary"></a>**Table 1.** Benefits and harms by category

| Category | Benefits | Harms | Worst harm | After the measures |
| :--- | ---: | ---: | :--- | :--- |
| Opportunity | 1 | 0 | — | — |
| Fairness | 0 | 1 | Noticeable | Slight |
| Autonomy | 1 | 0 | — | — |
| Privacy | 0 | 4 | Serious | Noticeable |
| Health and safety | 1 | 2 | Severe | Serious |

<a id="sec-system_and_use"></a>

# System and Intended Use

The assistant answers employees' questions in the store app. It retrieves passages from the library, gives them to a language model under enterprise terms and shows the answer with its sources [3]. The design of the index, the permission sync and the passages is in the data architecture and data engineering cases. This assessment covers what the opening does to people.

[Figure 1](#fig-gate) shows the order that the data governance forum imposed in December 2027. Nothing reaches the indexer before the gate, and staff feedback returns to the owners of the documents.

<a id="fig-gate"></a>

![Four steps in a row. The procedures library of about 38,000 documents passes a readiness gate for rights, personal data, currency and permissions. The indexer then builds passages with a freshness of 15 minutes. The store assistant answers with citations, and staff flags on outdated content go back to the stewards.](draft_files/diagram-1.svg)

Figure 1. Steps diagram: From the library to an answer

It is **not intended** for customer questions, for decisions about employees, for human resources rules that are not published as procedures, or for any Confidential or Restricted content. We compared four options.

<a id="tbl-options"></a>**Table 2.** Options considered [1]

| Option | What it would bring | Assessment |
| :--- | :--- | :--- |
| Keep the 1,900 curated pages | No new exposure | Most questions stay unanswered; the help desk stays the main source |
| Better search in the folders, no AI | Simpler | Staff must still read long documents in the store |
| Index the whole library at once | Fastest | The AI team's first proposal; rejected before the scan |
| Readiness gate, pilot, then the whole library | Slower by about five months | Chosen, with the conditions of this assessment |

<a id="sec-data_and_model"></a>

# Data and Model

**Rights and purpose.** The forum confirmed that procedures are Internal data, written by the group for its staff. Grounding on them is allowed under the rules per class. Customer data is out of scope entirely [2]. The model is purchased and used under enterprise terms that exclude training on our content [3].

**Readiness.** The scan before indexing ran in December 2027 and January 2028. It found about 1,240 documents with personal data: staff rosters, incident reports with names and copies of complaint letters. Stewards excluded about 900 and redacted the rest. Every remaining document received an owner and a review date, and outdated versions were archived outside the indexed folders [2].

<a id="tbl-gates"></a>**Table 3.** Gates for the procedures library [2]

| Gate | Finding | Decision |
| :--- | :--- | :--- |
| Rights and purpose | Internal procedures; grounding only | Approved; training needs a new decision |
| Personal data | About 1,240 documents with personal data | About 900 excluded, the rest redacted |
| Currency | Many documents without review dates | Owner and review date for every document |
| Permissions | 31 folders shared with all staff | Broad grants removed before indexing |
| Deletion | No rule for index entries | Index entries deleted within 24 hours of source deletion |

**Documentation.** One collection record lists the four topic areas, their owners, the readiness checks, the exclusions, the freshness target and a review date per document. A datasheet describes the evaluation set of 300 test questions with their sources [4]. In the pilot, 262 of the 300 questions were answered correctly with a correct citation, above the go-live threshold of 255 (85 %). Of the 38 others, 21 cited a document that had since been fixed [1].

<a id="sec-deployment_environment"></a>

# Deployment Environment

The pilot ran from 7 February to 30 April 2028 in 24 stores of four countries. It answered about 1,050 questions a week [1]. From 1 June the assistant serves all 220 stores. Procedures are written in the languages of the nine countries, and each answer is given in the language of the cited document.

The index inherits the Internal class and stays in a European region of the search service [2]. If the assistant is unavailable, staff use the folders, the printed binders and the help desk, as before.

<a id="sec-affected_parties"></a>

# Affected Parties

In April 2028 the team interviewed 18 employees of the pilot stores, two stewards and the works council [1]. The employees cared most about one thing: whether the answer was current. One cashier said she trusted the assistant only because it showed the document. The works council asked whether the logs could be used to judge employees. They cannot: on 16 May 2028 the agreement with the works councils on employee data in analytics (EM-01 in the register of obligations) was extended to the assistant's logs, which may not be used to evaluate an employee (M-06) [1].

<a id="tbl-affected-parties"></a>**Table 4.** Affected parties

| ID | Group | Relation to the system | Size | Vulnerable | How it can object |
| :--- | :--- | :--- | :--- | :--- | :--- |
| P-01 | Store employees who ask the assistant | Uses the system | About 5,000 in 220 stores; 24 stores in the pilot | No | Flag an answer as outdated; the flag goes to the steward of the cited document |
| P-02 | Stewards of the four topic areas | Uses the system | Four stewards and their deputies | No | Retire or fix a document; ask the forum to exclude a folder |
| P-03 | Employees named in rosters and incident reports | Is assessed or addressed by it | Several hundred; found in about 1,240 documents by the scan | Yes | Data protection officer; access and erasure requests cover the index and the logs |
| P-04 | Customers named in copies of complaint letters | Is affected indirectly | Not counted; most letters sat in the returns area | No | Customer service; access requests cover the index |
| P-05 | Customers served on the basis of an answer | Is affected indirectly | Every customer of the stores | No | Complaint to the store; food safety incidents go to the steward of food safety |
| P-06 | Authors of draft and confidential documents | Is affected indirectly | Human resources and finance teams that keep drafts on the drives | No | Ask the forum to exclude a drive or a folder |
| P-07 | Staff without a work account | Cannot use it or is missing from its data | About 600 seasonal and agency staff each December | No | Store manager, printed binders and the help desk, which stays open |

<a id="sec-benefits_and_harms"></a>

# Benefits and Harms

Severity is judged from the position of the person. An outdated cooling temperature followed by one employee can make customers ill, so it is rated severe, although it has never happened [1]. The matrix shows the harms before the measures.

<a id="tbl-impact-matrix"></a>**Table 5.** Harms before the measures, by severity and likelihood

| Severity | Rare | Possible | Likely | Frequent |
| :--- | :---: | :---: | :---: | :---: |
| Severe | — | I-06 | — | — |
| Serious | — | I-05, I-10 | I-04, I-07 | — |
| Noticeable | — | — | I-08 | I-09 |
| Slight | — | — | — | — |

<a id="tbl-impacts"></a>**Table 6.** Impacts on people and society

| ID | Effect | Category | Parties | Impact | Severity | Likelihood | Evidence |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| I-06 | Harm | Health and safety | P-05, P-01 | An outdated procedure, such as an old cooling temperature, is given as current and followed | Severe | Possible | Many documents had no review date; two deleted procedures were still cited the next day in the February test; a superseded version cited in early September 2028 |
| I-04 | Harm | Privacy | P-03 | A colleague's name, shift or injury from a roster or an incident report appears in an answer to someone who never opened the folder | Serious | Likely | Scan before indexing: about 1,240 documents with personal data |
| I-05 | Harm | Privacy | P-04 | A customer's name and complaint from a copied letter is cited to store staff | Serious | Possible | Scan before indexing: complaint letters in the returns area |
| I-07 | Harm | Privacy | P-06, P-01 | Draft or confidential content reaches all staff through a permission set wrongly in the source | Serious | Likely | 31 folders shared with all staff in the posture scan; one HR draft cited on 22 March 2028, about 230 drafts reachable by all staff |
| I-10 | Harm | Health and safety | P-01, P-05 | An employee follows a short answer on a safety task without reading the procedure it cites | Serious | Possible | Two of 300 test questions on safety at work had a correct citation and an incomplete answer |
| I-08 | Harm | Privacy | P-01 | Employees type personal matters into prompts, such as sick leave or a dispute with a manager, and the logs keep them | Noticeable | Likely | About 2 % of pilot prompts held personal details in the April sample |
| I-09 | Harm | Fairness | P-07 | Seasonal and agency staff without a work account get slower answers than their colleagues | Noticeable | Frequent | About 600 such staff each December |
| I-01 | Benefit | Health and safety | P-01, P-05 | A store employee finds the current food safety or safety-at-work procedure in a minute, with a citation, instead of searching folders or waiting for the help desk | Serious | Likely | Pilot: help desk calls about procedures in the 24 stores fell by about a third |
| I-02 | Benefit | Autonomy | P-01 | Staff answer customers' questions on returns and payments themselves | Noticeable | Likely | Pilot interviews with 18 employees in April 2028 |
| I-03 | Benefit | Opportunity | P-02 | Outdated documents become visible through staff flags, and stewards fix or retire them | Noticeable | Frequent | Pilot: 410 flags, 140 documents fixed or retired |

<a id="sec-pilot"></a>

## What the pilot showed

Two events in the pilot changed this assessment.

**Deletion.** On 28 February the data protection officer, as part of the monitoring of the index, asked the content team to delete ten outdated procedures and asked the assistant about them every hour. Eight disappeared within 20 minutes. Two were still cited the next day, because a second copy of each sat in an archive folder that was also indexed. The archive folders were removed from the index scope [5].

**Drafts.** On 22 March, six weeks into the pilot, a store employee asked about holiday rules. The answer cited a draft of the human resources department on shift allowances that had not been announced. A group named "all staff, temporary" had been added months earlier to share one approved document. It gave every employee read access to the whole drive, with about 230 drafts. The permissions worked as designed. The drafts were removed within a day [2]. The review before indexing had looked for the built-in group of all employees, not for groups that contain everyone under another name [1]. Condition 3 follows from it. So does the allow-list of condition 1: a whole drive brings its drafts with it [2].

<a id="sec-failures_and_misuse"></a>

# Failures and Foreseeable Misuse

<a id="tbl-failures"></a>**Table 7.** Failures and misuse considered [1]

| Failure or misuse | How it would happen | What stands against it |
| :--- | :--- | :--- |
| A wrong permission in the source | A group with everyone in it, under any name | Monthly review; alert on new groups (M-09) |
| A copy outlives its source | An archive or a duplicate folder inside the index scope | Scope excludes archives; monthly deletion test (M-04) |
| A document without an owner enters | A new folder created on an indexed drive | The indexer skips documents without owner and review date [1] |
| The short answer replaces the procedure | Time pressure at the counter | Cited step and link on safety topics (M-08) |
| Another team wants the logs | "Who asked about leave?" | Access limited to operations and evaluation staff; no use to judge employees under the works agreement (M-06) |
| The library is used to tune a model | A team proposes it to improve answers | Not part of this approval; a new decision is needed |

<a id="sec-human_oversight"></a>

# Human Oversight

The assistant decides nothing about people. Oversight here means people who keep the sources true and people who check what the answers show.

<a id="tbl-oversight"></a>**Table 8.** Who oversees what [1]

| Who | What they watch | With what |
| :--- | :--- | :--- |
| Stewards of the four topic areas | Flags on outdated answers | The flag names the cited document; median six working days to fix in the pilot |
| Privacy operations lead of the privacy office | Personal data in answers | Monthly sample of 200 answers; results to the data protection officer, who monitors |
| Head of store operations | Permissions of the 14 drives | Monthly review and the alert |
| AI platform team | Deletion and freshness | Monthly deletion test; freshness monitor |

A steward can retire a document with one action, and it leaves the index within 24 hours. No one needs the AI team's agreement to do so [1].

<a id="sec-measures"></a>

# Measures, Governance and Complaints

<a id="tbl-impact-measures"></a>**Table 9.** Measures and their evidence

| ID | Measure | Kind | Impacts | Owner | Status | Due | Evidence |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| M-01 | Scan before indexing; about 900 documents with personal data excluded and the rest redacted | Avoid | I-04, I-05 | Stewards of the four topic areas | Tested | — | Scan of December 2027 and January 2028; rescan of the pilot drives in April 2028 found 3 new documents |
| M-02 | Permission review before indexing; broad grants on 31 folders removed | Technical | I-04, I-07 | Head of store operations | Tested | — | Posture scan repeated monthly; 0 folders shared with all staff in May 2028 |
| M-03 | An owner and a review date for every indexed document; only documents in approved status and in allow-listed folders indexed, never whole drives; outdated and superseded versions kept out of the index | Organisational | I-06 | Stewards of the four topic areas | In place | — | Collection record of 14 January 2028; superseded versions excluded since September 2028 |
| M-04 | Deletions reach the index with the 15-minute change feed, guaranteed within 24 hours by a nightly reconciliation; archive folders outside the index scope | Technical | I-06 | AI platform team lead | Tested | — | Deletion test of 28 February 2028 repeated monthly; 10 of 10 gone within 24 hours every month since April |
| M-05 | Flag 'outdated' on every answer, routed to the steward of the cited document | Human oversight | I-06, I-10 | Stewards of the four topic areas | In place | — | Pilot: 410 flags, median 6 working days to fix |
| M-06 | Prompts and answers kept 30 days for operations; de-identified samples kept one year for evaluation; access limited to operations and evaluation staff; no use to judge employees under the works agreement | Technical | I-08 | AI platform team lead | In place | — | Configuration check of 2 May 2028; agreement with the works councils extended to the assistant logs on 16 May 2028 |
| M-07 | Monthly sample of 200 answers checked for personal data; results reported to the data protection officer | Human oversight | I-04, I-05 | Privacy operations lead | Tested | — | February to August 2028: none found |
| M-08 | Answers on food safety and safety at work show the cited step and a link to the full procedure | Technical | I-06, I-10 | AI platform team lead | In place | — | Live in all stores since 1 June 2028 |
| M-09 | Monthly permission review of the 14 drives and an alert on any new group that grants access to all staff | Technical | I-07 | Head of store operations | In place | — | First review 24 April 2028; alert tested 9 May 2028 |
| M-10 | Printed binders of the 40 most used procedures in every store and the help desk kept open | Organisational | I-09 | Head of store operations | In place | — | Store visit checklist, May 2028 |

An employee who finds personal data or a draft in an answer reports it with the flag and the word "exposure". The report reaches the data protection officer and the owner of the drive on the same day. The document leaves the index first and is examined afterwards. Access and erasure requests from employees cover the index and the logs [6].

<a id="sec-fundamental_rights"></a>

# Fundamental Rights

Article 27 of the AI Act does not apply: the assistant is not high-risk and we are neither a public body nor a provider of public services. The rights at stake are the protection of personal data of employees and customers named in documents, and safe working conditions. The data protection impact assessment of January 2028 covers the processing of personal data in the index and the logs and is not repeated here [1].

<a id="sec-residual_impact"></a>

# Residual Impact and Approval

What remains, in one sentence: **a document can still be wrong, shared too widely or out of date for some hours before a flag, a test or a review finds it** [2].

One harm stays serious after the measures: an outdated procedure on food safety or safety at work. The board accepted it until 31 May 2029, comparing it with today, where staff follow whatever version they find in a folder or remember.

<a id="sec-monitoring_and_review"></a>

# Monitoring and Review

<a id="tbl-monitoring"></a>**Table 10.** Assumptions, measures and values [1]

| Assumption | Measure | Examine | Stop |
| :--- | :--- | :--- | :--- |
| No personal data in answers | Monthly sample of 200 answers | Any finding: the document leaves the index and is examined | A finding in two months running |
| Deletions reach the index | Monthly test of ten deletions | Any entry after 24 hours | Two or more |
| No broad permissions on the 14 drives | Monthly review and alert | Any new group for all staff | A group found by an employee before the review |
| Answers are current | Flags per thousand answers; documents past their review date | More than 5 per thousand; more than 2 % past date | A safety procedure cited after its review date |
| Safety answers are complete | Test questions on safety at work | Any incomplete answer | An incomplete safety answer found twice in a quarter |

A stop on either of the last two rows suspends answers on food safety and safety at work: the assistant links to the procedure instead until the steward clears the cause. These stop values are our assumption, set because an outdated safety procedure is the one serious harm that remains [1].

The assessment is repeated earlier if a new collection is added, if any Confidential content is proposed, or if anyone proposes to tune a model on the library.

<a id="sec-first-review"></a>

## First review, September 2028

The first review took place on 25 September 2028, after three months in all stores. In early September the assistant had cited a superseded version of a cash handling procedure. The index rule excluded drafts, but a superseded version kept its approved status and stayed in the index. Superseded versions are now excluded, and they leave the index when the new version is approved (M-03). The failure is recorded as evidence for I-06. It touched no safety topic, so no stop value was reached, and the five conditions stand. The next review is in March 2029 [1].

# References

1. DocForge data governance examples (2026). *Ready before the assistant reads, and before the inspector asks: illustrative assumptions (cases/procedures-library/assumptions.yaml)*.
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 19.6: Worked Example — Opening the Procedures Library to an Assistant*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch19-governing-data-for-ai.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 19.1: Rights to Use Data for Training and Grounding*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch19-governing-data-for-ai.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 19.4: Provenance and Data Documentation for Models*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch19-governing-data-for-ai.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 19.3: Indexes, Embeddings and Their Retention*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch19-governing-data-for-ai.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 19.2: Documents Exposed to Assistants*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch19-governing-data-for-ai.qmd
