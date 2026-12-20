# Vision

## 1. The repository is not the project

Every forge since SourceForge has organised collaboration around the same unit: the source-code repository. That made sense when a project was its code. It no longer is.

Consider what a real engineering or research project consists of today, and where each part actually lives:

| Part of the project                      | Where it lives today                              |
| ---------------------------------------- | ------------------------------------------------- |
| Source code                              | A forge                                           |
| Models, weights, datasets                | A model hub, or a bucket                          |
| Experiment runs and metrics              | A tracking SaaS, or a spreadsheet                 |
| Compute environments                     | A Dockerfile that worked once                     |
| CAD, schematics, bills of materials      | A file share, or a vendor's cloud                 |
| Failed hypotheses and negative results   | Nowhere                                           |
| The reasoning behind decisions           | Chat logs                                         |
| An agent's accumulated skills            | A prompt in someone's home directory              |
| Identity and reputation of contributors  | Owned by the host                                 |

The forge sees one ninth of the project. The rest is scattered across services that do not version, do not interoperate and frequently do not survive. A new collaborator, human or agent, cannot arrive at a repository and understand the project. They can only read its code.

Meanwhile, the collaborators are changing. Agents now write a large share of commits, but forges treat them as invisible: they act through a human's token, leave no attribution, carry no permissions beyond "everything the human could do", and leave no record of which model, environment or process produced a result.

And verification remains shallow. CI proves the tests pass on one machine. It cannot show that a model can be retrained, that an experiment's numbers hold, or that a hardware design fabricates.

## 2. The fundamental unit of collaboration

Git got this right for code, and the answer generalises. Git has one atomic unit, the commit, which is content-addressed, attributed and verifiable. Everything else, branches, merges, tags, releases, is structure built over commits.

Techne takes the same approach for the whole project, with four primitives.

### The Work

The organisational unit. A Work is a living, versioned graph of everything a project knows and has made: its artifacts, its open questions, its claims, its decisions, its failures. A repository is the special case of a Work that contains only code.

Forking a Work forks all of it, history included. That is what makes "fork a scientific experiment" or "fork a robot" meaningful rather than rhetorical.

### The Contribution

The atomic unit of change. A Contribution is a signed, attributed, reviewable delta to a Work. It can add code, as a commit does. It can also add a dataset revision, an experiment result, a CAD change, a revised hypothesis, a new capability for an agent, or a reproduction of someone else's claim.

A pull request is a Contribution awaiting review. An issue is a Contribution that adds a question. A commit is a Contribution to code.

### The Identity

The unit of agency. Humans and agents both hold portable identities, with keys, attestations and a record of what they have done. An agent's Contribution is attributed to the agent and to the party that authorised it. Identity belongs to the participant, not to the server they happen to use today.

### The Reproduction

The unit of truth. A Reproduction is a record that a claimed result was independently regenerated from a recipe, with named inputs, a specified environment and a resulting digest. Claims accumulate reproductions the way commits accumulate signatures. This is what turns a project's graph from a record of assertions into a record of what has been shown to hold.

### Everything else is a projection

| Forge concept     | In Techne                                                              |
| ----------------- | ---------------------------------------------------------------------- |
| Issue             | A question node in the Work's graph                                    |
| Pull request      | A proposed Contribution under review                                   |
| Fork              | An independent branch of an entire Work                                |
| Release           | A set of Contributions marked as a validated, reproducible achievement |
| CI                | A policy that demands Reproductions for certain kinds of Contribution  |
| Package registry  | A view over the Work's artifacts, addressed by content                 |
| Actions           | Workflows the Work declares it can run, and who may run them           |

## 3. Projects become active

Today a project is passive. It waits for a human to notice a problem, context-switch into it, and do the work.

A Work has machine-readable state: its goals, its open questions, its accepted claims, its reproducibility record, and explicit policies for what agents may do on its behalf. With opt-in permissions and computational budgets, agents can continuously investigate unresolved problems, run experiments, reproduce findings and propose improvements for human and automated review.

This is not autonomous science by fiat. Humans set the questions, the budgets and the gates. The difference is that the project no longer sits idle between bursts of human attention.

## 4. What this makes possible

- **Fork an entire scientific experiment.** Protocol, data, code, environment, analysis and the lab notebook of what failed. Rerun it on your own compute, change one variable, and publish a Reproduction.
- **Fork a humanoid robot.** Mechanical design, electronics, firmware, simulation assets and learned behaviours, with the training environment that produced the behaviours.
- **Fork a model with its training environment.** Not a checkpoint, but the data recipe, the environment and the process, so the result can be rebuilt rather than only downloaded.
- **Fork an intelligence system's skills.** Capabilities an agent has acquired, packaged, reviewed and reusable by other agents, with the evidence that they work.
- **Fork a manufacturing process.** Parameters, tooling, fixtures and quality records.
- **Fork a research programme.** Including the experiments that did not work, which is most of their value.

In each case the result can be reproduced, improved, verified and shared.

## 5. Why a network, and why now

None of this works as a feature on a centralised host. A host that owns identity can hold projects hostage. A host that owns the only registry becomes the single point of failure for everything it stores. A host that sets the terms decides which agents may participate.

The alternative is a network built on open protocols, where independent communities operate their own infrastructure and the artifacts, identities and reproductions move between them. Software is only the first kind of contribution because it is the one with the most mature tooling. The network that carries it can carry the rest.

The pieces now exist to build this without inventing everything:

- Git is the universal code substrate and will remain so.
- W3C Decentralised Identifiers give portable identity to humans and agents alike.
- Content-addressed storage and Software Heritage's identifiers show how to name any artifact durably.
- Federation protocols for forges, discussed in [landscape.md](landscape.md), are immature but real, and the community around them is active.
- The Model Context Protocol, now under the Linux Foundation's Agentic AI Foundation, gives agents a standard way to use tools, and the AAIF has begun standardising agent skills and execution environments.
- Nix, OCI images and hermetic build techniques make reproducible environments tractable.

What does not exist is the thing that ties them together: a project model in which all of these are first-class, versioned, attributable and verifiable. That is what Techne is for.

## 6. Design principles

Each principle is a constraint on decisions, not a slogan.

**Protocol first.** Any behaviour that two operators must agree on is specified in the open before it is implemented. A feature that only works between instances of our software is a bug in the plan.

**Open source.** Every essential component can be read, forked and independently operated. There is no proprietary tier.

**Local first.** A Work is fully usable offline from a local copy. The server is a sync and discovery layer.

**Federated.** Identity, Contributions and artifacts cross instance boundaries. A user on one instance can contribute to a Work on another without an account there.

**Human and agent native.** Agents have their own identities, scoped permissions and budgets, and their output is attributed to them. Agents are participants, not tokens.

**Reproducible.** Every Contribution of a result can carry a recipe. Claims accumulate independent Reproductions.

**Universal.** The object model is designed from the start for artifacts that are not code. Adding a new artifact type must not require a protocol change.

**Interoperable.** Plain `git` works. Git LFS clients work. Existing package registries and research archives can be referenced rather than replaced.

## 7. A forge for civilization

The ambition is not to be an alternative to GitHub. It is to build the piece of infrastructure that the age of intelligence is missing: a place where the work of humans and machines is accumulated, attributed, verified and passed on.

Civilisation has had libraries for knowledge and patents for invention. It has not had a shared, versioned, verifiable record of how things are made, open to everyone and owned by no one. The free software movement built a prototype of it for code. Extending it to everything else is the work.
