# Reference architectures

Each reference architecture is a worked example: a real business problem, the outcome it is measured on, the design, the data flow, the cloud services and libraries on AWS and Azure, the controls, and how to deliver it safely. All of them apply the same [principles](../principles.md) and [standards](../standards/index.md).

| Industry | Reference architecture | Pattern | Status |
| --- | --- | --- | --- |
| Insurance | [Underwriting desk](insurance-underwriting.md) | Document extraction, RAG, multi-agent orchestration, human decision | Design complete |
| All | [Deployment on AWS and Azure](deployment.md) | Two zone deployment with private model access | Design complete |
| Insurance | Claims triage | Event driven intake, coverage RAG, fraud scoring, human gate | Planned |
| Banking | Subject access request search | High recall RAG over communications, full evidence trail | Planned |
| Banking | Contact centre assistant | RAG over customer records through event driven projections | Planned |

## Reusable patterns

The reference architectures are built from a small set of patterns, so a new use case usually starts by picking patterns rather than designing from nothing.

| Pattern | Use when | Used in |
| --- | --- | --- |
| Document extraction with confidence per field | Documents must become structured data | Underwriting desk |
| Retrieval with citations | Answers must come from, and point to, approved sources | Underwriting desk |
| Orchestrator with hard gates and approval steps | Several steps, some of them must never be skipped | Underwriting desk |
| Tools behind an MCP server | Agents need data or actions from other systems | Underwriting desk |
| Read from projections, write through one API | Agents must not load or bypass a system of record | Underwriting desk, deployment |
| AI gateway | More than one model, or cost and limits must be controlled | All |
