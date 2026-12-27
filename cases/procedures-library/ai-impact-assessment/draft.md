---
title: "AI Impact Assessment: Opening the Procedures Library to the Store Assistant"
subtitle: "From 1,900 curated pages to 38,000 documents, after a pilot in 24 stores"
doc_type: "ai-impact-assessment"
system: "Store assistant with retrieval over the store procedures library"
assessment_id: "AIIA-019"
version: "1.2.0"
status: "Approved"
owner: "Head of store operations"
role: "both"
risk_class: "Not high-risk; transparency duty for systems that interact with people"
period: "1 June 2028 to 31 May 2029"
frequency: "Every store day; about 9,000 questions a week expected in all stores"
fria: "not-applicable"
decision: "conditional"
decided_by: "AI governance board, after the data gate of the data governance forum"
valid_until: "2029-05-31"
language: "en"
date: "2028-09-25"
diagram_style: classic
data:
  parties: "data/parties.csv"
  impacts: "data/impacts.csv"
  measures: "data/measures.csv"
document_control:
  version: "1.2.0"
  status: "Approved"
  owner: "Head of store operations"
  reviewers:
    - "Data protection officer"
    - "Steward of food safety"
    - "AI risk specialist"
    - "Works council"
  approvers:
    - "AI governance board"
  history:
    - version: "1.0.0"
      date: "2028-01-17"
      author: "Head of store operations"
      changes: "Assessment after the readiness gate; pilot in 24 stores approved from 7 February to 30 April 2028"
    - version: "1.1.0"
      date: "2028-05-22"
      author: "Head of store operations"
      changes: "Pilot results, the deletion test of February and the HR drafts of 22 March added; whole library approved from 1 June 2028 under five conditions"
    - version: "1.2.0"
      date: "2028-09-25"
      author: "Head of store operations"
      changes: "First review after three months in all stores: superseded procedure cited in early September, superseded versions excluded from the index; measures updated; conditions unchanged"
---

# Summary and Decision {#sec-summary_and_decision}

The store assistant has answered from about 1,900 curated pages since 2026 [@lib-assumptions]. The procedures library holds about 38,000 documents on food safety, returns, cash handling and safety at work [@lib-handbook-19-6]. Opening it would let staff find the current procedure in a minute, with a citation. It would also show every employee whatever the library holds, including what nobody meant to share.

**The benefit** is a correct procedure at the moment it is needed, and a library that improves because staff flag what is out of date. **The harms that matter** are a colleague's personal data in an answer, an outdated procedure followed as current, and a draft that reaches all staff through a wrong permission. The pilot met each of the last two once [@lib-assumptions].

**Decision of the AI governance board, 22 May 2028: approved for the whole library from 1 June 2028 until 31 May 2029, under five conditions** [@lib-handbook-19-6] [@lib-assumptions]:

1. Only documents in approved status, in folders on an allow-list curated by the stewards, enter the index, never whole drives, and none without an owner, a review date and the personal data scan.
2. Deletions reach the index within 24 hours, verified by a monthly test.
3. The 14 drives get a monthly permission review and an alert on any group that grants access to all staff.
4. A sample of 200 answers is checked for personal data every month.
5. Answers on food safety and safety at work show the cited step and link to the full procedure.

Training or tuning a model on the library is not part of this approval. It would need a new decision [@lib-handbook-19-6].

<!-- standards -->

<!-- impact-summary -->

# System and Intended Use {#sec-system_and_use}

The assistant answers employees' questions in the store app. It retrieves passages from the library, gives them to a language model under enterprise terms and shows the answer with its sources [@lib-handbook-19-1]. The design of the index, the permission sync and the passages is in the data architecture and data engineering cases. This assessment covers what the opening does to people.

@fig-gate shows the order that the data governance forum imposed in December 2027. Nothing reaches the indexer before the gate, and staff feedback returns to the owners of the documents.

```diagram
type: steps
id: fig-gate
title: "From the library to an answer"
alt: "Four steps in a row. The procedures library of about 38,000 documents passes a readiness gate for rights, personal data, currency and permissions. The indexer then builds passages with a freshness of 15 minutes. The store assistant answers with citations, and staff flags on outdated content go back to the stewards."
items:
  - {label: "Procedures library", text: "About 38,000 documents"}
  - {label: "Readiness gate", text: "Rights, personal data, currency, permissions"}
  - {label: "Indexer", text: "Freshness 15 minutes; deletions within 24 hours"}
  - {label: "Store assistant", text: "Answers with citations; flags go to stewards"}
```

