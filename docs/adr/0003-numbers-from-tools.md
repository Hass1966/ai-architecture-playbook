# 0003: Numbers in outputs come from tools, never from generated text

**Status:** Accepted
**Date:** 2026-12-12
**Applies to:** all reference architectures ([principle 3](../principles.md))

## Context

Underwriter briefs, customer letters and case summaries contain numbers that people act on: sums insured, scores, prices, limits, excesses, dates. Language models produce plausible numbers that are sometimes wrong.

## Options considered

1. Let the model produce numbers and check a sample afterwards.
2. Let the model produce numbers, then validate them against source data before release.
3. Numbers only ever come from a tool response or a record; the model may place them in text but never compute or invent them.

## Decision

Option 3. Every number is fetched by a tool, stored with the tool response, and the evaluation suite fails any output containing a number with no tool source (EV-04).

## Consequences

- Easier: explaining any figure to an underwriter, an auditor or a regulator.
- Harder: more tools to build, and prompts must pass numbers through rather than ask for them.
- Given up: some fluency in free text summaries.

## When we would revisit this

Not expected. This is a principle, not a technology choice.
