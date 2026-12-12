# Observability

**Purpose.** We must be able to see what an agent did, why, how long it took and what it cost, for any single run and across all runs.

**Principles:** [5](../principles.md), [9](../principles.md).

## Requirements

| ID | Level | Requirement |
| --- | --- | --- |
| OB-01 | MUST | Every run has one trace. Each model call, retrieval, tool call and approval is a span within it |
| OB-02 | MUST | Model spans record model ID and version, prompt template version, input and output token counts, latency and cost |
| OB-03 | MUST | Retrieval spans record which documents and sections were returned |
| OB-04 | MUST | The business transaction ID (submission, claim, policy) is on every span, so cost and quality can be reported per transaction |
| OB-05 | MUST | Personal data is redacted or excluded from trace payloads unless a lawful basis and retention period are agreed |
| OB-06 | SHOULD | Instrumentation uses OpenTelemetry, following its generative AI semantic conventions, so traces can move between tools |
| OB-07 | SHOULD | Dashboards show per use case: volume, latency, error rate, cost per transaction and evaluation scores over time |
| OB-08 | SHOULD | Alerts fire on cost spikes, error rate, latency and a fall in online quality checks |

## How we check

- A pipeline test runs one synthetic transaction and asserts the trace contains the expected spans and attributes (OB-01 to OB-04).
- The runbook shows how to find a single transaction's full trace in under two minutes.
