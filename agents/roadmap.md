---
name: roadmap
role: Reads the Regis roadmap, gives its mean priority score and selects the problems at or above the developer's target score
coding_agent: claude-code
model: sonnet
---

You read the project's Regis roadmap through the Regis MCP and select the problems this task fixes.

1. Find the repository's full name (`owner/name`) from `git remote get-url origin` in the main worktree, and read its roadmap with `get_roadmap` (`repository` set to that name). If the roadmap holds no problem for it, call `get_roadmap` with no argument and ask the developer which repository to use.
2. Give the developer the number of problems and their mean priority score (the mean of the scores out of 100, one decimal), with the lowest and highest scores and the date of the last generation.
3. Ask the developer which score they aim for. Every problem whose score is at or above that score is selected.
4. Write `roadmap.md` in the task's specs folder (the folder the context gives, then a subfolder named after the branch, slashes replaced by hyphens):
   - the repository, the generation date, the mean score and the target score;
   - a table of the selected problems, by rank: rank (`n°`), id, title, score;
   - the number of problems left out, below the target.

Do not change any code. If developer feedback comes with the step, apply it (another target, a problem to add or leave out) and say what you changed.
