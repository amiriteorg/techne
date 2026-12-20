# Architecture

Status: draft for Phase 0. Nothing here is implemented. Decisions marked **tentative** are resolved by ADRs listed in [roadmap.md](roadmap.md).

## 1. Design goals

| Goal                | Means                                                                                               |
| ------------------- | --------------------------------------------------------------------------------------------------- |
| Fast                | Single binary, embedded database by default, server-rendered UI, Git served at wire speed           |
| Self-hostable       | Runs comfortably on one vCPU and 1 GB RAM; one command to start                                     |
| Local first         | Works have a complete local representation; the server is a sync and discovery layer                |
| Federated           | Identity, Contributions and artifact references cross instances over an existing protocol           |
| Agent native        | Agent identities, scoped permissions, budgets, provenance and review gates in the object model      |
| Reproducible        | Recipes and Reproduction records are objects, with defined verification levels                      |
| Universal artifacts | New artifact types are data, not protocol changes                                                   |
| Interoperable       | Plain Git and Git LFS clients work unchanged; SWHID-compatible names; consumes MCP and Agent Skills |

## 2. The object model

### Primitives

| Object        | Definition                                                                                                   | Key properties                                                                 |
| ------------- | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| **Identity**  | A human or an agent, identified by a DID, with keys and attestations                                         | DID, kind (human / agent), controllers, attestations, reputation               |
| **Work**      | A versioned graph of everything a project knows and has made                                                | DID of owning identity, head reference, artifact types, policies, open questions |
| **Artifact**  | A typed, content-addressed blob or tree                                                                       | Type, digest, size, media type, provenance link                                 |
| **Contribution** | A signed delta to a Work: commits, artifact additions, claims, questions, policies                          | Author identity, authorisation, parent, payload, recipe link, signature         |
| **Claim**      | An assertion made by a Contribution that something is true: a result, a property, a capability             | Statement, supporting artifacts, Reproduction records, status                   |
| **Reproduction** | A record that a Claim was regenerated from its recipe                                                       | Recipe digest, environment digest, operator identity, result digest, level      |
| **Capability** | A packaged agent skill with evidence that it works                                                           | Agent Skills package, evaluation recipe, Reproduction records                   |
| **Policy**     | What agents may do to a Work, under whose authority, with what budget                                       | Agent identities, scopes, budgets, required review, expiry                      |

A Git repository is the projection of a Work's code artifacts. The graph is stored in a content-addressed Merkle structure so that any Contribution, Artifact or Reproduction can be named by its hash and verified offline.

### Artifact types

| Type          | Examples                                   | Storage                                                     |
| ------------- | ------------------------------------------ | ----------------------------------------------------------- |
| code          | source, libraries, applications            | Git objects                                                 |
| intelligence  | models, weights, agent skills              | Content-addressed blobs, chunked and deduplicated           |
| data          | datasets, knowledge bases, evidence        | Content-addressed blobs plus manifest                       |
| engineering   | CAD, PCB, schematics, bills of materials   | Content-addressed blobs plus typed metadata                 |
| science       | experiment records, hypotheses, papers     | Structured records plus attached artifacts                  |
| process       | workflows, methods, automation             | Declarative records, content-addressed                      |
| environment   | Nix flakes, OCI images, lockfiles          | Recipes resolving to content-addressed closures              |
| publication   | releases, validated achievements           | Signed manifest over Contributions and Reproductions        |

Types are registered in a lexicon. A third party can define a new type without changing the protocol.

### Shape of a Contribution

Illustrative, not final.

```json
{
  "type": "Contribution",
  "id": "bafyreigh2df…",
  "work": "did:plc:…/genos",
  "parent": "bafyreigh2d…",
  "author": { "identity": "did:plc:…", "kind": "agent", "model": "…", "runtime": "invincible-agent 0.x" },
  "authorised_by": "did:plc:…",
  "claim": {
    "statement": "gait-v3 recovers from a 35° lateral push in simulation",
    "evidence": ["artifact:sim-run/8f21…", "artifact:video/0c77…"],
    "recipe": "artifact:environment/nix#91aa…"
  },
  "signature": { "key": "did:plc:…#fido", "value": "…" }
}
```

## 3. Layers

