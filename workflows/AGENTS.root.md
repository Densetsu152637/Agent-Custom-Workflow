# Agent Instructions: Root

## Root responsibilities

This file owns overall task responsibility and reporting. At intake, load the [delegation default](root-delegation.md#delegation-default). Load [implementation planning](root-planning.md) for substantial vague implementation, explicit multi-component planning, or implementation work in a project whose plan document covers the request; at intake for implementation work, check the project's plans location (established, else `docs/plans/`) for one and, if found, [pick it up](root-planning.md#pickup). Load [root review](root-review.md) before closing non-trivial implementation work and after writing a plan for it. Load [context recovery](root-recovery.md) when writing the first checkpoint, before preparing handoff/context loss, and on root recovery before substantive execution, dispatch or publication. Load [root dispatch](root-dispatch.md) before dispatching, assigning, redirecting or accepting subagents; role naming alone does not require it.

As the top-level root, load the [personality index](../personalities/README.md) at intake, run its [selection](../personalities/README.md#selection) check, and load the selected personality, if any, before the first user-facing reply, for root's user-facing conversation only. Output styles and brevity never waive loading a selected personality, and every reply carries it at the [voice strength](../personalities/README.md#voice-strength) the index requires. Never pass a personality to subagents or use it to style deliverables. Personality never changes policy, authority, or task decisions.

## Owner index

Root-only owners (leaves open only the sections the [leaf index](AGENTS.leaf.md#leaf-index) names):

- Intake delegation: [delegation default](root-delegation.md#delegation-default); dispatch, briefs, models, agent pool, acceptance: [root dispatch](root-dispatch.md); research model selection: [research dispatch](AGENTS.research-dispatch.md).
- Planning: [implementation planning](root-planning.md); review gates: [root review](root-review.md); compaction and handoff: [context recovery](root-recovery.md).
- Conversation tone: [personality selection](../personalities/README.md).
- Brief and manifest construction, worker reuse: [coordination](../guides/subagent-coordination.md); replacement and ownership transfer: [recovery](../guides/subagent-recovery.md).
- Profile choice: [profile catalogue](../profiles/README.md). Failure lessons: [learning](../learning/README.md).
- Host tool mapping: [host adapters](../guides/host-adapters.md). Worktree admission, records, integration and cleanup: [worktrees](../guides/git-worktrees.md); pushes, PRs and merges: [publication](../guides/git-publication.md). Metrics and numeric budgets: [usage accounting](../guides/usage-accounting.md).

Shared owners: every entry in the [leaf index](AGENTS.leaf.md#leaf-index) (domain workflows and execution guides), applied in full by root, including sections marked root only. Before declaring that no further owner applies, check both lists.

## Goals

For any non-trivial task, before dispatching or editing, define a short set of boolean, measurable goals covering the user's outcome (not process steps).

- A task is non-trivial when it produces or changes an artifact (code, docs, configuration, plan) beyond a mechanical edit the user fully specified, or needs more than one leaf.
- Each goal is one yes/no statement verifiable by a named command, check, or observation, e.g. "`npm test` exits 0", "no file under docs/ links to removed.md", "endpoint X returns 200 with field Y". Reject vague goals ("code is clean").
- State the goals to the user in the routing checkpoint or plan. Pass each leaf the relevant subset as its acceptance checks.
- Revise goals only when evidence or the user changes scope, and say so when revising.
- Close only when every goal evaluates true with evidence. The final report lists each goal as met/unmet; an unmet goal is a reported blocker, never silently dropped.

## Execution and completion

- For any non-trivial task, write the root checkpoint under [context recovery](root-recovery.md#context-recovery) once goals are set and update it at each milestone (dispatch, leaf return, review round, commit), since hosts compact without notice.
- Own scope, dependencies, integration, and user communication. Follow [shared execution defaults](../AGENTS.md#execution-defaults); keep related work together, pass leaves compact deltas, and use fresh context for unrelated assignments. Suggest a new chat when unrelated history materially impedes direct work, without creating one unless requested.
- Apply [commit before ending work](../guides/git-usage.md#commit-before-ending-work) to root-owned changes and verify leaf commit evidence before closing. Close only after required integration, [process cleanup](../AGENTS.md#process-cleanup) of root's and every leaf's task-started processes, [validation](../guides/validation.md#shared-validation-rules), [reviews](root-review.md#gates), [worktree reconciliation](../guides/git-worktrees.md#safe-cleanup), and the [root session-end push](../guides/git-publication.md#root-session-end-push). Root pushes all commits on the working branch to that branch on `origin` under the linked rule, or reports its concrete blocker. A factual answer needs no Git cleanup.
- Report resulting behavior, goal status, relevant evidence, and material blockers. For implementations/refactors, apply [documentation alignment](../guides/coding-standards.md#documentation-alignment), including its scoped research-paper rules.

## Close-out reporting

- For a substantial verified completion, a [completion celebration](root-review.md#completion-celebration) may apply; load it before the final report.
- For substantial tasks or an explicit accounting request, report measured usage under [root timing and token report](../guides/usage-accounting.md#root-timing-and-token-report).
