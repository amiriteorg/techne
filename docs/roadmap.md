# Roadmap

## Approach

The vision is large and the temptation is to build the exciting parts first. The plan does the opposite. Each phase produces something usable on its own, and the next phase is only possible because of the one before it.

- **Earn the right to the network by being a good forge.** Nobody adopts a universal collaboration layer that is annoying to host. Phase 1 is a fast Git forge people want to run, with federation underneath.
- **Extend the object model before extending autonomy.** Agents can only be useful participants if Works are machine-readable and artifacts are versioned. Phases 2 and 3 come before budgets and continuous work.
- **Make verification a property of contributions, not a later packaging step.** Reproducibility enters in Phase 1 as a recipe format and becomes enforced in Phase 4.
- **Decide the federation substrate with evidence.** Phase 0 runs all candidates before committing.

Dates are indicative.

## Phases at a glance

| Phase | Name                          | Window        | What exists at the end                                                         |
| ----- | ----------------------------- | ------------- | ------------------------------------------------------------------------------ |
| 0     | Foundations                   | Dec 2026–Feb 2027 | Decisions recorded, spike results, object model v0, stack chosen             |
| 1     | The fast federated forge      | 2027 H1       | A single-binary Git forge with portable identity and federation              |
| 2     | Beyond code: artifacts        | 2027 H2       | Versioned models, datasets, CAD and experiment records in Works; registry    |
| 3     | Agent-native participation    | 2028 H1       | Agents with scoped permissions, budgets and provenance contributing to Works |
| 4     | Reproducibility and compute   | 2028 H2       | Reproduction records, verification levels, federated runners                 |
| 5     | The network                   | 2029+         | Global discovery, Works spanning instances, open governance                   |

## Phase 0: Foundations

**Goal:** make the decisions that everything else depends on, with evidence.

Deliverables:

