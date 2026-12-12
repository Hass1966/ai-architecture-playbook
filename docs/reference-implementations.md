# Reference implementations

Working code that applies the principles and standards in this playbook. Each repository is my own code with synthetic data; none contains client code or client data.

| Repository | What it is | Patterns it demonstrates | Standards it shows in code |
| --- | --- | --- | --- |
| [specialty-insurance-ai-reference](https://github.com/Hass1966/specialty-insurance-ai-reference) | Agentic underwriting, RAG evaluation and event driven intake for a fictional specialty insurer | Orchestrator with hard gates and approval steps; retrieval with citations; tools behind an MCP server; idempotent intake with dead letters and replay | Agent identity and tool scopes, approval with delegated authority, audit and kill switch (ID); evaluation by layer with a CI gate (EV); grounded or replaced explanations (principle 3); a written postmortem from injected failure |
| [underwriting-copilot-llama](https://github.com/Hass1966/underwriting-copilot-llama) | A small triage assistant running locally: fine-tuned Llama for extraction, RAG for guidelines, rules for decisions | When to fine-tune, when to use RAG, and when neither should decide | Rules decide, the LLM explains (principle 1); citation checks (EV); structured output validation (PC-04) |
| [finopsmind-py](https://github.com/Hass1966/finopsmind-py) | Agentic technology cost platform (FinOps and TBM) built from MCP modules and supervised agents, deployable on AWS or Azure | MCP servers as module boundaries; supervisor agent over worker agents; one codebase, two clouds | Rules decide, the LLM explains (principle 3); named approver for high risk changes (ID-05); secrets in a separate security account (ID-02); cost per outcome (principle 9) |
| [fx-agent](https://github.com/Hass1966/fx-agent) | Event driven paper trading agent against a practice account, with full observability | Multi-agent workflow with LangGraph; ML models tracked in MLflow; RAG over central bank communications | Risk limits and kill switch (ID-07, ID-08); tracing, metrics and dashboards (OB) |

## How they relate to the reference architectures

The [insurance underwriting desk](reference-architectures/insurance-underwriting.md) is the target design at enterprise scale. `specialty-insurance-ai-reference` implements its core patterns in a form anyone can run and test, and `underwriting-copilot-llama` shows the same problem solved small and local.