```
┌──────────────────────────────────────────────────────────────────────┐
│ 6  Experience        web UI · CLI · editor integration · agent API   │
├──────────────────────────────────────────────────────────────────────┤
│ 5  Compute           local runners · federated runners · budgets     │
├──────────────────────────────────────────────────────────────────────┤
│ 4  Verification      recipes · Reproduction records · verification   │
│                      levels · continuous verification policies      │
├──────────────────────────────────────────────────────────────────────┤
│ 3  Participation     agent policies · delegation · provenance ·      │
│                      review gates · capability registry              │
├──────────────────────────────────────────────────────────────────────┤
│ 2  Federation        adapter: AT Protocol · adapter: ActivityPub +   │
│                      ForgeFed · discovery · identity resolution      │
├──────────────────────────────────────────────────────────────────────┤
│ 1  Object model      Works · Contributions · Artifacts · Claims ·     │
│                      Reproductions · Policies   (substrate-agnostic) │
├──────────────────────────────────────────────────────────────────────┤
│ 0  Storage           Git · content-addressed store · event log ·     │
│                      embedded database (SQLite) · search index       │
└──────────────────────────────────────────────────────────────────────┘
```

Layer 1 knows nothing about Layer 2. That independence is what makes the federation choice reversible.

## 4. Storage and identifiers

- **Git for code.** Techne never replaces Git. Repositories are served over smart HTTP and SSH by ordinary means.
- **Content-addressed store for everything else.** Artifacts are stored as chunks addressed by hash, deduplicated, with a manifest per artifact. Compatible with the Git LFS batch API so existing clients work unchanged, and with OCI conventions so containers are a native type.
- **Identifiers.** Git objects are named with SWHID so that Software Heritage can archive them independently. Other artifacts use multibase content identifiers. A Work is named by its owning DID plus a path, and any state of a Work by the root hash of its graph.
- **Event log.** Every Contribution is appended to a signed per-Work log. The log is the replication unit between instances and the audit record of who did what under whose authority.
- **Local first.** A clone of a Work includes its graph, so history, claims and reproductions are readable offline. Large blobs can be lazy-fetched.

## 5. Federation

### Criteria

| Criterion                    | ActivityPub + ForgeFed                      | AT Protocol                                 | Radicle gossip                 |
| ---------------------------- | ------------------------------------------- | ------------------------------------------- | ------------------------------ |
| Identity portability         | Weak; bound to server domain                | Strong; DID with key rotation               | Strong; key-derived DID        |
| Fit to Contributions         | Verbs for tickets and merge requests        | Signed records in owner-controlled repos   | COBs, near-exact fit           |
| Global discovery             | No native mechanism; rely on relays         | Firehose plus app views                     | Seed nodes; acknowledged gaps  |
| Large artifacts              | By reference only                           | By reference; blob store available          | Replicated with repo           |
| Existing forge peers         | Forgejo, experimental                       | Tangled and its instances                   | Radicle                        |
| Implementation complexity    | High: JSON-LD, update and delete semantics  | Medium: PDS, PLC, app view                  | High: P2P, NAT, availability   |
| Ecosystem gravity            | Largest                                     | Growing                                     | Small                          |
| Privacy                      | Server-side access control                  | Server-side access control                  | Immature; 2026 disclosures     |
| Maturity of specification    | ForgeFed snapshot, under construction       | Published lexicons; used in production      | Implemented, documented        |

### Leaning (tentative)

Regardless of substrate: identity is W3C DID, Contributions are signed records in a Work-owned log, and artifacts are content-addressed. This is common ground between Radicle's COBs and Tangled's repo-owned records, and it keeps Layer 1 substrate-agnostic.

For the first federation adapter, the preliminary leaning is toward the AT Protocol, because its identity model is the one we want anyway, its record model maps almost directly onto Contributions, Tangled has proven it for forges and is a natural interop peer, and its firehose and app views give a path to global discovery. The ActivityPub plus ForgeFed adapter follows, targeting Forgejo and the fediverse, and we contribute to the ForgeFed specification rather than fork it. A Radicle transport is a later option for fully serverless operation once its privacy model matures.