It is **not intended** for customer questions, for decisions about employees, for human resources rules that are not published as procedures, or for any Confidential or Restricted content. We compared four options.

| Option | What it would bring | Assessment |
| :--- | :--- | :--- |
| Keep the 1,900 curated pages | No new exposure | Most questions stay unanswered; the help desk stays the main source |
| Better search in the folders, no AI | Simpler | Staff must still read long documents in the store |
| Index the whole library at once | Fastest | The AI team's first proposal; rejected before the scan |
| Readiness gate, pilot, then the whole library | Slower by about five months | Chosen, with the conditions of this assessment |

: Options considered [@lib-assumptions] {#tbl-options}

# Data and Model {#sec-data_and_model}

**Rights and purpose.** The forum confirmed that procedures are Internal data, written by the group for its staff. Grounding on them is allowed under the rules per class. Customer data is out of scope entirely [@lib-handbook-19-6]. The model is purchased and used under enterprise terms that exclude training on our content [@lib-handbook-19-1].

**Readiness.** The scan before indexing ran in December 2027 and January 2028. It found about 1,240 documents with personal data: staff rosters, incident reports with names and copies of complaint letters. Stewards excluded about 900 and redacted the rest. Every remaining document received an owner and a review date, and outdated versions were archived outside the indexed folders [@lib-handbook-19-6].

| Gate | Finding | Decision |
| :--- | :--- | :--- |
| Rights and purpose | Internal procedures; grounding only | Approved; training needs a new decision |
| Personal data | About 1,240 documents with personal data | About 900 excluded, the rest redacted |
| Currency | Many documents without review dates | Owner and review date for every document |
| Permissions | 31 folders shared with all staff | Broad grants removed before indexing |
| Deletion | No rule for index entries | Index entries deleted within 24 hours of source deletion |

: Gates for the procedures library [@lib-handbook-19-6] {#tbl-gates}

**Documentation.** One collection record lists the four topic areas, their owners, the readiness checks, the exclusions, the freshness target and a review date per document. A datasheet describes the evaluation set of 300 test questions with their sources [@lib-handbook-19-4]. In the pilot, 262 of the 300 questions were answered correctly with a correct citation, above the go-live threshold of 255 (85 %). Of the 38 others, 21 cited a document that had since been fixed [@lib-assumptions].

# Deployment Environment {#sec-deployment_environment}

The pilot ran from 7 February to 30 April 2028 in 24 stores of four countries. It answered about 1,050 questions a week [@lib-assumptions]. From 1 June the assistant serves all 220 stores. Procedures are written in the languages of the nine countries, and each answer is given in the language of the cited document.

The index inherits the Internal class and stays in a European region of the search service [@lib-handbook-19-6]. If the assistant is unavailable, staff use the folders, the printed binders and the help desk, as before.

# Affected Parties {#sec-affected_parties}

In April 2028 the team interviewed 18 employees of the pilot stores, two stewards and the works council [@lib-assumptions]. The employees cared most about one thing: whether the answer was current. One cashier said she trusted the assistant only because it showed the document. The works council asked whether the logs could be used to judge employees. They cannot: on 16 May 2028 the agreement with the works councils on employee data in analytics (EM-01 in the register of obligations) was extended to the assistant's logs, which may not be used to evaluate an employee (M-06) [@lib-assumptions].

<!-- affected-parties -->

# Benefits and Harms {#sec-benefits_and_harms}

Severity is judged from the position of the person. An outdated cooling temperature followed by one employee can make customers ill, so it is rated severe, although it has never happened [@lib-assumptions]. The matrix shows the harms before the measures.

<!-- impact-matrix -->

<!-- impact-table -->

## What the pilot showed {#sec-pilot}

Two events in the pilot changed this assessment.

**Deletion.** On 28 February the data protection officer, as part of the monitoring of the index, asked the content team to delete ten outdated procedures and asked the assistant about them every hour. Eight disappeared within 20 minutes. Two were still cited the next day, because a second copy of each sat in an archive folder that was also indexed. The archive folders were removed from the index scope [@lib-handbook-19-3].

**Drafts.** On 22 March, six weeks into the pilot, a store employee asked about holiday rules. The answer cited a draft of the human resources department on shift allowances that had not been announced. A group named "all staff, temporary" had been added months earlier to share one approved document. It gave every employee read access to the whole drive, with about 230 drafts. The permissions worked as designed. The drafts were removed within a day [@lib-handbook-19-6]. The review before indexing had looked for the built-in group of all employees, not for groups that contain everyone under another name [@lib-assumptions]. Condition 3 follows from it. So does the allow-list of condition 1: a whole drive brings its drafts with it [@lib-handbook-19-6].

# Failures and Foreseeable Misuse {#sec-failures_and_misuse}

| Failure or misuse | How it would happen | What stands against it |
| :--- | :--- | :--- |
| A wrong permission in the source | A group with everyone in it, under any name | Monthly review; alert on new groups (M-09) |
| A copy outlives its source | An archive or a duplicate folder inside the index scope | Scope excludes archives; monthly deletion test (M-04) |
| A document without an owner enters | A new folder created on an indexed drive | The indexer skips documents without owner and review date [@lib-assumptions] |
| The short answer replaces the procedure | Time pressure at the counter | Cited step and link on safety topics (M-08) |
| Another team wants the logs | "Who asked about leave?" | Access limited to operations and evaluation staff; no use to judge employees under the works agreement (M-06) |
| The library is used to tune a model | A team proposes it to improve answers | Not part of this approval; a new decision is needed |

: Failures and misuse considered [@lib-assumptions] {#tbl-failures}

# Human Oversight {#sec-human_oversight}

The assistant decides nothing about people. Oversight here means people who keep the sources true and people who check what the answers show.

| Who | What they watch | With what |
| :--- | :--- | :--- |
| Stewards of the four topic areas | Flags on outdated answers | The flag names the cited document; median six working days to fix in the pilot |
| Privacy operations lead of the privacy office | Personal data in answers | Monthly sample of 200 answers; results to the data protection officer, who monitors |
| Head of store operations | Permissions of the 14 drives | Monthly review and the alert |
| AI platform team | Deletion and freshness | Monthly deletion test; freshness monitor |

: Who oversees what [@lib-assumptions] {#tbl-oversight}

A steward can retire a document with one action, and it leaves the index within 24 hours. No one needs the AI team's agreement to do so [@lib-assumptions].

# Measures, Governance and Complaints {#sec-measures}

<!-- impact-measures -->

An employee who finds personal data or a draft in an answer reports it with the flag and the word "exposure". The report reaches the data protection officer and the owner of the drive on the same day. The document leaves the index first and is examined afterwards. Access and erasure requests from employees cover the index and the logs [@lib-handbook-19-2].

# Fundamental Rights {#sec-fundamental_rights}

Article 27 of the AI Act does not apply: the assistant is not high-risk and we are neither a public body nor a provider of public services. The rights at stake are the protection of personal data of employees and customers named in documents, and safe working conditions. The data protection impact assessment of January 2028 covers the processing of personal data in the index and the logs and is not repeated here [@lib-assumptions].

# Residual Impact and Approval {#sec-residual_impact}

What remains, in one sentence: **a document can still be wrong, shared too widely or out of date for some hours before a flag, a test or a review finds it** [@lib-handbook-19-6].

One harm stays serious after the measures: an outdated procedure on food safety or safety at work. The board accepted it until 31 May 2029, comparing it with today, where staff follow whatever version they find in a folder or remember.

# Monitoring and Review {#sec-monitoring_and_review}

| Assumption | Measure | Examine | Stop |
| :--- | :--- | :--- | :--- |
| No personal data in answers | Monthly sample of 200 answers | Any finding: the document leaves the index and is examined | A finding in two months running |
| Deletions reach the index | Monthly test of ten deletions | Any entry after 24 hours | Two or more |
| No broad permissions on the 14 drives | Monthly review and alert | Any new group for all staff | A group found by an employee before the review |
| Answers are current | Flags per thousand answers; documents past their review date | More than 5 per thousand; more than 2 % past date | A safety procedure cited after its review date |
| Safety answers are complete | Test questions on safety at work | Any incomplete answer | An incomplete safety answer found twice in a quarter |

: Assumptions, measures and values [@lib-assumptions] {#tbl-monitoring}

A stop on either of the last two rows suspends answers on food safety and safety at work: the assistant links to the procedure instead until the steward clears the cause. These stop values are our assumption, set because an outdated safety procedure is the one serious harm that remains [@lib-assumptions].

The assessment is repeated earlier if a new collection is added, if any Confidential content is proposed, or if anyone proposes to tune a model on the library.

## First review, September 2028 {#sec-first-review}

The first review took place on 25 September 2028, after three months in all stores. In early September the assistant had cited a superseded version of a cash handling procedure. The index rule excluded drafts, but a superseded version kept its approved status and stayed in the index. Superseded versions are now excluded, and they leave the index when the new version is approved (M-03). The failure is recorded as evidence for I-06. It touched no safety topic, so no stop value was reached, and the five conditions stand. The next review is in March 2029 [@lib-assumptions].
