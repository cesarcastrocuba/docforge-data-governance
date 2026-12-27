# DocForge data governance examples

Worked data governance cases from the *Data Governance Handbook*, each with the documents a data
governance office writes for it, built with
[DocForge](https://github.com/cesarcastrocuba/docforge) and its architecture, security and AI packs.

Every case happens in the handbook's reference retailer, Quillmere Retail Group, the same
fictitious company as the
[enterprise](https://github.com/cesarcastrocuba/docforge-enterprise-architecture),
[security architecture](https://github.com/cesarcastrocuba/docforge-security-architecture) and
[AI governance](https://github.com/cesarcastrocuba/docforge-enterprise-ai-governance)
examples, so the documents of one case are the context of the next.

The library has a case site for each of its handbooks.
Architecture: [enterprise architecture](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/), [solutions architecture](https://cesarcastrocuba.github.io/docforge-solutions-architecture/) and [software architecture](https://cesarcastrocuba.github.io/docforge-software-architecture/).
Security: [security architecture](https://cesarcastrocuba.github.io/docforge-security-architecture/), [secure software delivery](https://cesarcastrocuba.github.io/docforge-secure-software-delivery/) and [detection and response](https://cesarcastrocuba.github.io/docforge-detection-response/).
AI: [AI governance](https://cesarcastrocuba.github.io/docforge-enterprise-ai-governance/), [AI systems architecture](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/) and [AI software engineering](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/).
Data: data governance (this site), [data architecture](https://cesarcastrocuba.github.io/docforge-data-architecture/) and [data engineering](https://cesarcastrocuba.github.io/docforge-data-engineering/).
The [library](https://cesarcastrocuba.github.io/handbooks-hub/) lists the handbooks and their cases.

## Cases

The repository holds six cases:

| Case | The question | Documents |
| --- | --- | --- |
| [Sixty owners and one policy set](cases/governance-office/case.md) | Who owns the data that matters, which rules apply to it, and how does a retailer that never governed data start without a bureaucracy? | Roadmap, operating model, principles, presentation |
| [Twelve million files and one retention schedule](cases/files-and-retention/case.md) | How long may the retailer keep each kind of data, and how does it make its systems delete by that rule, holds first? | Gap analysis, migration plan, risk register, presentation |
| [One customer behind two accounts](cases/one-customer/case.md) | How can the retailer know which accounts belong to the same person, use that for privacy first and loyalty second, and keep the profile from becoming a new risk? | Architecture decision record, data architecture, postmortem |
| [Patterns, not people](cases/partner-sharing/case.md) | How can outside parties learn from customers' data without receiving the people behind it, and how does the retailer know it cannot be traced back? | Architecture decision record, threat model, architecture review |
| [Which data can we recover, and with which keys?](cases/recovery-and-keys/case.md) | Which data must the retailer be able to recover, how fast, and how does it prove that every copy can be read with a key it still has? | Technology standards, continuity plan, presentation |
| [Ready before the assistant reads, and before the inspector asks](cases/procedures-library/case.md) | How does the retailer open 38,000 documents to an assistant safely, and show at any moment which obligations apply to its data and the evidence that each is met? | AI impact assessment, control matrix, risk register, presentation |