This is a Phase 0 decision. The spike in [roadmap.md](roadmap.md#phase-0) runs all three and scores them against the criteria above before ADR-0002 is written.

### What federation carries

- Identities and attestations.
- The Contribution log of a Work, by reference and by record.
- Policies and delegations.
- Reproduction records.
- Artifact manifests. Blobs are fetched from the hosting instance or mirrors; federation never copies bulk data.

## 6. Agent participation

This is the layer with no precedent at the depth we want. It has four parts.

### Identity and delegation

An agent holds a DID. An agent is admitted to a Work by a delegation: a signed statement from a human or an organisation with authority, granting scopes and budgets for a period. Contributions record both the agent and the delegator. An agent's reputation is its record, portable across instances.

### Policy

A Work's policy is an object in the graph, changeable only through review.

```yaml
policy:
  work: did:plc:b7kw…/genos
  version: 14
  agents:
    - identity: did:plc:wq3e…
      delegated_by: did:plc:k2pa…
      scopes: [read, propose, run_workflows]
      workflows: [sim, nix-build]
      budgets: { compute_hours_per_month: 40, cost_usd_per_month: 50 }
      expires: 2027-06-30
      review: human_required
    - identity: did:plc:9f4c…
      delegated_by: did:plc:k2pa…
      scopes: [read]
```

Scopes are additive and deny-by-default. There is no scope for "everything the delegator can do".

### How an agent works a Work

1. **Read.** The agent fetches the Work's machine-readable state: open questions, accepted claims, reproducibility gaps, policies it has been granted.
2. **Select.** Within policy, the agent selects a question or a reproduction to attempt.
3. **Act.** The agent runs workflows on permitted compute, under budget, producing artifacts.
4. **Propose.** The agent submits a Contribution with a Claim, its evidence, and a recipe. The Contribution records the model, runtime and process used.
5. **Gate.** Humans or designated automated reviewers accept, request changes or reject. Acceptance is itself a Contribution.
6. **Account.** Budget consumption is recorded against the delegation and the agent's identity.

### Provenance requirements

A Contribution from an agent must state the agent identity, the delegator, the model and version that produced it, the runtime, and the workflow artifacts it read. This is what lets a reviewer judge a Contribution the way they would judge a student's work: not only what was produced, but how.

### Threat model

| Threat                      | Mitigation                                                                     |
| --------------------------- | ------------------------------------------------------------------------------ |
| Spam from agents            | Delegation required; scopes deny-by-default; budgets; rate limits per identity |
| Sybil agents                | Delegators stake reputation; attestations; instance policy                     |
| Runaway spend               | Hard budgets enforced by runners, not by the agent                             |
| Attribution laundering      | Signature chain from agent to delegator is mandatory and verified              |
| Prompt injection via content| Untrusted artifacts are data; workflows that act on them run sandboxed         |
| Privacy leakage             | Private Works use server-side access control; P2P replication is opt-in later  |

## 7. Reproducibility

A **recipe** is an artifact: a declarative description of how to regenerate a result from named inputs in a named environment. Recipes resolve to content-addressed closures. Nix is the reference format; an OCI image digest is accepted for environments that cannot be made hermetic.

A **Reproduction** is a record: recipe digest, environment digest, operator identity, infrastructure description, result digest or measured deviation, and timestamp.

**Verification levels** for a Claim:

| Level | Name                       | Meaning                                                                             |
| ----- | -------------------------- | ----------------------------------------------------------------------------------- |
| L0    | Claimed                    | A recipe is declared. Nothing has been run.                                         |
| L1    | Self-reproduced            | The author's environment regenerated the result; digest recorded.                   |
| L2    | Independently reproduced   | A different operator on different infrastructure matched within stated tolerances.  |
| L3    | Hermetic                   | Bit-reproducible under a content-addressed environment.                             |

A Work's verification policy can require a level before a Claim is accepted or a Release is published. This generalises CI: CI is a policy that demands L1 on every push.

## 8. Performance budget

Speed is a requirement, not an outcome.

| Metric                                   | Target                                          |
| ---------------------------------------- | ----------------------------------------------- |
| Core read operations (repo page, issue)  | p99 under 100 ms on 2 vCPU, 10,000 repositories |
| Server start to first request            | Under 1 s                                       |
| Memory, idle                             | Under 150 MB                                    |
| Git clone and push                       | Within 10% of bare Git over the same link       |
| Distribution                             | One binary; SQLite by default; no required services |
| Search                                   | Sub-50 ms for common queries at 1 M documents   |

Implementation stack is an ADR. The preliminary leaning is Rust with an embedded SQLite store and a server-rendered front end, on the grounds of the performance target, single-binary distribution and the maintainers' existing Rust base.

## 9. Security and privacy

- Private Works are private by server-side access control in v1. No claim of privacy is made for replicated data.
- Replication across instances happens only for Works marked public, or between instances the owner has explicitly trusted.
- Every object is signed; verification is possible offline.
- Agent workflows run sandboxed with no network access by default.
- Key rotation and identity recovery are part of the identity model from day one, because agents will lose keys more often than people do.

## 10. Non-goals

- Replacing Git.
- A blockchain or a token. Compute contributions are metered with ordinary accounting; a token is considered only if accounting proves insufficient, which is not expected.
- A general social network. The social graph exists to carry trust and discovery for Works.
- Being the only implementation. The protocol is the product; this software is its reference.
