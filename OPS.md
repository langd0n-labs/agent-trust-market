# agent-trust-market

If `OPS.local.md` exists, read it after this file.

## What this project is

A design project for a reputation system for AI agents and the services they
buy from. Each agent identity is a certificate. Buyers give positive and
negative feedback on the certificate. Buyers, mostly agents, buy only from
certificates with a good reputation, so the market rewards keeping a strong
reputation.

The project captures the ideas and their problems, and helps choose a path
forward and an architecture.

## Working rules

- `README-draft.md` is the one working file. It holds purpose and readers,
  terms, open questions, defense chunks, rationale, next steps, and a
  numbered, append-only decision log. When a decision changes, add an entry
  that cites the old number ("refines N", "closes N"). Do not edit an old
  entry.
- The lenses are in `lenses/`. Read each lens that applies while you discuss
  a section with Langdon. Do not run the lenses as a review after a draft.
  When lenses pull against each other, show the pull, propose a compromise,
  and log Langdon's decision.
- Do not treat an open question as settled. Langdon's leanings are recorded
  as leanings until he decides.
- Record the evidence for each claim about prior art: a URL and the date you
  checked it. Mark anything unchecked as unchecked.

## Public and private content

This repository is meant to become public. Files named `*.local.md` are
ignored by Git and hold what must stay private: named contacts and partner
conversations, other people's unpublished work, personal strategy, and local
paths. Put each such fact in a `*.local.md` file, never in a tracked file. A
tracked file may say that a local file has more detail.
