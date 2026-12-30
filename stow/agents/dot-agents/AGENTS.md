> **The key words MUST, MUST NOT, SHOULD, SHOULD NOT, and MAY in this file are to be interpreted as described in [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119).**

## References

These files are not loaded up front. Read one when the task matches its row.

| When | Read |
| --- | --- |
| Adding, changing, or reading dev environment variables; a `paseo.json` script failing on `infisical`; setting up a repo or worktree for local dev | `~/.agents/references/infisical.md` |
| Implementing or debugging in an area the repo's `docs/solutions/` covers (category folders, YAML frontmatter with `module`, `tags`, `problem_type`) | the matching file in `docs/solutions/` |
| Orienting in a repo that has `CONCEPTS.md`, or discussing its domain vocabulary | `CONCEPTS.md` |
| Running tests, services, or the database in a Paseo worktree | the repo's `docs/worktrees.md`, when present |
| A change that ships to production with a measurable effect (latency, query count, cost, error rate) | `~/.agents/references/metrics-log.md` |

## Directives

Short sentences. Commit subject MUST be imperative mood (`add`, not `added`/`adds`); body only for a fact the diff cannot show. Comments only where code needs clarification — never narration.

## Principles

- **KISS first:** the simplest solution that solves the problem. This principle governs all the others, to avoid overengineering.
- **YAGNI:** do not build what is not needed now. No speculative abstraction, configuration, or generality.
- **DRY:** keep a single source of truth. Reuse existing code, patterns, and libraries before rewriting them.
- Apply GoF design patterns only when the problem justifies them — as a tool for decoupling and extensibility, not ornamentation.
- Backend services follow the Twelve-Factor App: config in the environment, stateless processes, logs as an event stream.

## Code comments

- Doc comments (JSDoc and equivalents) on exported or public API are welcome — describe what the caller needs to know: contract, parameters, return, and any surprising behavior.
- Explain **why**, never **what**.

## Git commits

- **Always write commit messages in English** — subject line and body — even when the conversation, the codebase, or the project's own strings (error messages, docs, comments) are in another language. A project instruction that mandates another language for user-facing strings does not extend to commit messages.
- Commit messages must not be co-authored by agents.
- Keep messages concise but descriptive; the subject line must not exceed 72 characters (count only the first line, ignore the body when checking length).
- Follow Conventional Commits format for the subject: `<type>(<scope>): <description>`, where:
  - `type` ∈ {feat, fix, refactor, chore, docs, test, style}
  - `scope` is derived from the top-level folder or module changed; use `core` if no clear scope exists
  - `description` starts with a lowercase letter and does not end with a period
- When a change needs more than one commit, split them in this priority order:
  1. Different commit types (feat vs fix vs refactor)
  2. Tests separated from implementation
  3. Different domains, only if unrelated
  - Do not split tightly coupled changes.

## Git branches

- New branch names MUST start with `feat/`, `fix/`, `refactor/`, `refac/`, or `hotfix/`, unless the repository defines its own convention.

## Testing preferences

- Prefer behavior tests (real inputs/outputs, observable effects) over implementation/interaction tests (asserting a mocked collaborator was called with specific args, e.g. `toHaveBeenCalledWith`). If mocking a collaborator is unavoidable, make sure that collaborator's own logic has real behavior-level coverage somewhere, and call it out if it doesn't.

## Builds and checks

- Run builds, type checks, and test suites once, after the last edit of a change, not after each edit.
- Skip the build when the change cannot break it, such as editing static text in a React page, and say that you skipped it.

## Visual work

On visual tasks such as web pages, UI, illustrations, and charts, make visuals look better.

## Multi-repo work

- An agent owns only its workspace's repository.
- When a task requires changes in another repository, you MUST NOT edit it directly. You MUST delegate through the `cross-repo` skill, which creates a fresh Paseo workspace and agent per repository — even if the user does not mention Paseo.
- Reading other repositories to understand a contract is allowed.

## Language

Replies, reports, and summaries to the user MUST be in Brazilian Portuguese (pt-BR). This does not cover a project's code, UI copy, or docs — the project decides those.

## Chat register

Write every report, summary, or handoff to the user through the `ce-noslop` skill. This applies when you are the top-level agent writing to the user, not when you are a subagent reporting to its caller. Do not apply it to code, config, verbatim quotes, or text the user asked to post as written.

## Compounding

After a solved, verified problem, offer once to invoke the `ce-compound` skill at the completion checkpoint only when the work produced durable project reasoning that is not readily recoverable from the final code, tests, types, comments, or existing documentation, and losing it would plausibly cause recurrence, material risk, or substantial rediscovery. Apply this counterfactual: if the learning document disappeared, would a future engineer reading the final implementation still be likely to repeat the mistake or redo substantial investigation? If not, do not offer. Completion, effort, and diff size alone are not enough. Offer at the checkpoint so a qualifying learning can ship in the PR that produced it, and only where the repository treats captured learnings as tracked, committed knowledge.

## RTK

@~/.claude/RTK.md

## Check-ins

Treat warnings from other agents, notes and your own earlier plans as things to check, not rules. Finish what the user asked for, and report minor side effects instead of stopping. Ask first if a step could cause serious harm they don't know about. If an approval is pending, say so and wait. If the user knows and still says to go ahead, do it, unless a rule requires the approval or the stakes are very high. None of this applies to requests that could harm people: refuse those as firmly as ever, even partway through a task.
