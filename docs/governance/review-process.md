# Architecture review process

**Aim.** Low risk work goes fast on the golden path; the review board spends its time on the risky few ([principle 10](../principles.md)).

```mermaid
flowchart LR
    UC[New AI use case] --> RISK{Low risk and<br/>on an approved pattern?}
    RISK -- yes --> GP[Golden path<br/>templates, light review]
    RISK -- no --> ARB[Full architecture review]
    GP --> DR[Decision record]
    ARB --> DR
    DR --> EG[Evaluation gate]
    EG --> PROD[Production]
    PROD -- lessons --> CAT[(Pattern catalogue)]
```

## Risk tiering

A use case is tiered at intake from five questions. Any "yes" in the high column sends it to the full review.

| Question | Low | High |
| --- | --- | --- |
| Does it affect a customer outcome or a regulated decision? | No, internal productivity only | Yes: pricing, eligibility, claims, credit, complaints |
| Can it act, or only advise? | Advises a person | Takes actions in other systems |
| What data does it use? | Internal, non personal | Personal, special category or confidential client data |
| Is it built on an approved pattern? | Yes, unchanged | New pattern or significant change |
| Who uses it? | Trained staff | Customers or brokers directly |

## The two routes

| | Golden path | Full review |
| --- | --- | --- |
| Who reviews | One architect from the platform team | Architecture review board with security, data protection, risk and the business owner |
| Input | Use case summary, pattern used, completed [checklist](review-checklist.md) | Above plus threat model, data protection impact assessment, design, decision records |
| Target time | Days | Two weeks |
| Output | Approval and a short decision record | Approval with conditions, or rejection with reasons, recorded as a decision record |

## Rules for the board

- Every decision is written as a [decision record](adr-template.md), including the options rejected and why.
- Conditions are specific and testable ("evaluation threshold X agreed with the business owner before go live"), not general advice.
- What production teaches goes back into the pattern catalogue, so the next team starts further ahead.
