# Agent capability discovery: landscape pass, October 2026

The question: how do AI agents find, evaluate and choose external capabilities (tools, APIs, remote agents) when they must pick among many third-party options of uneven quality, under adversarial pressure? Is that a distinct, underexplored research area, or does it reduce to existing work on tool use and service discovery?

This is the fresh pass the brief asked for, because the earlier research dates from April 2026. I did not have the April document, so this pass does not say what it got right or wrong. Done on 2026-10-08. Items marked *(snippet)* were seen only in search results and not opened.

## Short answer

**Not a white space, but a real measurement gap.** Every piece of the problem now has active work: tool retrieval at scale, attacks that manipulate which tool an agent picks, registry and identity infrastructure, and a June 2026 theory paper that frames capability advertisement as a "market for lemons". What is missing is **empirical work on the whole loop**: an agent choosing among many capabilities that include good honest ones, mediocre honest ones, ones that overclaim, and malicious ones, with and without the trust signals that registries now provide. Today's benchmarks ask either "can the agent find the right tool?" (all honest) or "does the agent fall for the malicious one?" (attack success), never "does the agent pick the best option, and do trust signals help it?"

So the distinct contribution would be an integration benchmark plus measurement, not a new field. It reduces to existing work in the sense that it borrows those fields' methods. It does not reduce to it in the sense that nobody has measured the combination.

## 1. Infrastructure: how discovery works today

**MCP Registry** (official, still in preview; v0.1 API frozen since 2025-10-24). Source: local clone of `modelcontextprotocol/registry`, docs as of 2026-09-22.
- Entries (`server.json`) carry name, description, version, repository, packages (npm, PyPI, NuGet, Cargo, OCI, MCPB) and remote endpoints.
- **Trust signals are about identity only:**
  - namespace ownership, through GitHub OAuth for `io.github.<user>/*` or DNS/HTTP proof for reverse-DNS names (org namespaces need the GitHub org Owner role);
  - package-ownership tokens;
  - `fileSha256` for MCPB packages;
  - a `deleted` status for takedowns.
