# Standards

Five standards apply to every LLM or agent application built on this playbook. Each requirement has an ID so a review, a test or a decision record can point at it.

**MUST** means a release is blocked without it. **SHOULD** means a team may depart from it with a decision record that explains why.

| Standard | The question it answers | Checked by |
| --- | --- | --- |
| [Prompt and context management](prompt-and-context.md) | Do we know exactly what the model saw, and can we reproduce it? | Code review, pipeline |
| [Agent identity and access](agent-identity.md) | Can every action be traced to a person or a named workload with the least privilege? | Architecture review, infrastructure tests |
| [Observability](observability.md) | Can we see every step, its cost and its latency? | Pipeline, runbook |
| [Evaluation](evaluation.md) | Do we know the system is good enough before each release, and after? | Pipeline release gate |
| [Secure AI](secure-ai.md) | Have we designed for prompt injection, data leakage and misuse? | Threat model, review |

Standards are written so they can be checked automatically wherever possible. A standard that only lives in a document will be bypassed; a standard the pipeline enforces will not.
