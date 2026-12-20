# Techne

**τέχνη** — the knowledge of how to make things. Craft, art, technique. The root of *technology*.

> A forge for civilization, not just software.

Techne is an open, federated collaboration network in which software is only one kind of contribution. It is built for a world where intelligence, human and artificial, is a first-class participant in engineering and research, and where the things that compound are everything a project produces: code, models, data, experiments, hardware designs, processes, and the skills agents acquire along the way.

**Status:** founding, Phase 0 (December 2026). Nothing is implemented yet. This repository holds the plan.

- [Vision](docs/vision.md) — the unit of collaboration, and why the repository is the wrong one
- [Landscape](docs/landscape.md) — what exists, what we adopt, what nobody has built
- [Architecture](docs/architecture.md) — the object model, storage, federation, agent participation
- [Roadmap](docs/roadmap.md) — six phases, what we build first, risks
- [Decisions](docs/adr/README.md) — architecture decision records

## The question

GitHub is built around the source-code repository as the fundamental unit of collaboration. What should that unit be in a world of human and artificial intelligence?

Techne's answer is the **Work**: a living, versioned graph of **Contributions** made by **Identities**, human and artificial, and grounded by **Reproductions**. Issues, pull requests, forks, releases and registries all become views onto that graph rather than separate silos. The full argument is in [docs/vision.md](docs/vision.md).

| Traditional forge            | Techne                                                        |
| ---------------------------- | ------------------------------------------------------------- |
| Repositories                 | Works: complete projects as versioned knowledge graphs       |
| Commits                      | Contributions: changes to knowledge, artifacts, capabilities  |
| Pull requests                | Proposed contributions and discoveries                        |
| Contributors                 | Humans and agents, with portable identity and accountability  |
| CI/CD                        | Continuous experimentation and verification                   |
| Package registry             | Universal artifact and capability registry                    |
| GitHub Actions               | Distributed computational workflows                           |
| Forks                        | Independent evolution of entire systems, failures included    |
| Issues                       | Problems, research questions, engineering challenges          |
| Releases                     | Reproducible, validated achievements                          |

## What you could fork

An entire scientific experiment. A humanoid robot with its mechanical design, firmware and learned behaviours. A model with its complete training environment. An intelligence system's acquired skills. A manufacturing process. A research programme with its history of failed attempts.

Everything could be reproduced, improved, verified and shared.

## Principles

1. **Protocol first.** Nobody owns the network. Specifications are developed in the open, with multiple independent implementations as the success criterion.
2. **Open source.** Every essential component can be independently operated.
3. **Local first.** Your projects belong to you. The server is a convenience, never a dependency.
4. **Federated.** Independent communities run their own infrastructure and still collaborate.
5. **Human and agent native.** Intelligence is a first-class participant, with identity, permissions, budgets and accountability.
6. **Reproducible.** Contributions can be independently verified, not merely trusted.
7. **Universal.** Not limited to software developers.
8. **Interoperable.** Works with existing Git, package registries and research infrastructure.

## What we build first

A modern, exceptionally fast, federated Git forge:

- Native human–agent collaboration
- Portable identities across servers
- Global repository discovery
- Versioned storage for code, models, datasets and engineering artifacts
- Self-hosted or community-contributed compute
- Reproducible execution environments
- Verified, reusable agent capabilities
- First-class support for scientific and engineering projects

We use existing Git infrastructure and build on Radicle, ForgeFed and Tangled rather than inventing another federation protocol. The innovation is in what can collaborate, what can be shared, and how knowledge compounds.

## License

AGPL-3.0 for this repository and the reference implementation. Protocol specifications and client libraries will be Apache-2.0 when they land. See [docs/roadmap.md](docs/roadmap.md#licensing).
