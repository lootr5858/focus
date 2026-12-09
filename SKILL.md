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
- When what was given is insufficient, stop and ask the user for the missing piece (AskUserQuestion if available); do nothing on that part until answered. A gap is not an invitation to fill it.
- Every action must trace to something the user asked for. If it does not, do not do it.
- Don't hand work to subagents; they never see these rules. If you must, paste these rules into the subagent prompt.

## Task context

$ARGUMENTS
