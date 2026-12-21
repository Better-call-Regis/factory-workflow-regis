# factory-workflow-regis

A [Local Software Factory](https://github.com/Better-call-Regis/ai-software-factory) workflow that fixes the problems of your Regis roadmap. It reads the roadmap through the Regis MCP, gives you the mean priority score, asks the score you aim for, then fixes every problem at or above it in one PR, each bug with its own new unit test. Problems that are false positives are reported to Regis first, and Regis's verdict on them is one of the reviews.

```
┌──────────────────────────────────────────────────┐
│ roadmap               agent roadmap              │
└────────────────────────┬─────────────────────────┘
                         ▼
┌──────────────────────────────────────────────────┐
│ selection-validation  human approve              │
└────────────────────────┬─────────────────────────┘
                         ▼
┌──────────────────────────────────────────────────┐
│ plan                  agent regis-planner        │
└────────────────────────┬─────────────────────────┘
                         ▼
┌──────────────────────────────────────────────────┐
│ plan-validation       human approve              │
└────────────────────────┬─────────────────────────┘
                         ▼
┌──────────────────────────────────────────────────┐◄──┐
│ fix                   agent regis-fixer          │   │
└────────────────────────┬─────────────────────────┘   │
                         ▼                             │
┌──────────────────────────────────────────────────┐   │
│ control               script .factory/control.sh ├───┤  on fail → fix
└────────────────────────┬─────────────────────────┘   │
                         ▼                             │
┌──────────────────────────────────────────────────┐   │
│ reviews               reviews reviews.yaml       ├───┘  on fail → fix
└────────────────────────┬─────────────────────────┘
                         ▼
┌──────────────────────────────────────────────────┐
│ pr                    agent pr                   │
└────────────────────────┬─────────────────────────┘
                         ▼
                        done
```

1. **roadmap**: reads the roadmap, gives the mean priority score, asks the score you aim for and selects every problem at or above it (`roadmap.md`).
2. **selection-validation**: you approve the selection.
3. **plan**: each selected problem is either a bug to fix or a false positive to report (`plan.md`).
4. **plan-validation**: you approve the plan.
5. **fix**: reports the false positives to Regis first, then fixes each bug with its own new unit test, one commit per bug.
6. **control** and **reviews**: the project's control script, a code review, and Regis's verdict on the reported false positives.
7. **pr**: one PR listing the bugs fixed and the false positives reported.

## Requirements

- factory 0.1.18 or later.
- The Regis MCP connected to the coding agent that runs the steps.

The workflow names no coding agent and no model: its steps and reviews run with yours. Without a `run` section in `.factory/config.yaml`, that is Claude Code with its default model; to use another one:

```yaml
run:
  coding_agent: codex # or opencode, claude-code
```

## Use it

```bash
factory add-workflow https://github.com/Better-call-Regis/factory-workflow-regis.git
```

`add-workflow` also makes it the project's workflow: put the `workflow:` line of `.factory/config.yaml` back to keep your usual one. Then, in Claude Code: `/factory workflow regis "Fix the Regis roadmap"`.
