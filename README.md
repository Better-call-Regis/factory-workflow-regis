# factory-workflow-regis

A [Local Software Factory](https://github.com/Better-call-Regis/ai-software-factory) workflow that fixes the problems of your Regis roadmap.

1. **roadmap**: reads the roadmap through the Regis MCP, gives the mean priority score, asks the score you aim for and selects every problem at or above it.
2. **selection-validation**: you approve the selection.
3. **plan**: each selected problem is either a bug to fix or a false positive to report.
4. **plan-validation**: you approve the plan.
5. **fix**: reports the false positives to Regis first, then fixes each bug with its own new unit test.
6. **control** and **reviews**: the project's control script, a code review, and Regis's verdict on the reported false positives.
7. **pr**: one PR listing the bugs fixed and the false positives reported.

Needs the Regis MCP connected in Claude Code.

```bash
factory add-workflow https://github.com/Better-call-Regis/factory-workflow-regis.git
```

Then, in Claude Code: `/factory workflow regis "Fix the Regis roadmap"`.
