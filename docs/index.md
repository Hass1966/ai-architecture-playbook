# AI Architecture Playbook

How I design, standardise and govern agentic AI in the enterprise: the principles I work from, reference architectures teams can start from, the standards every build should meet, and the review process that keeps it all honest.

It is written for regulated industries first (insurance and banking), because that is where the controls matter most and where most of my work has been. The principles, standards and governance apply to any industry; each reference architecture is a worked example for one industry.

This playbook is written for three readers:

- **Architects and delivery teams**, who need a tested starting point rather than a blank page.
- **Security, risk and data protection teams**, who need to see where the controls sit before anything reaches production.
- **Business leaders**, who need to know what the AI does, what it never does, and how quality is measured.

## What is here

| Section | What it gives you |
| --- | --- |
| [Principles](principles.md) | Ten rules every design decision traces back to |
| [Standards](standards/index.md) | What every LLM or agent application must do, and how we check it |
| [Governance](governance/review-process.md) | How a new AI use case moves from idea to production, and who decides |
| [Reference architectures](reference-architectures/index.md) | Worked designs by industry, with components, data flows, cloud services and libraries |
| [Reference implementations](reference-implementations.md) | Working code with tests that applies the patterns and standards |
| [Decision records](adr/index.md) | Why the reference architectures look the way they do, including what we gave up |

## The idea in one picture

```mermaid
flowchart LR
    P[Principles] --> S[Standards]
    S --> R[Reference architectures]
    R --> I[Reference implementation]
    I --> G[Governance and review]
    G -- lessons from production --> P
```

Principles shape the standards. The standards are applied in reference architectures. A reference implementation proves the architecture works, and the build pipeline checks the standards automatically. Reviews feed what we learn back into the principles.

## Scope and honesty

- Everything here is my own work and my own view. It is not the method of any employer or client.
- No client names, code or data appear anywhere. Examples use synthetic data and generic organisation types.
- Where a part of this playbook is a design that has not yet been built, it says so. The [roadmap](roadmap.md) shows what exists and what is next.

*Author: Hassan Shuman. Feedback and challenges are welcome through GitHub issues.*
