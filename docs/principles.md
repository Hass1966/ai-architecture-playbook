# Principles

Ten principles. Every standard, reference architecture and review question in this playbook traces back to at least one of them. When two principles conflict, the one higher in the list wins.

| # | Principle | Why | What it means in practice | How a review checks it |
| --- | --- | --- | --- | --- |
| 1 | **Agents recommend; systems of record decide** | Core systems (policy, claims, payments, lending) already enforce authority limits and business rules | An agent never binds, approves, declines or pays. It prepares, and a person or the system of record acts | No agent tool can write to a system of record except through the governed write API |
| 2 | **Humans approve what cannot be undone or what affects a customer** | Regulation (such as the FCA Consumer Duty) and plain good sense | Declines, payments above a threshold, vulnerable customer cases and anything irreversible pause for a named person | The workflow graph has an approval step on every such path |
| 3 | **Numbers come from tools, never from generated text** | Models produce plausible numbers, not correct ones | Prices, scores, limits, balances and dates come from a model, rating engine or record, stored with the response | Evaluation includes tests that fail if a number in the output has no tool source |
| 4 | **Every agent has its own identity and the least privilege that works** | Shared keys make every action untraceable | An agent acts either on behalf of a named user (token exchange) or as a named workload, never with a shared admin credential | Identity standard; no long lived secrets in code or configuration |
| 5 | **Trace every step; evaluate every change** | You cannot govern what you cannot see or measure | Every model call, retrieval and tool call is a span. Every change to a prompt, model or index runs the evaluation set before release | Observability and evaluation standards; the pipeline blocks a release that misses thresholds |
| 6 | **Fix the data before buying the AI** | Agentic AI amplifies whatever it is given, including broken processes and poor data | Start with the data foundations and the process owner, then add agents | Use case intake asks who owns the data and the process |
| 7 | **Keep raw inputs unchanged** | Extraction will improve; you want to rerun it and prove the gain | Documents and messages land in a versioned, write once store before anything reads them | Raw zone configuration is part of the reference architecture |
| 8 | **Keep portability where it is cheap** | Model and platform markets move faster than contracts | One internal gateway in front of all models, prompts and evaluation sets kept as our own assets, open protocols such as MCP for tools | Platform scorecard includes exit cost |
| 9 | **Measure cost per business outcome** | A cloud bill tells the business nothing; cost per submission, claim or case does | Token, compute and service costs are tagged to the business transaction | Gateway logs and cost tags report cost per outcome |
| 10 | **Make the low risk path the fast path** | Standards that slow teams down get bypassed | Teams that build on an approved pattern get a light review and templates; only novel or high risk work goes to the full review | Review process uses risk tiering |

## The principles in one sentence

> Agents prepare, people and systems of record decide, every action is traceable to someone, and every change is measured before it ships.
