# Landscape

Survey as of December 2026. Facts were checked against project sites and reports at that time; re-verify before making decisions that depend on them.

## Summary

Three groups have each solved part of the problem. Radicle solved sovereignty: collaboration with no central authority. Tangled solved federation with modern identity: code on your own server, collaboration across servers, agents using their own accounts. Forgejo and ForgeFed solved community ownership of a conventional forge and are slowly adding federation to it. Hugging Face and Software Heritage solved, respectively, the hosting and the durable naming of artifacts that are not code.

Nobody has solved the project model. In every existing system, the unit of collaboration is still a repository of code, or a repository of files. Artifacts that are not code are bolted on through LFS or a separate hub. Agents can have accounts, but they have no permissions, budgets or provenance beyond what a human has. No forge can record that a result was independently reproduced.

That gap is Techne's ground.

## Decentralised forges

### Radicle

A peer-to-peer code collaboration stack built on Git, "the sovereign forge". Repositories are replicated across peers over a gossip protocol, with seed nodes providing availability. Identity is a key-derived DID. Issues and patches are Collaborative Objects (COBs), signed and stored alongside the repository itself. Current generation of the protocol: Heartwood.

State in 2026: version 1.10.3 (September 2026), roughly 12 people, over six years of work. Public seed nodes saw about 8,000 repositories and 600 weekly nodes as of April 2026. The project moved to radicle.dev and radicle.network in April 2026. Two vulnerabilities were disclosed during the year, in signed references (March) and in the wire protocol (September); the latter allows reading private repository data in plaintext and the maintainers have advised pausing private repositories on the public network. Roadmap items include broader seed coverage, node reputation and NAT hole-punching.

**What we take:** the COB design. Signed, git-native collaborative objects are the right storage model for Contributions: they live with the Work, work offline, and need no server to be valid. The 2026 disclosures are also instructive: a P2P transport with privacy guarantees is hard, and we will not make it a v1 dependency.

**What it lacks:** discovery is acknowledged as unfinished, there is no artifact model beyond code, no concept of agent participation, and the network is small.

### Tangled

"The federated code forge", at version 1.0. Built on Git plus the AT Protocol. Code lives on "knots", lightweight git servers that behave like AT Protocol personal data servers: they hold signed records for everything belonging to a repository and sync them over the firehose. An app view aggregates the network for discovery. CI runs on "spindles" in NixOS microVMs. Organisations are real AT Protocol accounts with their own DIDs. Vouching provides a web of trust. Pull requests support stacking with interdiff review, using Jujutsu.

Tangled explicitly markets itself as "designed for humans and agents": agents work from their own accounts over plain Git, and every issue, pull request and comment is a signed JSON record so agents can write them as easily as people can. Storage and CI backends are pluggable through a published lexicon. The project is open source, and third parties such as Blacksky run instances.

**What we take:** the proof that AT Protocol is a viable federation substrate for forges; the knot model of repo-owned signed records; NixOS microVM CI as a reproducible execution environment; and the agent-as-account posture.

**What it lacks:** an account is not participation. Agents on Tangled can act but there is no permission scoping, no budget, no attribution of which model or process produced a result, and no mechanism for an agent to work a question continuously under review gates. The unit is still a code repository; models, datasets and experiment records are not first-class. Nothing records that a result was reproduced.

Tangled is the closest existing project to Techne. We should treat it as a peer, interoperate with it, and be precise about where we go further.

## Federated forges and protocols

### Forgejo

The community-owned hard fork of Gitea, stewarded by Codeberg and developed under a non-profit governance model with no proprietary tier. It is the default recommendation for self-hosted forges and runs at scale on Codeberg. Version 15.0 is the LTS from April 2026; version 16.0 shipped in July 2026. It is a single binary of moderate footprint, idle around 170 MB.

Federation is under active development and marked experimental. As of 2026 a user can follow ActivityPub users and repositories on other instances and receive notifications from Forgejo, Mastodon and GoToSocial. Cross-instance forking and commenting are works in progress. Forgejo's documentation warns that enabling federation can permanently bind a domain to a given federation implementation, a consequence of ActivityPub's account-per-domain model.

**What we take:** the governance model and the user-scope restriction on access tokens introduced in v15, both good precedents. Forgejo instances are the natural first federation peers because they are where the self-hosting community already is.

### ForgeFed

An extension of ActivityPub for software project hosting: a JSON-LD vocabulary and behaviour specification for repositories, tickets and merge requests, with a small set of new verbs such as Push, Grant, Revoke and Apply. Forgejo is the primary implementation; a federation working group develops the spec alongside it. The specification is published as a branch snapshot dated 18 June 2025 and still describes itself as under construction. Gitea exposes only NodeInfo and HTTP signature configuration, with no forge-level federation features.

**What we take:** the vocabulary. It already models the things a forge federates, and reviving and extending it is better citizenship than inventing a parallel protocol.

**What it lacks:** maturity, reference implementations beyond Forgejo, any notion of non-code artifacts, and any notion of agents. Its reliance on ActivityPub inherits that protocol's known difficulties with updates, deletes and account migration.

### ActivityPub and AT Protocol

The two credible substrates.

ActivityPub is a W3C Recommendation with the largest federated ecosystem in existence. It is document-oriented, uses JSON-LD, and binds identity to the domain of the server that issued the account.

