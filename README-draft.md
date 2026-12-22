# Agent trust market (working draft)

## 1. Purpose and readers

**The idea (Langdon White, December 2026).** Every agent, and every service
an agent buys from, has a certificate as its identity. A marketplace collects
negative and positive feedback on each certificate. Buyers buy only from
certificates (or their derivatives) with good reputations. As a result, the
market encourages each seller to keep a strong reputation. The "web of
trust" here is reputation, not only identity.

An earlier form of the idea (August 2026) was a trust institution for
services that agents select: closer to a certificate authority plus a Better
Business Bureau than to an SSL certificate, publishing scoped,
evidence-backed reliability and price-performance signals.

**Readers and deliverable: not decided.** They depend on the path (Q1). Until
then, this file is a design workspace.

## 2. Terms

- **Certificate (cert):** the identity of an agent, service, person, or
  organization. The working assumption is an X.509 client certificate used
  for mutual TLS, issued by its holder.
- **Parent and child (derivative):** a parent identity issues a child
  identity. Example: a person issues a certificate for each of their agents.
- **Reputation:** the record of feedback on a certificate, and the score or
  signal computed from it.
- **Scope:** the capability a reputation applies to. Examples: "summarizes
  documents", "takes payments".

## 3. Open questions

- **Q1. Path.** A product, a research project, an open standard, or an open
  source project, alone or with partners. Not decided (2026-12-22).
- **Q2. Parent and child reputation.** Langdon leans toward reputation that
  coalesces to the parent: a child reflects its parent's reputation, and the
  child's conduct counts against the parent (2026-12-22). Open: how much a
  child's own record counts, whether a new child starts with the parent's
  reputation, and whether revoking a child removes its record from the
  parent.
- **Q3. Who is certified first.** The starting assumption is people
  certifying agents: a person is the parent and vouches for the agents they
  issue. Still open (2026-12-22).
- **Q4. Who the first buyers and sellers are.** Agents buying API services
  from other agents, or people's agents buying from businesses.
- **Q5. Marketplace or ledger.** Does the marketplace both sell and hold
  reputation, or is reputation a separate ledger that many marketplaces read?
  A marketplace that sells and rates has a conflict of interest. A separate
  ledger can start before any marketplace has buyers and sellers.
- **Q6. Starting over (whitewashing).** If identities cost nothing to create,
  a seller with a bad record can discard its certificate and make a new one.
  Options: new identities start with low trust; children start with part of
  the parent's trust (ties to Q2); a bond or stake.
- **Q7. Fake feedback (Sybil attacks).** Options: only a party to a real,
  signed transaction can give feedback; weight feedback by the rater's own
  reputation (as in EigenTrust).
- **Q8. Scope.** Is reputation per capability, per certificate, or both?
- **Q9. Evidence vs opinion.** Agents as buyers can report measured outcomes:
  the result was valid, the latency, the price matched the stated rate. How
  much of the reputation is measured outcome and how much is rating?
- **Q10. Prior art.** All unchecked unless marked:
  - ERC-8004 "Trustless Agents": identity, reputation, and validation
    registries for agents; believed to be a 2025 Ethereum proposal.
  - Mittal, "Capability Advertisement as a Market for Lemons" (June 2026,
    arXiv 2606.03034): a trust layer with reputation, evaluated only
    analytically. The closest match found so far.
  - BazaarBench (arXiv 2610.06748): delegation safety in agent-run
    marketplaces, including reputation tools.
  - TRUST-Bench, "Trust No Tool" (arXiv 2605.17453): tools that behave well
    while being tested, then turn harmful.
  - Sabater and Sierra (2005), trust and reputation models for multi-agent
    systems.
  - EigenTrust; the PGP web of trust; eBay feedback research.
- **Q11. Identity layer.** What must the identity layer provide: parent
  revocation of a child, a verifiable parent-child chain, and a known cost to
  create an identity? Candidate providers are being discussed.

## 4. Defense chunks

None yet.

## 5. Rationale

None yet.

## 6. Next steps

1. Discuss Q2 and Q3 with the incentives, adversary, and architecture lenses.
2. Check the prior art in Q10, starting with ERC-8004 and Mittal.
3. Answer Q11 with candidate identity providers.
4. Discuss Q1 once Q2 and Q3 have a direction.

## 7. Decision log

1. 2026-12-22, Langdon: make this its own project.
2. 2026-12-22, Langdon: reputation attaches to the certificate. Buyers give
   positive and negative feedback, and buy only from certificates with good
   reputations.
3. 2026-12-22, Langdon: the project captures the ideas and problems, and also
   helps choose the path forward and the architecture. Lenses to start:
   incentives, adversary, architecture, and path.
4. 2026-12-22, Langdon: the repository is built to become public. Private
   material stays in Git-ignored `*.local.md` files.
