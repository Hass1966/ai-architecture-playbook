# Agent identity and access

**Purpose.** Every action an agent takes must be traceable to a person or a named workload, with the smallest permission that works.

**Principles:** [1](../principles.md), [2](../principles.md), [4](../principles.md).

## Two identity patterns

| Pattern | When | How |
| --- | --- | --- |
| **On behalf of a user** | An agent acts for a signed in person, such as a handler or underwriter | The user's token is exchanged for a narrow, short lived token scoped to one tool or API. The API checks both the scope and the user's own rights |
| **As itself** | An agent runs with no user, such as a nightly bordereaux check | The agent runs as a named workload identity (an IAM role or managed identity) with its own permissions. Credentials are short lived and issued by the platform |

```mermaid
flowchart LR
    U[User signs in] --> IDP[Identity provider<br/>user token]
    IDP --> AG[Agent exchanges token<br/>for a narrow one]
    AG --> API[Claims or policy API<br/>checks scope and user]
```

## Requirements

| ID | Level | Requirement |
| --- | --- | --- |
| ID-01 | MUST | No shared or admin credentials for agents. Each agent service has its own identity |
| ID-02 | MUST | No long lived secrets in code, images or configuration files. Credentials come from the platform's secret store or workload identity |
| ID-03 | MUST | Each agent can reach only the tools it needs. Tools are narrow, single purpose actions, not general database access |
| ID-04 | MUST | Write access to systems of record goes only through the governed write API, which enforces business rules and authority |
| ID-05 | MUST | Actions that are irreversible or affect a customer require an approval step by a named person |
| ID-06 | MUST | Every tool call logs the acting identity, and the user it acted for where there is one |
| ID-07 | SHOULD | Agents have budgets: maximum steps, maximum tool calls and maximum spend per run |
| ID-08 | SHOULD | There is a tested way to switch off an agent or a single tool without a redeployment |

## How we check

- Infrastructure tests assert each service has its own role or managed identity (ID-01).
- Secret scanning in the pipeline (ID-02).
- The review checklist confirms the tool list per agent and the approval steps in the workflow graph (ID-03, ID-05).
