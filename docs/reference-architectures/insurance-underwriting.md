# Reference architecture: AI-assisted underwriting desk

!!! info "Status"
    Design complete. Its core patterns are implemented, with tests, in [specialty-insurance-ai-reference](https://github.com/Hass1966/specialty-insurance-ai-reference); see [reference implementations](../reference-implementations.md).

**Problem.** Specialty and commercial underwriters receive broker submissions as emails, slips, spreadsheets and loss runs. Much of their time goes on reading and re-keying rather than judgement.

**Outcome.** Underwriters spend their time on judgement. Measured by time to quote, submissions reviewed per underwriter, extraction accuracy and hit ratio.

**What the AI never does.** It never binds, quotes or declines. The underwriter decides, and the policy administration system enforces underwriting authority ([principle 1](../principles.md)).

## Overview

```mermaid
flowchart LR
    subgraph IN[Data in]
        A[Broker submissions<br/>slip, SOV, loss runs]
        B[Third party data<br/>geo, catastrophe, sanctions]
        C[Guidelines and binders<br/>indexed for RAG]
        D[Lakehouse<br/>past policies and claims]
    end
    subgraph CORE[Orchestrator core]
        O[Orchestrator<br/>LangGraph]
        I[2 Intake agent]
        S[3 Sanctions gate<br/>deterministic]
        AP[4 Appetite agent]
        E[5 Enrichment agent]
        T[6 Risk score and price tools]
        SU[7 Summary agent]
        GW[AI gateway]
    end
    subgraph OUT[Out to people and systems]
        W[8 Underwriter workbench]
        Q[Broker questions]
        WA[Write API to policy admin]
        L[Lakehouse and MI]
        EV[Evaluation set]
    end
    IN --> CORE --> OUT
```

Underneath every layer sit the platform services: identity per agent, guardrails, tracing, evaluation and cost per submission.

## Data flow: one submission in eight steps

1. **Arrive.** A broker sends a slip, a schedule of values and loss runs by email or through the portal. Raw files land unchanged in object storage and a "submission received" event is published.
2. **Extract.** The intake agent classifies each document and extracts one structured submission record aligned to the London market Core Data Record. Every field carries a confidence score and the page it came from.
3. **Validate.** Deterministic checks run first: schema validation, sanctions screening of the insured (a hard stop with no path around it), and redaction of personal data before text reaches a model.
4. **Plan.** The orchestrator runs the appetite check and enrichment in parallel. The appetite agent uses retrieval over underwriting guidelines and binder terms, citing the clause.
5. **Enrich.** The enrichment agent calls tools: geocoding, catastrophe exposure scores, prior loss history and company data.
6. **Score.** A trained risk model returns a triage score with its main reasons, and the actuarial rating engine returns a price indication. Both are tool calls ([principle 3](../principles.md)).
7. **Brief.** The summary agent writes the underwriter brief with a citation for every fact, the triage score, the appetite result, the gaps and draft questions for the broker.
8. **Decide.** The underwriter quotes, declines or refers. The decision goes through an idempotent write API to the policy administration system. Events feed the lakehouse; underwriter corrections feed the evaluation set.

```mermaid
sequenceDiagram
    participant B as Broker
    participant R as Raw store
    participant O as Orchestrator
    participant T as Tools
    participant U as Underwriter
    participant P as Policy admin
    B->>R: Submission documents
    R->>O: Submission received event
    O->>O: Extract record, sanctions gate
    par Appetite and enrichment
        O->>T: Retrieve guidelines
    and
        O->>T: Geocode, catastrophe, loss history
    end
    O->>T: Risk score and price indication
    O->>U: Brief with sources and gaps
    U->>P: Decision through write API
    P-->>U: Authority check result
```

## Components, services and libraries

### Data in

| Component | AWS | Azure | Python libraries | Store |
| --- | --- | --- | --- | --- |
| Broker email and portal | SES inbound to S3; CloudFront and API Gateway | Logic Apps on the shared mailbox; App Service or Static Web Apps | fastapi, pydantic, msgraph-sdk | Raw zone: versioned, write once |
| Document extraction | Textract; Bedrock multimodal model for unusual layouts | Document Intelligence; Foundry multimodal model | boto3, azure-ai-documentintelligence, pymupdf, docling, openpyxl, polars | Extracted zone (JSON per document) |
| Third party data | Amazon Location Service; vendor APIs as tools | Azure Maps; vendor APIs as tools | httpx, tenacity, geopandas, shapely, h3 | Redis cache with expiry |
| Guidelines and binders | Bedrock Knowledge Bases or own pipeline | AI Search with integrated vectorisation | llama-index, tiktoken | PostgreSQL with pgvector, OpenSearch or AI Search |
| Historical policies and claims | S3 lakehouse, Glue, Athena, or Databricks | Fabric OneLake or Databricks | pyspark, polars, duckdb | Delta or Iceberg tables |
| Event bus | EventBridge; MSK when volume needs Kafka | Event Grid, Service Bus; Event Hubs for Kafka volume | boto3, azure-servicebus, aiokafka | Events kept for replay |

### Orchestrator core

| Component | Responsibility | AWS | Azure | Python libraries |
| --- | --- | --- | --- | --- |
| Orchestrator | Plans steps, runs work in parallel, pauses for people, retries | LangGraph on ECS Fargate, or Bedrock AgentCore Runtime | LangGraph on Container Apps, or Foundry Agent Service | langgraph, langgraph-checkpoint-postgres |
| Intake agent | Structured extraction with confidence and source per field | Model on Bedrock with structured output | Model on Foundry with structured output | anthropic or openai SDK, pydantic |
| Appetite agent | Compares the risk with guidelines, citing the clause | Knowledge Bases retrieval plus a rerank model | AI Search hybrid search plus semantic ranker | llama-index |
| Enrichment agent | Calls third party and internal data tools | Tools behind an MCP server on Lambda or Fargate | Tools behind an MCP server on Functions or Container Apps | mcp, httpx |
| Summary agent | Brief with citations, gaps and broker questions | Bedrock with Guardrails | Foundry with AI Content Safety | jinja2 for versioned prompts |
| Sanctions gate | Hard stop on a sanctions match | Vendor screening API | Vendor screening API | httpx |
| Risk score tool | Triage score with reasons | SageMaker endpoint and model registry | Azure Machine Learning endpoint and registry | scikit-learn, lightgbm, shap, mlflow |
| Price indication tool | Calls the actuarial rating engine | API Gateway | API Management | httpx |
| AI gateway | Routing, limits, filters, cost per submission | LiteLLM on Fargate | API Management AI gateway policies | litellm |

### Out to people and systems

| Component | Responsibility | AWS | Azure | Store |
| --- | --- | --- | --- | --- |
| Underwriter workbench | Brief, sources, score and gaps; the decision | React on CloudFront; FastAPI on Fargate | React on Static Web Apps; FastAPI on Container Apps | PostgreSQL |
| Write API | Idempotent decision to policy admin, using an outbox table | API Gateway and Fargate; EventBridge Pipes | API Management and Functions; Service Bus | Outbox in PostgreSQL |
| Lakehouse and MI | Decisions and outcomes as data | Firehose, S3, Athena, QuickSight | Event Hubs, Fabric, Power BI | Delta or Iceberg |
| Audit trail | Who or what acted, with which inputs and versions | S3 Object Lock, CloudTrail | Immutable Blob storage, Azure Monitor | Write once log |
| Evaluation set | Underwriter corrections become labelled examples | S3 and PostgreSQL | Blob and PostgreSQL | Versioned with the code |

## Controls

| Risk | Control | Standard |
| --- | --- | --- |
| Agent takes an action it should not | No write tools except the governed write API; approval step in the graph | [Agent identity](../standards/agent-identity.md) |
| Wrong number in a brief | Numbers only from tool responses; evaluation test | [Evaluation](../standards/evaluation.md), [ADR 0003](../adr/0003-numbers-from-tools.md) |
| Prompt injection in a broker document | Retrieved and uploaded content treated as data; tools scoped per agent; output checks | [Secure AI](../standards/secure-ai.md) |
| Personal data sent to a model | Redaction before model calls; private endpoints; no training on submitted data | [Secure AI](../standards/secure-ai.md) |
| Quality drifts after go live | Online checks, underwriter corrections into the golden set | [Evaluation](../standards/evaluation.md) |
| Cannot explain a decision to a regulator | Full trace per submission, versions of prompt, model and index stored | [Observability](../standards/observability.md) |

## Delivery approach

Start with one class of business, for example property. Measure extraction accuracy against a few hundred past submissions before any underwriter sees an output. Then run the brief alongside underwriters in shadow mode, compare, and only then make it part of the workflow.

Decisions behind this design: [ADR 0001](../adr/0001-langgraph-orchestrator.md), [ADR 0002](../adr/0002-postgres-pgvector.md), [ADR 0003](../adr/0003-numbers-from-tools.md).
