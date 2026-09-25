---
description: Generate a self-contained hand-off prompt of this project and session for another AI
argument-hint: "[optional: target AI, language, focus, e.g. chatgpt / english / only the backend]"
---

Write a hand-off prompt so a different AI (ChatGPT, Gemini, another Claude, ...) that has never seen this project can either rebuild it or continue the work. Extra wishes from the user: $ARGUMENTS

The prompt is built from two real sources. Never invent facts, files, versions or progress.

**1. The project on disk (working directory)**
- Read `README*`, the manifest(s) (`package.json`, `plugin.json`, `fabric.mod.json`, `pyproject.toml`, `build.gradle`, `Cargo.toml`, ...), config files, and `CLAUDE.md` if present.
- Map the layout: list the file tree (skip `node_modules`, `.git`, `build`, `dist`, caches). Read the key source files enough to describe what each does; for large files read only the parts needed.
- If it is a git repo: `git log --oneline -15`, `git status --short`, `git remote get-url origin`. If not a repo, say so.
- Note exact versions, commands to build/run/test, and dependencies as found.

**2. This conversation**
- What the user asked for, in order; what was built or changed; decisions made and why; approaches tried and rejected; bugs found and how they were fixed.
- What is verified (tests run, output measured) versus written but never run - state this honestly.
- What is still open: unfinished tasks, known bugs, next steps the user mentioned.
- Standing user preferences and constraints stated in this session (coding rules, "do not do X").

**Language:** language of the user's request (German if they wrote German), unless $ARGUMENTS says otherwise. Code, paths and commands stay verbatim.

**Structure of the prompt** (address the other AI directly, second person, so it can be pasted as the first message):
1. `# Role & goal` - one paragraph: what the project is and what the AI must do (continue / rebuild), plus the immediate next task.
2. `## Project overview` - purpose, tech stack, exact versions.
3. `## File structure` - tree with one-line purpose per relevant file.
4. `## Current state` - done and verified / done but untested / broken / not started.
5. `## Decisions & constraints` - design decisions with reasons, rules the user set, things not to change.
6. `## How to build & run` - exact commands.
7. `## Next steps` - ordered, concrete.
8. `## Key code` - only the short essential snippets or signatures the other AI cannot guess (no full-file dumps unless the project is tiny and the user asked for it).

Rules: no secrets (tokens, API keys, passwords, webhook URLs) - replace with `<REDACTED>` and note that they are needed. No placeholders like "TODO fill in"; omit a section if nothing real exists for it. Keep it as long as needed to be self-contained but no longer; if over ~6000 words, drop low-value detail and say the omitted parts can be read from the repo.

**Output:**
1. Save the prompt to `tellai-prompt.md` in the project root (overwrite the previous one).
2. Show the exact same text once in a single fenced block (use a 4-backtick ````markdown fence since the prompt contains code fences) so it can be copied 1:1, followed by one line: word count.
3. Do not send it anywhere yourself; tell the user to paste it into the other AI.
