# Atelier Skills

A small set of agent skills for everyday development work with Claude Code and Codex: from a rough idea to a verified, shipped change.

## Quick start

```bash
node scripts/link-skills.mjs
```

This links every skill as a global user skill. See [docs/install.md](docs/install.md) for details.

## Skills

- ✅ Stable: well tested in daily use.
- 🧪 Experimental: work in progress, can change.
- \*: runs only when you call it by name (for example, `/handoff-task`).

### Define

| Skill                                   | Use it when…                                                             | Status          |
| --------------------------------------- | ------------------------------------------------------------------------ | --------------- |
| [prepare-spec](skills/prepare-spec)     | You have a rough idea and want an approved `SPEC.md` an agent can build. | ✅ Stable       |
| [prototype-idea](skills/prototype-idea) | You want a quick spike to see an idea work or explore solutions.         | 🧪 Experimental |

### Build

| Skill                                   | Use it when…                                                                    | Status    |
| --------------------------------------- | ------------------------------------------------------------------------------- | --------- |
| [implement-spec](skills/implement-spec) | You have a spec (file, paste, or GitHub issue) and want it built and verified.  | ✅ Stable |
| [fix-issues](skills/fix-issues)         | You have a list of bugs, TODOs, or review findings to fix one commit at a time. | ✅ Stable |

### Verify

| Skill                                                   | Use it when…                                                      | Status    |
| ------------------------------------------------------- | ----------------------------------------------------------------- | --------- |
| [summarize-changes](skills/summarize-changes)           | You want a one-screen overview of a PR, branch, or local changes. | ✅ Stable |
| [verify-in-practice](skills/verify-in-practice)         | You want proof that a change does what it claims, by running it.  | ✅ Stable |
| [verify-review-findings](skills/verify-review-findings) | You got review comments and want to know which ones are real.     | ✅ Stable |

### Tooling

| Skill                                       | Use it when…                                                     | Status          |
| ------------------------------------------- | ---------------------------------------------------------------- | --------------- |
| [prepare-worktree](skills/prepare-worktree) | You want a ready git worktree for parallel work on a branch.     | 🧪 Experimental |
| [handoff-task](skills/handoff-task) \*      | You want copy-ready prompts to hand tasks off to other agents.   | 🧪 Experimental |
| [post-to-gh](skills/post-to-gh) \*          | You want to share session findings as a GitHub comment or issue. | 🧪 Experimental |

### Insights

| Skill                                        | Use it when…                                                          | Status          |
| -------------------------------------------- | --------------------------------------------------------------------- | --------------- |
| [session-summary](skills/session-summary) \* | You want to see subagents, models, costs, and durations of a session. | 🧪 Experimental |
| [session-retro](skills/session-retro) \*     | You want evidence-based ideas to improve how a session went.          | 🧪 Experimental |

## A typical flow

1. `prepare-spec` → turn the idea into `SPEC.md`.
2. `implement-spec` → build it.
3. `summarize-changes` and `verify-in-practice` → understand and prove the change.
4. Code review → run a code review skill of your choice (for example, `/code-review` in Claude Code, or Matt Pocock's code review skill).
5. `verify-review-findings` → filter the review comments, then `fix-issues` → fix the real ones.

## Contributing

- Package manager: pnpm. Run `pnpm format`, `pnpm lint`, and `pnpm test` before you finish a change.
- Authoring guides: [skills](docs/agent/skill-authoring.md), [scripts](docs/agent/script-authoring.md), [tests](docs/agent/testing.md).
