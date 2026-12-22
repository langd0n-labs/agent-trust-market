# Lens: architecture

The concern: what are the parts of the system, who runs each part, and what
does each part trust?

## Questions

- Identity: who issues certificates, how are parent and child linked, and how
  is a revocation published? What must the identity provider supply, and
  what must this project build?
- Feedback: what is a feedback record? Who signs it, and what transaction
  does it refer to?
- Reputation: where are records kept, how is a score computed, and can anyone
  recompute it from the records?
- Query: how does a buying agent check a reputation at the moment it buys,
  and how fast must the answer be?
- Operation: is there one operator, a federation, or a public ledger? What
  happens when the operator fails or is wrong?
- Interfaces: how does this fit the agent protocols in use (MCP, A2A, agent
  cards)?

## Constraints

- Prefer a design where scores can be checked from signed records, not taken
  on trust from one operator.
- Keep identity and reputation separable, so the identity layer can change.

## Evidence standard

Name the component, its owner, and its failure mode for each design claim.
Mark a dependency on identity-provider behaviour that is not yet confirmed.
