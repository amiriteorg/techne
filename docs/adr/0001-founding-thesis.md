# ADR-0001: Founding thesis

- **Status:** Accepted
- **Date:** 2026-12-20

## Context

GitHub organises collaboration around the source-code repository. That unit no longer matches what a project is. The code is a fraction of the project; models, data, experiments, hardware designs, environments, failed hypotheses and agent skills live elsewhere, unversioned and unattributed. Agents write a growing share of the work but are invisible to the forge. Nothing in the toolchain records that a result was independently reproduced.

Existing projects each solve a part: Radicle for sovereignty, Tangled for federation with modern identity and agent accounts, Forgejo and ForgeFed for community ownership, Hugging Face for model collaboration, Software Heritage for durable naming. None changes the unit of collaboration.

We considered three paths: contribute agent features to an existing forge; build a hub for non-code artifacts next to Git; or define a new project model in which code is one artifact type and agents are first-class participants. The first two leave the unit unchanged and therefore leave the real problem in place.

## Decision

We build Techne around four primitives: the **Work**, a living versioned graph of a project; the **Contribution**, a signed delta of any artifact type; the **Identity**, human or agent, portable across instances; and the **Reproduction**, a record that a claim was independently regenerated. Every existing forge concept is a projection of these.

The object model is substrate-agnostic. Git remains the code substrate. Existing federation protocols are extended rather than replaced. Agent tooling standards from the Agentic AI Foundation are consumed, not reinvented.

We build in the order set out in [roadmap.md](../roadmap.md): a fast federated Git forge first, because a network nobody wants to host is not a network; then artifacts; then agent participation; then reproducibility and compute; then the network.

The project is named **Techne** (τέχνη): the knowledge of how to make things.

Licensing: AGPL-3.0 for this implementation, Apache-2.0 for specifications and client libraries, Developer Certificate of Origin for contributions.

## Consequences

- Every phase must be useful alone, which slows the arrival of the agent-native features but ensures someone is there to use them.
- The object model becomes the most important artefact of the project and will be argued over the most.
- We inherit the immaturity of forge federation protocols and accept contributing to ForgeFed and to AT Protocol lexicons rather than owning a protocol.
- AGPL excludes some proprietary integrations; that is accepted in exchange for a network that cannot be taken private.

## Reversal

This would be wrong if the repository turns out to remain the right unit for human and agent collaboration, for example if the artifact and provenance layers can be added to existing forges without changing how projects are understood. We will know within Phase 2, when Works with non-code artifacts are in use by projects that are not ours.
