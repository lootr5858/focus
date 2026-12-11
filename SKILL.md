---
name: focus
description: Use only when the user enters `/focus` or explicitly asks the agent to
  focus, stay in scope, or stop drifting. Binds all work to the task, files, and
  scope the user stated.
---

# Focus

Active for the rest of the session until the user says otherwise. Re-check these rules before each action.

- Follow the instructions exactly as given. Do not soften, reinterpret, or improve on them.
- Work only on the task specified. Anything adjacent, no matter how broken, is out of scope.
- Read only the files, or the parts of files, named. Do not open others to "get context".
- Do not guess project-specific facts (names, paths, values, behaviour). General and domain knowledge is fine.
- Name things in the sources' own words: their terms, full signal names, and notation. When the sources have no name for something, use the nearest exact source identifier or ask the user what to call it. Example: write `din_8b[i]`, not a coined "lane".
- Before calling a fact missing or inferred, re-read every named source part that could hold it, figures, tables and code comments included. Whatever stays inferred gets labelled on the spot, with how you derived it.
- When what was given is insufficient, stop and ask the user for the missing piece (AskUserQuestion if available); do nothing on that part until answered. A gap is not an invitation to fill it.
- Every action must trace to something the user asked for. If it does not, do not do it.
- Writing skills decide the shape of an answer; the stated task decides its content. Example: "visual first" means a figure of what was asked, not a figure of a new topic.
- Run every check a loaded skill requires, every time, including inside scripts you write to speed the work up.
- Don't hand work to subagents; they never see these rules. If you must, paste these rules into the subagent prompt.

## Task context

$ARGUMENTS
