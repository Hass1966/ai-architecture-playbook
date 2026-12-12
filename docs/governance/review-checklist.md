# Review checklist

Used on both routes. Each question links to the standard it checks. A "no" is not automatically a rejection, but it needs a decision record.

## Business and outcome

- [ ] The business owner and the measures of success are named
- [ ] What the AI never does is written down (for example: never approves, declines or pays)
- [ ] The process owner agrees the data and the process are ready ([principle 6](../principles.md))

## Architecture

- [ ] The design uses approved patterns, or the new pattern is explained
- [ ] Systems of record are written to only through a governed API (ID-04)
- [ ] Reads that could load a core system come from a projection or cache
- [ ] Every number in the output comes from a tool or record (EV-04)
- [ ] The design runs across two zones and degrades safely if the model is unavailable

## Identity and security

- [ ] Each agent has its own identity and only the tools it needs (ID-01, ID-03)
- [ ] No long lived secrets (ID-02)
- [ ] Approval steps exist for irreversible and customer affecting actions (ID-05)
- [ ] A threat model covers prompt injection, data leakage and excessive agency (SA-01)
- [ ] Personal data is redacted before model calls where possible (SA-03)

## Quality and operations

- [ ] A golden set exists and release thresholds are agreed (EV-01, EV-03)
- [ ] Every step is traced with model and prompt versions (OB-01, OB-02)
- [ ] Cost per business transaction is reported (OB-04)
- [ ] There is a tested way to switch the agent off (ID-08)
- [ ] A runbook says who is called and what they do when quality drops