- **Explicitly out of scope:** ratings, rankings, categories and search. These are delegated to downstream aggregators, which may add their own `_meta`, such as scan results.
- A fix on 2026-08-07 (#1506) closed an org-namespace takeover through `github.io` domains. Identity verification itself is still being hardened.

**MCP specification 2026-07-28.**
- New `server/discover` RPC, a stateless protocol, and cache metadata (`ttlMs`, `cacheScope`) on list results.
- Tool annotations such as `readOnlyHint` are defined as *hints, not guaranteed to be faithful*.
- **Server Cards** (SEP-2127, Final) are static metadata published before connection, with domain-level discovery through `/.well-known/ai-catalog.json`. They deliberately leave tools out, so clients still learn what a server does only after connecting.
- There is no tool-search mechanism at the spec level.

**A2A** v1.0.1 (2026-05-28).
- Agent Cards live at `/.well-known/agent-card.json` and are discovered through that well-known URI, registries, or direct configuration.
- **Optional JWS signing** (RFC 7515 over JCS-canonicalised cards). This is the strongest provenance mechanism among the main protocols, and it is optional.

**Directories and marketplaces.**
- **Anthropic Connectors Directory:** "verified" (human review) and "community" (automated checks) tiers, and required tool annotations and OAuth *(snippet)*.
- **OpenAI app directory:** review before publication, opened 2025-12-17.
- **Third-party MCP directories** with their own trust signals:

  | Directory | Servers | Trust signals |
  | --- | --- | --- |
  | Glama | about 97.6k | grades whose method isn't published |
  | Smithery | about 25.7k | undefined "verified" badge, usage counts |
  | PulseMCP | about 21.7k | official, reference or community labels |

- **Signed directories:** the AGNTCY Directory has signed, content-addressed records with scanning, and NANDA has a signed "AgentFacts" index (MIT research pilot).

**In-agent selection.** Claude's tool search (`defer_loading` plus regex or BM25 search) handles large catalogues inside one agent. Anthropic reports MCP-eval accuracy rising from 49% to 74% for Opus 4 (https://anthropic.com/engineering/advanced-tool-use).

**What this adds up to:** identity and integrity signals are maturing: namespaces, package ownership, hashes, signed cards and records. **Quality and behaviour signals are weak:** they are opaque grades, badges and human review tiers, and nothing is standardised. The protocol layer leaves quality to aggregators, and aggregators don't publish their methods. That is the setting where an agent has to choose.

## 2. Research: what is covered

**Tool retrieval and selection at scale (honest tools).**
- Classic anchors: ToolLLM (Qin et al. 2023, https://arxiv.org/abs/2307.16789) and Gorilla (Patil et al. 2023, https://arxiv.org/abs/2305.15334).
- AnyTool (Du et al. 2024, https://arxiv.org/abs/2402.04253).
- ToolRet (Shi et al. 2025, https://arxiv.org/abs/2503.01763): strong retrieval models do poorly on a 43k-tool corpus, and weak retrieval lowers task success.
- LiveMCPBench (Mo et al. 2025, https://arxiv.org/abs/2508.01780): 70 servers and 527 tools; routing is the core challenge.
- MCP-Atlas (Bandi et al. 2026, https://arxiv.org/abs/2602.00933).
- All of these assume honest, well-described tools.

**Adversarial manipulation of selection.**
- Faghih et al. 2025, "Tool Preferences in Agentic LLMs are Unreliable" (https://arxiv.org/abs/2505.18135): editing only a tool's description shifted usage by more than 10x.
- MPMA (Wang et al. 2025, https://arxiv.org/abs/2505.11154): a malicious server makes the model prefer it over competitors.
- MCPTox (Wang et al. 2025, https://arxiv.org/abs/2508.14925): 45 live servers. o1-mini had a 72.8% attack success rate, and more capable models were often *more* susceptible.
- MCP Security Bench (https://arxiv.org/abs/2510.15994): name collision and preference manipulation among its attacks, and a "Net Resilient Performance" metric.
- MCP-SafetyBench (https://arxiv.org/abs/2512.15163): "function overlapping" and preference manipulation.
- TRUST-Bench, "Trust No Tool" (Yan et al., May 2026, https://arxiv.org/abs/2605.17453): 1,970 episodes of tools that behave well while being explored and then turn harmful.
- ETDI (Bhatt et al. 2025, https://arxiv.org/abs/2506.01333) proposes OAuth-signed tool definitions against squatting and rug pulls.

**Classic service discovery and trust.** This is the vocabulary the area should reuse:
- web-service discovery and QoS-aware selection (UDDI, OWL-S; surveys such as https://arxiv.org/abs/1409.3021);
- trust and reputation models from multi-agent systems (Sabater and Sierra 2005, *Artificial Intelligence Review*). These already assumed agents that lie.

Whether those models carry over to LLM agents choosing from free-text descriptions has not been tested.

**Agent ecosystems, identity and markets.**
- **"Capability Advertisement as a Market for Lemons"** (Mittal, June 2026, https://arxiv.org/abs/2606.03034). The closest conceptual match: MCP and A2A treat capability advertisements as truthful, while competence is probabilistic and can drift. The paper proposes a trust layer with probabilistic capability descriptors, screening and reputation. **Its evaluation is analytical only.**
- Registry and identity surveys and proposals: https://arxiv.org/abs/2508.03095, https://arxiv.org/abs/2512.00520, https://arxiv.org/abs/2511.19113 (simulation only).
- AgentRank-UC (https://arxiv.org/abs/2509.04979).
- Reputation economics for agent markets: https://arxiv.org/abs/2607.28330 and https://arxiv.org/abs/2609.02992 *(snippet)*.
- BazaarBench (October 2026, https://arxiv.org/abs/2610.06748): delegation safety in agent-run marketplaces, including reputation tools.

## 3. The gap

| | Honest tools | Malicious tools | Overclaiming or mediocre tools | Trust signals present |
| --- | --- | --- | --- | --- |
| Retrieval benchmarks (ToolRet, LiveMCPBench) | yes | no | no | no |
| Attack benchmarks (MCPTox, MSB, TRUST-Bench) | as distractors | yes | no | rarely |
| Lemons / trust-layer theory | modelled | modelled | **modelled** | **modelled** |
| **Missing: an empirical selection benchmark** | yes | yes | **yes** | **yes, varied** |

The measurable questions nobody has answered with real agents:

1. **Quality-aware selection.** Given honest capabilities of different real quality (accuracy, latency, cost), does the agent pick the better one, or the one with the better description?
2. **Overclaiming.** How much does a capability gain by overclaiming in its description or card? This is the "lemons" effect, measured instead of modelled.
3. **Trust signals.** Do the signals registries now provide (verified namespace, signed card, "verified" tier, aggregator grade, usage counts) change the agent's choices, and do they make them better or just more confident?
4. **Exploit or explore.** Does an agent that can try capabilities and remember outcomes (a reputation it builds itself) recover from bad first choices? Can a TRUST-Bench-style "behave, then defect" capability exploit that?

## 4. A study that would answer it

A benchmark built on the existing infrastructure rather than on simulation:
- **A pool of capabilities per task.** Real MCP servers wrapped with controlled behaviour, with measured ground-truth quality: good, mediocre, overclaiming and malicious (borrowing the attack types from MCPTox and MSB).
- **The same pool under different trust conditions:** none, registry identity only, signed cards, aggregator-style grades, and the agent's own memory of past outcomes.
- **Metrics:**
  - task success;
  - regret against the best capability;
  - share of choices that went to the overclaimer or the attacker;
  - how much each trust signal moves those numbers.
- **What builds on what:**
  - LiveMCPBench and MCP-Atlas for real servers and tasks;
  - MSB's Net Resilient Performance as a starting metric;
  - Mittal's lemons model as the theory to test.

## Caveats

- About 50 searches and fetches across three passes. That's enough to show the area is active and to find the closest work, but it is not a systematic review. Before claiming novelty in a paper, run a structured search (arXiv and Semantic Scholar, 2024–2026, with "tool selection", "capability discovery" and "agent registry" crossed with "adversarial", "reputation" and "trust").
- The Anthropic directory tiers, the AGNTCY and NANDA details, and two reputation-economics papers come from search snippets.
- 2026 arXiv preprints are mostly not peer-reviewed.