- Founding documents in this repository.
- Federation spike: run Radicle, Tangled and Forgejo with federation enabled; federate a repository and a pull request between two instances of each; score against the criteria in [architecture.md](architecture.md#federation); write ADR-0002.
- Identity decision: DID method for humans and agents, key rotation and recovery; ADR-0003.
- Stack decision against the performance budget; ADR-0004.
- Object model v0 specification: Works, Contributions, Artifacts, Claims, Reproductions, Policies.
- Agent policy and delegation schema draft with threat model.
- Reproducibility survey: Nix, Guix, OCI, DVC and RO-Crate as recipe formats; verification levels defined.
- Licensing and governance documented.

Exit criteria: ADRs 0002–0004 accepted; object model v0 reviewed by at least two people who have not written it; a budgeted performance benchmark suite exists so Phase 1 can be measured.

## Phase 1: The fast federated forge

**Goal:** a modern, exceptionally fast, federated Git forge that people choose to self-host.

Scope:

- Git over smart HTTP and SSH at wire speed.
- Issues and pull requests as Contributions in a Work-owned signed log, with the web UI as a projection.
- Single binary, SQLite by default, server-rendered UI, one command to start.
- Portable identity: sign in with a DID; accounts move between instances.
- Federation adapter 1 per ADR-0002: cross-instance following, forking, issues and pull requests.
- Global repository discovery over the chosen substrate.
- CLI and an API that agents can use with ordinary credentials.
- Recipe format published; CI defined as a verification policy; reproduction of a build recordable by hand.

Exit criteria: federates a fork and a pull request with an instance not run by us (Tangled or Forgejo, per the adapter); meets the performance budget on the reference hardware; the maintainers' own repositories can be hosted on it.

## Phase 2: Beyond code

**Goal:** Works hold more than code.

Scope:

- Content-addressed artifact store with deduplication and Git LFS-compatible API.
- Typed artifacts: models, datasets, CAD and schematics, experiment records, environments.
- Provenance for every artifact: produced by whom, from what, under which environment.
- Universal registry view over artifacts, addressable by content, with SWHID-compatible names for Git objects.
- Cross-instance artifact search and discovery.
- A new Work created by forking an existing one whole, including its history.

Exit criteria: a model repository can be cloned and pushed with unmodified Hugging Face and Git LFS tooling; a hardware project (CAD, firmware, bill of materials) is hosted entirely as one Work; an independent instance resolves and fetches an artifact by identifier.

## Phase 3: Agent-native participation

**Goal:** agents as participants with limits.

Scope:

- Agent identities and delegations.
- Policies with scopes, budgets and expiry, enforced server-side.
- Machine-readable Work state: open questions, claims, verification gaps.
- Agent API and MCP server exposing a Work to agents; ACP integration for coding agents.
- Contributions with full provenance; review gates; attribution on par with humans.
- Capabilities as artifacts: Agent Skills packages with evaluation recipes.
- Continuous work within policy: agents pick up open questions and propose Contributions.

Exit criteria: an agent operating under a delegated policy works an open question end to end on a public Work, within budget, and its Contribution is merged after human review; the same agent cannot exceed its scopes when it tries; the budget accounting reconciles against the runners.

## Phase 4: Reproducibility and compute

**Goal:** verification becomes a property of the network.

Scope:

- Reproduction records and verification levels L0–L3.
- Hermetic environments via Nix; OCI digests where hermeticity is impossible.
- Local runners, then federated runners: self-hosted or community-contributed compute.
- Budget settlement between identity, delegation and runner.
- Verification policies on Works: required level for acceptance and release.
- Reproduction marketplace view: claims that need independent reproduction, with bounties in compute.

Exit criteria: a published result on one instance is independently reproduced to L2 by an operator on another, with no coordination beyond the Work.

## Phase 5: The network

**Goal:** infrastructure, not a product.

Scope:

- Works spanning instances: a Work whose artifacts, claims and reproductions are hosted by different operators.
- Global discovery across adapters.
- Research packaging interoperability: RO-Crate import and export; archival deposit to Software Heritage and Zenodo.
- Second independent implementation of the protocol by another party.
- Governance transferred to an open body; specification process formalised.

Exit criteria: two independent implementations interoperate on the full object model; governance is no longer dependent on the founders.

## Licensing and governance

- **Repository and reference implementation:** AGPL-3.0. Network use is distribution; operators who modify must share.
- **Protocol specifications and client libraries:** Apache-2.0, so that anyone can implement without legal review.
- **Contributions:** Developer Certificate of Origin sign-off. No contributor licence agreement, so copyright stays with authors and no single party can relicense.
- **Governance:** interim stewardship by the founder during Phase 0 and 1; area maintainers as contributors arrive; specification council per layer from Phase 2; an independent foundation by Phase 5, modelled on Codeberg's non-profit structure rather than a corporate foundation.

## Risks

| Risk                                      | Why it matters                                         | Mitigation                                                                 |
| ----------------------------------------- | ------------------------------------------------------ | -------------------------------------------------------------------------- |
| Scope                                     | The vision spans forges, hubs and science              | Each phase ships alone; features outside the phase are refused              |
| Federation substrate bet                  | A wrong choice is expensive to reverse                  | Substrate-agnostic object model; spike in Phase 0; adapters not a core      |
| Storage economics                         | Models and datasets are large                          | Deduplication; hosting at the owner's instance; blobs never federated       |
| Agent misuse                              | Spam, sybils, runaway spend, laundered attribution     | Delegation, deny-by-default scopes, runner-enforced budgets, provenance     |
| Reproducibility is hard                   | Many results cannot be made hermetic                  | Levels L0–L3; accept tolerance; value the record even at L1                 |
| Adoption                                   | Federated tools need a reason to switch                | Be the fastest forge to self-host first; interoperate with Forgejo and Tangled |
| Security                                   | Radicle's 2026 disclosures show the cost               | Server-side access control in v1; conservative replication; external review |
| Governance capture                         | A network owned by one party is not a network          | No CLA; DCO; copyleft; independent implementation as an exit criterion      |
| Name                                       | "Techne" is a common Greek word in wide use            | Acceptable for a protocol project; revisit before any product or trademark   |

## Immediate next steps

The Phase 0 work items are tracked as issues in this repository:

1. Federation substrate spike and ADR-0002.
2. Identity: DID method selection and ADR-0003.
3. Stack decision against the performance budget and ADR-0004.
4. Object model v0 specification.
5. Agent policy and delegation schema.
6. Reproducibility formats and verification levels.
