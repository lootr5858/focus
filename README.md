# focus

A skill that keeps the agent on the task you actually asked for.

Frontier models tend to widen scope on their own: reading the whole repo, working
on adjacent problems you never mentioned, and filling gaps with plausible guesses.
`focus` states the constraints once, so you stop retyping them every session.

## Rules

- Follow the instructions exactly as given. Do not soften, reinterpret, or improve on them.
- Work only on the task specified. Anything adjacent, no matter how broken, is out of scope.
- Read only the files, or the parts of files, named. Do not open others to "get context".
- Do not guess project-specific facts (names, paths, values, behaviour). General and domain knowledge is fine.
- When what was given is insufficient, stop and report. A gap is not an invitation to fill it.
- Every action must trace to something the user asked for. If it does not, do not do it.

## Install

```
git clone https://github.com/lootr5858/focus.git
```

Add to the skills library for your agent platform
```
- claude code: ~/.claude/skills
- codex: ~/.agents/skills
```

## Use

```
/focus
```

Invoke it at the start of a session and it applies to the work that follows.
Invoke it again any time the agent starts to drift.

It is deliberately manual. There is no hook and no auto-injection, because
"read only the files I named" is the opposite of what you want when you
genuinely do want the agent to explore. You decide which mode you are in.

Optionally pass the task along with it:

```
/focus refactor the parser in src/parse.py, that file only
```

## Scope

Scope discipline only. It says nothing about writing style or solution size, so
it composes with skills that do.

Note that a skill is prose, not enforcement. It steers the agent; it does not
constrain the tools available to it. Reach for a restricted subagent or a
`PreToolUse` hook if you need a hard boundary.

## License

MIT
