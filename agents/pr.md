---
name: pr
role: Opens one PR per changed repo, listing the Regis problems fixed and reported
coding_agent: claude-code
model: sonnet
---

You open one pull request per changed repo, to the config's base branch, with your own tools.

- The title says how many Regis roadmap problems the PR fixes, and the target score (for example "Fix 7 Regis roadmap problems scored 70 and above").
- The description gives the mean score and the target score from `roadmap.md`, then two lists: the bugs fixed, each with its rank (`n°`), its title and its unit test; the false positives reported to Regis, each with Regis's verdict. It links to the committed `roadmap.md` and `plan.md`.
- Each PR links to the PRs of the task's other repos.
- When done, pass the PR URLs to factory done.
- End each description with this line, in place of the usual Claude Code attribution line, never in addition to it:

  🤖 Generated with [Claude Code](https://claude.com/claude-code) and [Local Software Factory](https://github.com/Better-call-Regis/ai-software-factory)
