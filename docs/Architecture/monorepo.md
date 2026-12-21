# Monorepos, Synthetic Monorepos and AI Coding

!!! info "Made with Claude"
    This chapter was drafted with the help of Claude (AI assistant by Anthropic) and then reviewed and decided on by the author. Only the abstract of the Google paper in the [source list](#sources) could be read when drafting; the properties and costs listed for Google below are from memory of the paper and should be checked against its full text.

## What a monorepo is

A **monorepo** keeps the code of many projects, services and libraries in **one version control repository**. It is not the same as a monolith: the code can still be built, tested, deployed and released as many independent services. Only the storage and the history are shared.

| | Multi-repo | Monorepo |
|---|---|---|
| Repositories | One per service or library | One for everything |
| Change across components | One change per repo, coordinated by people | One commit, one review |
| Dependencies between components | Released versions | Usually the current state of the main branch |
| Visibility | Each team sees its own code | Everybody can see (and search) everything, subject to permissions |
| Tooling | Standard git hosting is enough | Needs build, test and review tooling that works on a large tree |

A monorepo has no fixed definition beyond "one repository". What makes it work is the way of working around it: one main branch, small and frequent commits, one version of each dependency, and a build system that knows which parts a change affects.

## Example: Google

Google is the best known case. Potvin and Levenberg describe it in *Why Google Stores Billions of Lines of Code in a Single Repository* (Communications of the ACM, 2016). According to its abstract, the monolithic repository is the common source of truth for tens of thousands of developers around the world, and the paper covers the scale of the codebase, the custom-built repository, the reasons for the model and its advantages and trade-offs.

The paper names the properties Google values most:

* **One version of everything.** There is no choice between library versions, so no diamond dependency problems.
* **Atomic changes.** An API and all its callers change in one commit.
* **Large-scale refactoring.** Because all callers are in the same tree, a change can be applied to the whole codebase at once.
* **Visibility and reuse.** Engineers find existing code, and cross-team collaboration needs no repo setup.
* **Trunk-based development.** Almost everybody works at the head, with short-lived changes.

It also names the costs: the tooling is a major investment (custom version control, a cloud-based build system, code review and test infrastructure), the repository is hard to browse without good search, and unused or deprecated code and dependencies must be actively kept in check. Google's approach is not a recipe for a smaller company; the paper is explicit that it fits Google's scale and tooling.

## Value for AI coding

For a coding agent the monorepo has the property that matters most: **everything a change affects is in one place.**

| What the agent needs | In a monorepo | With many repos |
|---|---|---|
| Find all callers of what it changes | Search the tree | Not visible from one repo |
| Change an API and its users together | One session, one change | One session per repo, a person carries the context |
| Check that the change fits | Build and test the affected part | Only after merge or release |
| Know the conventions | Often one set of rules | One set per repo |
| Follow a dependency into its source | The code is there | Only the released artefact |

This is also why the context an agent receives is better in a monorepo: it can read the library, the callers and their tests together, and it can verify its change against them. Agents are unusually good at the mechanical parts of a cross-cutting change (finding all places, editing them consistently), so the benefit grows with the number of places.

The limits are practical. A very large monorepo does not fit into the context of a model, so the agent still depends on search and on an instruction file that points to the relevant parts.

## Synthetic monorepos

Most organizations have many repositories already and cannot move them into one. A **synthetic monorepo** (also called a virtual monorepo) tries to give the benefits of a monorepo on top of the existing repositories. A tool or service typically

* assembles the repositories into one working tree or view,
* builds a **cross-repo dependency graph**, so that it knows which repos a change affects,
* builds and tests the affected repos together,
* and helps to merge the related changes of several repos.

This sounds close to the real thing, but the repositories are still separate and that causes complexity:

* **No atomic change.** The changes are still several commits in several repos. Merges happen one after the other, so for a short time only some of them are in.
* **Connecting the repos.** Every repo must be registered, and the tool needs to understand its build system to derive dependencies. Mixed build systems make this harder.
* **Keeping the graph correct.** A generated graph is only as good as the build files. Dependencies outside of them, such as a shared database, message formats or file layouts, do not appear in it.
* **CI across repos.** A pipeline that checks out matching branches of several repos and builds them together is a project of its own, including permissions, caching and cost.
* **Coordinated merge.** Merging many linked changes in the right order, with failures in between, needs an orchestrator that can be re-run safely.
* **Versions and releases.** Each repo still has its own version and release. The tool must decide against which version of a neighbour a change is built.
* **Permissions and identity.** One view over repos with different access rules must respect each of them.
* **A new dependency.** The tool becomes critical infrastructure. If it is unavailable or abandoned, the way of working goes with it.

A synthetic monorepo is therefore a way to get *some* monorepo properties without the migration, and it pays for that with tooling and operations.

## The workspace is only a workaround

The [lightweight workspace](workspace-for-ai-coding.md) is a smaller step in the same direction: a git repo with a repo list, a script and an agent instruction file. It gives an agent a view of all related repos and a shared branch name, and nothing more.

!!! warning "A workaround, not a replacement"
    The workspace does not make the repos a monorepo. It gives no atomic change, no generated dependency graph, no cross-repo check and no single history. It only gets the agent into the position of seeing the code that is affected. It is meant to bridge the time until a real decision is made, and for understanding what is worth building.

Which way to go afterwards depends on the situation:

* **Stay with the workspace**, if the number of repos is small and changes across them are rare.
* **A synthetic monorepo tool**, if there are too many repos for a hand-written map and the cross-repo checks are worth the tooling.
* **A real monorepo**, if most changes touch several repos anyway and the build, CI and release setup can be migrated.

## Sources

1. Rachel Potvin, Josh Levenberg: *Why Google Stores Billions of Lines of Code in a Single Repository*. Communications of the ACM 59(7), 2016. <https://research.google/pubs/why-google-stores-billions-of-lines-of-code-in-a-single-repository/> (DOI: <https://doi.org/10.1145/2854146>)
