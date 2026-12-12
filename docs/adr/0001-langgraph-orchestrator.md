# 0001: Orchestrate agents with LangGraph, hosted on containers

**Status:** Accepted
**Date:** 2026-12-12
**Applies to:** [Insurance underwriting desk](../reference-architectures/insurance-underwriting.md)

## Context

The underwriting flow has several steps, two of which run in parallel, one hard gate (sanctions) that must never be skipped, and a pause for a human decision. The same design must run on AWS and Azure.

## Options considered

1. A managed agent service (Bedrock AgentCore or Foundry Agent Service) with the flow defined in the service.
2. LangGraph, with the flow defined as an explicit graph in code, hosted on containers.
3. A general workflow engine (Step Functions or Durable Functions) calling models as steps.

## Decision

Option 2. The hard gate and the human pause are explicit edges in a graph that can be read, reviewed and tested. The code runs unchanged on either cloud.

## Consequences

- Easier: proving in a test that no path skips the sanctions gate; moving between clouds.
- Harder: we run the containers, scaling and checkpoint storage ourselves.
- Given up: some built in features of the managed services.

## When we would revisit this

If a client wants less to operate, host the same graph on a managed agent runtime. The graph code stays; only hosting changes.
