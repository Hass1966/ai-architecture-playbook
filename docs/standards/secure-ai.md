# Secure AI

**Purpose.** Design for the threats that are specific to LLM and agent systems, alongside normal application security. The [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) is the checklist we start from.

**Principles:** [1](../principles.md), [4](../principles.md).

## Requirements

| ID | Level | Requirement |
| --- | --- | --- |
| SA-01 | MUST | A threat model exists for each use case and covers prompt injection (direct and indirect), data leakage, excessive agency and supply chain |
| SA-02 | MUST | Content from outside (broker documents, emails, web pages, retrieved text) is treated as data and can never grant an agent new tools or permissions |
| SA-03 | MUST | Personal data is identified and redacted or tokenised before model calls where the task allows |
| SA-04 | MUST | Models are reached through private endpoints and the AI gateway; no direct calls to public model endpoints from application code |
| SA-05 | MUST | Provider terms confirm prompts and outputs are not used for training, and data stays in the agreed region |
| SA-06 | MUST | Special category data (for example health data in life insurance) has its own data protection impact assessment before use |
| SA-07 | SHOULD | Input and output guardrails run on customer facing flows (content safety, topic limits, personal data checks) |
| SA-08 | SHOULD | Models, prompts, datasets and third party tools are recorded in an inventory with their owner and version |

## Why prompt injection is an architecture problem

It cannot be fully prevented by wording a prompt carefully. The defence is architectural: least privilege tools, untrusted content kept separate from instructions, approval steps on anything that matters, and output checks. If an injected instruction succeeds, the agent should still have nothing dangerous it is allowed to do.