The AT Protocol uses Decentralised Identifiers for account portability, signed Merkle-tree repositories of records for data ownership, and a clear separation between personal data servers and app views for aggregation. Its ecosystem is younger but its identity model is stronger and its data model fits artifacts that are structured records.

Radicle's gossip protocol is a third substrate, fully peer-to-peer, with the highest sovereignty and the heaviest UX and availability costs.

The choice between them is the first significant decision in the project and is made in Phase 0. The criteria and our current leaning are in [architecture.md](architecture.md#federation).

### Others

GitLab and GitHub have no federation story. SourceHut is notable for a protocol-first workflow built on Git and email, which presaged the signed-object model. Gitea is Forgejo's upstream and shares its code base without the community governance.

## Artifact hubs and versioned storage

### Hugging Face Hub

The de facto collaboration platform for models and datasets. Repositories are Git repositories with large-file storage, versioned by revision, with discussions, organisations and a quota system. It is the proof that people want to collaborate around models the way they collaborate around code.

**What we take:** the model of a Git-compatible repository for non-code artifacts, so that existing tooling works unchanged.

**What it lacks:** openness as a network. It is a hosted service with a proprietary control plane, no federation, no reproduction of training, and no attribution of agent-produced artifacts beyond a normal commit.

### Software Heritage

A non-profit archive of humanity's source code. Every archived object is identified by a SWHID, a Merkle-DAG identifier of the form `swh:1:kind:hash`. It is the reference for durable, verifier-independent naming of code.

**What we take:** content-addressed identifiers for every artifact, compatible with SWHID for Git objects, so that anything Techne names can be preserved by an independent institution.

### Data and artifact tooling

Git LFS, DVC, lakeFS and OCI artifacts each version large or structured data. Nix and Guix specify hermetic build environments. These solve mechanics that Techne should adopt rather than reinvent.

## Reproducibility and research objects

RO-Crate and DataLad package research outputs with metadata and provenance; the Open Science Framework and Zenodo host and register them. Jupyter and its executable-book tooling make computational narratives reproducible in principle. None of these integrate with the place where the day-to-day work happens: the forge. Reproducibility is an after-the-fact packaging step rather than a property of contributions as they are made.

## Agent protocols and standards

The agent ecosystem is standardising quickly under the Agentic AI Foundation, a directed fund of the Linux Foundation formed in December 2025.

- **Model Context Protocol** was donated to the AAIF at its founding and gives agents a vendor-neutral way to call tools.
- **Agent2Agent (A2A)**, **AGENTS.md** and **goose** are AAIF projects covering agent-to-agent interaction, repository instructions for agents and an open agent runtime.
- In October 2026 the AAIF added **Agent Skills**, **Open Responses**, **OpenEnv** and **OpenSandbox**, covering packaged skills, a common model API, training environments and secure execution.
- **Agent Client Protocol (ACP)** governs how editors and orchestrators drive coding agents.

W3C Decentralised Identifiers and Verifiable Credentials cover portable identity for humans and, without modification, for agents.

**What this means:** Techne should not define its own tool interface, skill format or agent wire protocol. It should be a consumer of these standards and the place where their outputs are versioned, attributed and reviewed. A capability on Techne is an Agent Skills package with a Reproduction record attached.

## What we adopt, learn and build

| Area                | Adopt                                              | Learn from                             | Build                                                |
| ------------------- | -------------------------------------------------- | -------------------------------------- | ---------------------------------------------------- |
| Code                | Git, Git LFS, SWHID-compatible identifiers         | SourceHut's protocol-first workflow    | Nothing. Git stays Git                              |
| Identity            | W3C DID, Verifiable Credentials                    | Tangled's use of AT Protocol identity | Agent attestations and delegation                   |
| Collaboration data  | Signed, repo-owned objects                         | Radicle COBs, Tangled knots           | Contributions of any artifact type                  |
| Federation          | ForgeFed vocabulary over ActivityPub, or AT Proto  | Forgejo, Tangled                      | Extensions for artifacts, policies, reproductions   |
| Artifacts           | Content-addressed storage, OCI, DVC conventions    | Hugging Face's Git-compatible hub     | Universal typed artifact registry                   |
| Environments        | Nix, OCI images, hermetic builds                   | Tangled spindles                      | Reproduction recipes and records                    |
| Agents              | MCP, A2A, ACP, Agent Skills                        | Tangled's agent accounts              | Permissions, budgets, provenance, continuous work   |
| Research packaging  | RO-Crate                                           | OSF, Zenodo                           | Forge-native reproduction and claim tracking        |

## Where Techne differs

Being explicit, because the vision is easy to overclaim.

1. **Works, not repositories.** The unit is the whole project graph. Code is one artifact type among several.
2. **Agents as participants with limits.** Not only accounts, but scoped permissions, computational budgets, attribution of the model and process, and human gates. This is the agent-native difference.
3. **Reproduction as a first-class record.** Claims accumulate independent Reproductions with a defined verification level.
4. **Projects with machine-readable state.** So that agents can pick up open questions under policy rather than waiting for a prompt.
5. **Speed as a principle.** A forge that is pleasant to self-host on a small machine. Forgejo is good; it is not fast.

Everything else should be adopted from the projects above, with credit.
