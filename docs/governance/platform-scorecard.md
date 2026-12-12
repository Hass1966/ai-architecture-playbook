# Platform selection scorecard

Used when choosing a model platform or agent framework. Start from where the data and identity already live: moving data to follow a model is usually the expensive mistake.

| Criterion | Question | Weight |
| --- | --- | --- |
| Data residency and terms | Does data stay in the required region, and is it excluded from training? | High |
| Identity integration | Does it work with the organisation's identity provider and workload identities? | High |
| Private networking | Can every call stay on private endpoints? | High |
| Model choice | Can we use more than one model family and switch without rewriting? | Medium |
| Evaluation and guardrail tooling | Are evaluation, content safety and tracing built in or easy to add? | Medium |
| Operations | Who runs it, and what do they need to learn? | Medium |
| Cost model | Is cost predictable per transaction, and can it be capped? | Medium |
| Exit cost | What would it take to move away in two years? | Medium |

Score each option 1 to 5 per criterion, multiply by weight (High 3, Medium 2), and record the result and the reasoning in a [decision record](adr-template.md). The score informs the decision; it does not make it.
