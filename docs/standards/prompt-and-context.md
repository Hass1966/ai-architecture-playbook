# Prompt and context management

**Purpose.** Most agent failures are context failures: the model was given the wrong instructions, stale documents or too much noise. This standard makes what the model sees deliberate, versioned and reproducible.

**Principles:** [5](../principles.md), [8](../principles.md).

## Requirements

| ID | Level | Requirement |
| --- | --- | --- |
| PC-01 | MUST | Prompts are stored as versioned templates in the repository, never as strings scattered through code |
| PC-02 | MUST | Every model call records the prompt template version, model ID and model version |
| PC-03 | MUST | Instructions and untrusted content (documents, emails, retrieved text, tool output) are kept in separate, labelled parts of the context |
| PC-04 | MUST | Outputs that feed another system use structured output against a schema and are validated before use |
| PC-05 | MUST | Retrieved passages carry their source (document, version, section) into the context so the answer can cite them |
| PC-06 | SHOULD | Context is assembled by one function per agent, so what goes into the window is visible in one place |
| PC-07 | SHOULD | Long running agents summarise or drop old context deliberately rather than letting the window fill |
| PC-08 | SHOULD | Long term memory records what is stored, for how long and who can see it, like any other personal data store |

## How we check

- Code review: no inline prompt strings outside the template folder (PC-01).
- Trace inspection: every model span has prompt version and model version attributes (PC-02).
- Contract tests: schema validation on every structured output (PC-04).
