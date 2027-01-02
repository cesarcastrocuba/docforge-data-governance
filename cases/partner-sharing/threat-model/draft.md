# Threat Model: Basket Insights for a Supplier

*What could identify a customer in what we share, and what stops it*

2028-06-05
<a id="sec-scope_and_assets"></a>

# Scope and Assets

Decision record 0001 gives a large food supplier patterns, not people: monthly aggregated reports for standard questions and a clean room with three approved templates for promotion analysis [1]. This model asks what in that design could still identify a customer. It went live on 27 March 2028, seven weeks after the supplier's request [2].

**Assets.** Baskets of about 4.6 million loyalty members under the pseudonymous analytics key; the link between that key and the enterprise identifier, which stays in the customer hub; and the trust of members who never agreed to share their baskets with a supplier [3].

**Whom we expect.** Not a criminal. A curious analyst at the supplier who wants to know more than the template shows, a careless template, and our own team under pressure to say yes.

This document follows [STRIDE per element](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats) and [OWASP Threat Modeling Process](https://owasp.org/www-community/Threat_Modeling_Process). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-data_flow_diagram"></a>

# Data-Flow Diagram

<a id="fig-flow"></a>

![The lakehouse sends baskets under the analytics key to the clean room and to the report job. The supplier loads its promotion calendar into the clean room and runs approved templates from the template store. The clean room checks every output against the minimum group and sends results to the supplier. The report job sends monthly tables to the supplier. The privacy office approves templates and reviews outputs. Outputs are stored in the output log.](draft_files/diagram-1.svg)

Figure 1. Data flow diagram: Baskets in, patterns out

<a id="sec-trust_boundaries"></a>

# Trust Boundaries

The clean room runs in our platform. The supplier crosses the boundary twice: it brings in its calendar and takes out checked results. The report job sends it fixed monthly tables. Nothing else crosses [2].

<a id="tbl-crossings"></a>**Table 1.** Boundary crossings [2]

| Crossing | What crosses | Control |
| :--- | :--- | :--- |
| Supplier into the room | Promotion calendar; a request to run an approved template | Named accounts; no query console |
| Room to the supplier | Counts and rates per group | Minimum group of 50; suppression; log |
| Report job to the supplier | Monthly tables by region and segment | Fixed tables; minimum group of 50 |
| Hub to the lakehouse | Analytics key, never the enterprise identifier | Only the hub links the two |

<a id="sec-threats"></a>

# Threats

Information disclosure dominates, as it should for a design whose purpose is to disclose a little. The levels are stated before the measures, and the last column after them.

<a id="tbl-threats"></a>**Table 2.** Threats and computed risk

| ID | Element | STRIDE | Threat | Likelihood | Impact | Risk | Mitigation | Status | Residual |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| T-01 | 2. Clean room | I | A template returns results for groups small enough to single out a customer | Medium | High | High | Minimum group of 50 checked on every output; smaller cells suppressed; regions below the minimum merged with neighbours | Mitigated | Low |
| T-02 | 2. Clean room | I | Differencing: two allowed outputs subtracted from each other reveal a small group | Medium | High | High | Templates fixed by the privacy office; no free queries; overlapping filters in one template refused; outputs logged and compared | Mitigated | Medium |
| T-03 | D2 Template store | T | A new template is added without review and leaks what the approved three do not | Medium | High | High | New templates run only after the privacy office's review; template store writable by the data platform team only | Mitigated | Low |
| T-08 | D1 Baskets (analytics key) | I | Special categories are inferred from baskets (health or religion from products) | Medium | High | High | Products of the sensitive categories list excluded from every template; dietary segment based on opt-in only | Mitigated | Low |
| T-04 | Supplier | E | The supplier runs its own queries on the combined data | Low | High | Medium | Supplier can load its calendar and run approved templates; no query console; access by named accounts | Mitigated | Low |
| T-05 | D1 Baskets (analytics key) | I | Baskets loaded under an identifier that links back to a customer | Low | High | Medium | Only the pseudonymous analytics key is loaded; the enterprise identifier never leaves the hub; key rotated per programme year | Mitigated | Low |
| T-06 | 1. Monthly report job | I | An aggregated report row describes a rare combination (a small store and a rare speciality product) | Medium | Medium | Medium | Minimum group of 50 customers per cell; rare products grouped into their category below a threshold | Mitigated | Low |
| T-07 | Supplier | I | The supplier combines outputs with its own loyalty or panel data to re-identify | Low | High | Medium | Contract bans re-identification and onward sharing; audit rights; outputs are counts and rates only | partial | Medium |
| T-09 | 2. Clean room | R | The retailer cannot show later which outputs the supplier received | Low | Medium | Low | Every output stored with template, parameters and date for two years | Mitigated | Low |

<a id="sec-may"></a>

## The template of May

In month two the supplier asked for a new template comparing two small regions. Its output would have shown groups of about 20 customers [1]. The output review caught it, and the regions were merged with their neighbours. Version 1.0 had said that new templates "should" be reviewed. They now cannot run without the privacy office's approval in the template store (T-03), and every output merges regions below the minimum before the check (T-01) [2].

<a id="sec-mitigations"></a>

# Mitigations

- **A floor for every output.** A minimum group of 50 customers in every cell of every output, reports included [1].
- **No free queries.** Only templates, fixed by the privacy office, so that two outputs cannot be cut to differ by one small group (T-02) [4].
- **One key.** Baskets arrive under the analytics key, which the room replaces at once by a clean-room key derived from it and rotated each programme year, so that data loaded into the room in one programme year cannot be linked to data loaded in another, without touching the lakehouse. The derivation is keyed with a secret held by the retailer outside the room, so neither the provider nor the supplier can recompute it. The cost is utility: analyses cannot follow the same customers across programme years [2].
- **Sensitive products out.** Products on the sensitive categories list never enter a template, so that a pattern cannot reveal health or religion (T-08) [2].
- **Contract.** It bans re-identification attempts and onward sharing and gives audit rights [1].

<a id="sec-residual_risk"></a>

# Residual Risk

<a id="tbl-residual"></a>**Table 3.** Accepted residual risks, reviewed each programme year [2]

| Threat | What remains | Who bears it |
| :--- | :--- | :--- |
| T-02 | A patient analyst could combine outputs of different months to narrow a group. Logs make it visible, not impossible | Commerce director, advised by the data protection officer |
| T-07 | We cannot see what the supplier combines on its side; only the contract and the audit reach there | Commerce director |

<a id="sec-assumptions"></a>

# Assumptions

- The hub never publishes the enterprise identifier to the lakehouse.
- Fifty customers per group is enough for counts and rates of purchases. The figure is not a law; it is our threshold, chosen with the privacy office [2].

<a id="sec-validation"></a>

# Validation

<a id="tbl-tests"></a>**Table 4.** Tests and their results

| Test | Result |
| :--- | :--- |
| Motivated intruder test of a pseudonymized extract, February 2028 | 14 of 50 baskets matched; extract rejected [1] |
| Review of every output, first ten weeks of the three-month review (ongoing) | One template stopped in May; regions merged [1] |
| Differencing test by the privacy office on the three templates, March 2028 | No group below 50 reachable by subtracting outputs [2] |
| Data protection impact assessment by the privacy office, on the data protection officer's advice | Completed on 20 March 2028, before go-live [2] |

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 11.6: Worked Example — Sharing Basket Data with a Supplier*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch11-de-identification-and-obfuscation.qmd
2. DocForge data governance examples (2026). *Patterns, not people: illustrative assumptions (cases/partner-sharing/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 13.6: Worked Example — Moving Loyalty Data to a New Region*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch13-sovereignty-transfers-and-sharing.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Data Governance Handbook, Section 11.5: Privacy-Enhancing Technologies*. https://github.com/cesarcastrocuba/handbook-data-governance/blob/main/manuscript/chapters/ch11-de-identification-and-obfuscation.qmd
