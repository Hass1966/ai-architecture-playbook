# Evaluation

**Purpose.** Know that a system is good enough before every release, and keep knowing after it goes live.

**Principles:** [3](../principles.md), [5](../principles.md).

## What we measure

| Layer | Measures | Example for the underwriting desk |
| --- | --- | --- |
| Extraction | Field accuracy, by document type and field | Insured name, sum insured, locations from a schedule of values |
| Retrieval | Context recall (did we fetch the right passages) and context precision | Correct guideline clause found for the class and territory |
| Generation | Faithfulness (every claim supported by sources), relevance, citation correctness | Every statement in the brief traces to a page or tool result |
| Agent behaviour | Right tools called, hard gates never skipped, budgets respected | Sanctions gate runs on every submission |
| Business | Outcome measures agreed with the business owner | Time to quote, underwriter correction rate |

## Requirements

| ID | Level | Requirement |
| --- | --- | --- |
| EV-01 | MUST | Each use case has a golden set of labelled examples, versioned with the code |
| EV-02 | MUST | Any change to a prompt, model, retrieval index or tool runs the evaluation in the pipeline |
| EV-03 | MUST | Release thresholds are agreed with the business owner before go live and enforced by the pipeline |
| EV-04 | MUST | Every number in an output is checked against a tool response; an unsourced number fails the test |
| EV-05 | MUST | Every production failure is added to the golden set as a regression test |
| EV-06 | SHOULD | New releases run in shadow mode beside the current process before they affect any decision |
| EV-07 | SHOULD | Online checks sample live outputs for faithfulness and policy breaches |
| EV-08 | SHOULD | Human corrections in the workbench are captured as labelled examples |

## How we check

The release gate in the pipeline. A release that misses a threshold does not deploy, and the decision to override it is recorded with a named approver.

```mermaid
flowchart LR
    CH[Change] --> OFF[Offline evaluation<br/>golden set in CI]
    OFF --> GATE{Thresholds met?}
    GATE -- yes --> ROLL[Staged rollout<br/>shadow, then canary]
    GATE -- no --> CH
    ROLL --> PROD[Production tracing<br/>and online checks]
    PROD -- failures become tests --> GOLD[(Golden set)]
    GOLD --> OFF
```
