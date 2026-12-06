# AGENTS.md

## Project

A personal manual/notes on the OpenCode coding agent, kept as one long Markdown file: `Readme.md`. There is no application code, no build, no tests. The deliverable is prose, and the owner edits it using OpenCode itself.

## Editing the manual

- Everything lives in `Readme.md`. Don't split it into multiple files unless asked.
- Add new material as a new `#` section, or under the existing section it belongs to. Follow the current ordering of topics.
- Match the existing style:
  - `#` for major topics, `##` for subtopics.
  - Bullet lists for details, fenced code blocks (`json`, `markdown`, `jsx`) for examples.
  - Inline `code` for commands, settings, tool names, and paths.
- Preserve the author's voice: informal, opinionated, with asides ("Users comments") and 🔥 markers for favorite features.
- Make the smallest diff that satisfies the request. Don't rewrite or reformat unrelated sections.
- Keep examples copy-pasteable, and use `{env:VAR}` / `{file:...}` placeholders instead of real secrets.

## Accuracy

- The manual documents OpenCode (v2). When unsure about a setting, command, default, or shortcut, check https://opencode.ai/v2/docs or https://github.com/anomalyco/opencode rather than guessing.
- Keep facts and personal opinion clearly separated; opinions belong in asides.

## Verification

- No tests or linters exist. After editing, re-read the changed section and check the Markdown is sound: balanced code fences, valid links, consistent heading levels.
- `git diff` should show only the intended changes.

## Git

- Never stage or commit unless asked. Leave changes unstaged for review.
- When asked to commit, use a short single-line message in the existing style (e.g. `Update notes`, `Document session storage`).
