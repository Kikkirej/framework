# Lightweight Workspace for AI Coding Across Repositories

!!! info "Made with Claude"
    This chapter was drafted with the help of Claude (AI assistant by Anthropic) from a concept draft and then reviewed and decided on by the author. The concept was tried on a real project, see [Trial](#trial).

!!! warning "A workaround"
    The workspace is a workaround, not a monorepo. It gives an agent the view of all related repos, but no atomic change, no generated dependency graph and no single history. See [Monorepos, Synthetic Monorepos and AI Coding](monorepo.md) for what a monorepo is and when to move on.

!!! tip "TL;DR"
    A small git repo (the **workspace**) lists the repos that belong together, clones them into one folder and tells the coding agent how they relate. The agent is started in that folder, so it sees all affected code instead of one repo. Changes across repos share a branch name and get one merge request per repo. Nothing in the existing repos, CI or releases changes. It is a cheap workaround that gives most of a monorepo's context for AI coding, but no atomic changes.

## Summary

Coding agents work best when they can see all the code a change affects. With many separate repositories, they can't. A synthetic monorepo solves this with a tool that connects the repositories through a shared dependency graph.

This concept gets most of that benefit with a small git repository, a shell script and an instruction file. The existing repositories, their CI and their releases stay as they are. A check across repositories and a coordinated merge can be added later, if they turn out to be needed.

## Trial

The concept was tried on a real older project with 13 repositories. The [workspace repo of the trial](https://github.com/ProjectAlexandria/monorepo-workspace) is public and can serve as a starting point. The workspace repo contained `AGENTS.md`, `CLAUDE.md`, `repos.txt` and the `ws` script with the commands `setup`, `status`, `list`, `start`, `push` and `build`.

What the trial showed:

* **Stage 1 works with no change to the existing repos.** Setup, shared branch names and the agent instructions were enough to make a change across repos from one session.
* **The most useful part of `AGENTS.md` was the list of couplings that do not show up in the build,** more than the repo map. Examples are shared message or topic names, a database schema declared separately by each service, shared file layouts, configuration keys and deployment files. An agent only finds them if they are written down.
* **Green per-repo builds proved little.** Every build passed, yet several services failed at startup.
* **A small script can do much of stages 2 and 3.** It opened one linked PR per repo, waited for green checks and merged in dependency order. The workspace has no `ws pr` and `ws merge` yet; they would be the next commands.

## What changes for the developer

* **Start in the workspace, not in a single repo.** Open the agent at the workspace root; it sees all related repos and the repo map.
* **Use `./ws` for the routine steps.** `setup` to get the repos, `start` to create the same branch everywhere, `push` to push all of them.
* **Name the branch once.** The same branch name in every affected repo is what links the changes.
* **Describe a cross-repo change in one session.** The agent can edit a library and its users together and build them in dependency order, instead of one session per repo.
* **Nothing else changes.** Each repo keeps its own MRs, reviews, CI and releases. Merge libraries first.
* **Keep the repo map current.** A new dependency or repo belongs in `AGENTS.md`, so the agent finds it next time.

## The problem

* An agent started in one repository doesn't see who uses the code it changes.
* A change across several repositories needs several sessions, and a person has to carry the context from one to the next.
* Nothing shows that the changes fit together until they are merged or released.

Moving everything into one real monorepo would fix this, but it means migrating CI, releases and permissions first.

## The idea

![Separate repositories, workspace (synthetic monorepo) and monorepo: what a coding agent can see](img/workspace-connections.svg)

A separate **workspace repository** knows which repositories belong together. Its setup command clones them into a subfolder, and the agent starts at the top.

```text
workspace/
├── AGENTS.md     # rules and repo map for coding agents
├── CLAUDE.md     # loads AGENTS.md in Claude Code
├── repos.txt     # git URLs in dependency order, libraries first
├── ws            # the commands
└── repos/        # the cloned repos, ignored by the workspace repo
    ├── shared-lib/
    ├── service-a/
    └── service-b/
```

```mermaid
graph TD
  W[Workspace repo<br/>AGENTS.md, repos.txt, ws] -->|ws setup clones| L[repos/shared-lib]
  W --> A[repos/service-a]
  W --> B[repos/service-b]
  A -->|uses| L
  B -->|uses| L
  AG[Coding agent] -->|starts at the top| W
```

Three decisions keep it simple:

1. **The repos stay the source of truth.** The workspace holds no product code and no pinned versions, so nothing has to be kept in sync.
2. **The branch name is the link.** Repos that change together use the same branch name. No other bookkeeping is needed.
3. **Dependencies are written down, not calculated.** The repo map in `AGENTS.md` says what each repo does, what it uses and how to build it.

## How a change works

| Step | What happens |
|---|---|
| 1. Set up | `./ws setup` clones missing repos and updates the others |
| 2. Start | `./ws start feature/ABC-123 shared-lib service-a` creates the branch in the affected repos |
| 3. Change | The agent edits, builds and tests in dependency order, and commits in each repo |
| 4. Push | `./ws push feature/ABC-123` pushes every repo that has commits on the branch |
| 5. Review | Each repo gets its own merge request (MR), linked to the others |
| 6. Merge | MRs are merged in dependency order, libraries first |
| 7. Release | Each repo releases as it does today |

## Stages

Each stage is useful on its own. The next one is only worth building when its trigger occurs.

| Stage | Adds | Trigger |
|---|---|---|
| 1. Workspace | Setup, shared branches, agent instructions | Start here |
| 2. Shared check | Every MR builds the matching branches of all repos together | A change breaks another repo after the merge |
| 3. Merge orchestrator | A CI job merges all linked MRs once every one is approved and green | Merging by hand becomes a burden or goes wrong |

**Shared check.** An MR in any repo starts a pipeline in the workspace repo. It checks out the same branch in every repo that has it, uses the default branch for the rest, and builds everything together. It must also start the services and run a smoke test: in the trial, every per-repo build was green, yet several services failed at startup.

**Merge orchestrator.** A label on one MR starts it. The job collects the MRs with the same branch name and merges nothing until all of them are approved, green and free of conflicts. It stops if a repo has the branch but no MR. It can be run again after a failure and then skips what is already merged. Stage 2 should come first, because its result is what "green" means here. In the trial, a small script opened one linked PR per repo, waited for green checks and merged in dependency order.

## Comparison

| | Workspace (this concept) | Synthetic monorepo tool | Real monorepo |
|---|---|---|---|
| Agent sees all code | Yes | Yes | Yes |
| Dependency graph | Written by hand | Generated | From the build tool |
| MRs per change | One per repo | One per repo | One |
| Atomic change | No | No | Yes |
| Check across repos | Stage 2 | Depends on the tool | Yes |
| Changes to existing repos | None in stage 1 | Repos must be connected | Full migration |
| Extra infrastructure | None in stage 1, CI jobs later | A tool or service to run or buy | None |
| Way back | Delete the workspace repo | Disconnect the tool | Hard |

Git submodules were considered as well. They pin exact commits, but every change then needs a second commit in the parent repo, and parallel changes to the same submodule conflict.

## Limits

* **Changes are not atomic.** For a short time, only some of the MRs are merged. Library changes should therefore be backward compatible where possible.
* **The repo map can go out of date.** The agent then misses affected repos. The map needs an owner, or a job that generates it from the build files. In the trial it drifted within days. Facts that can be read from the build files and the code should be generated, not written by hand.
* **Rules are not enforced.** Until stage 2, `AGENTS.md` is only guidance. Protected branches in each repo remain necessary.
* **It suits a limited number of repos.** With very many, cloning, building and describing everything by hand becomes a burden. The trial with 13 repos stayed manageable.
* **`git clean -ffdx` in the workspace root deletes the clones**, including work that has not been pushed.

## When to choose something else

* **A synthetic monorepo tool**, if there are too many repos for a repo map written by hand, or if impact analysis has to be automatic.
* **A real monorepo**, if most changes touch several repos anyway and releases can be moved.

Little is lost by starting here: the repo map, the dependency order and the shared build are useful for either move.

## Trying it out

A way to try the idea on a small scale:

1. Choose the 3 to 5 repos that change together most often.
2. List them in `repos.txt` and fill in the repo map.
3. Make a few real changes across repos with an agent.
4. Look at these questions to see whether stage 2 is needed:
    * Did the agent find every affected repo?
    * How often did something break only after the merge?
    * How much time did coordinating the MRs take?

## Open points

* GitLab or GitHub? This decides how stages 2 and 3 are built.
* Maven, Gradle or both? This decides how the shared build is set up.
* Who owns the repo map?
