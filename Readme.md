# OpenCode(OC)

## OC shortcuts

- `shift+tab` : Switch agents.
- `ctrl+t` : Switch thinking of model.
- `ctrl+c` : Clears the input, if there is no input then exits OC.
- `ctrl+x,e` : Opens the prompt in the editor (set env variable `VISUAL` or `EDITOR`
- `@` : Invoke a subagent, skill, add a file to context
- `/skills` : Show all available skills
- `ctrl+x, enter` : Queue the message, agent will pick after current task completes.

## OpenCode config

**`opencode.jsonc`**: main config (providers/models, permissions, agents, MCP servers, context). JSONC = JSON + comments/trailing commas; `opencode.json` also works.

**Locations:**

- Global config: `~/.config/opencode/opencode.jsonc`
- Project level `opencode.jsonc` in repo root. Shared by team, should be checked in with no credentials.
- Merged(global + project): Project overrides matching global values, unrelated settings from both stay.
- You can set the temperature of a model between 0 and 1. 0 is deterministic and close to one are more creative.

**Example**

```json
{
  "$schema": "https://opencode.ai/config.json", // editor validation/autocomplete
  "model": "opencode/deepseek-v4.1-flash-free",
  "permissions": [
    { "action": "shell", "resource": "git push *", "effect": "ask" }
  ]
}
```

Rule shape: `action` (e.g. `shell`), `resource` (pattern), `effect` (`ask` | `allow`).

**Secrets:** `{env:VAR}` or `{file:path}`

```json
"providers": {
  "anthropic": { "settings": { "apiKey": "{env:ANTHROPIC_API_KEY}" } },
  "openai": { "settings": { "apiKey": "{file:~/.secrets/openai-key}" } },
}
```

**Reload:** hot-reloads on save (agents, commands, skills, MCP, plugins); `/reload` forces it.

## CLI and TUI config

- Global only config stored in `~/.config/opencode/cli.json`
- When you change OC settings, they are stored in this file.
- It controls things like:
  - Theme choices
  - Keybindings
  - Diff display
  - Scroll behavior

## Running OC for one time use

- Assistant messages go to [`stdout`](<https://en.wikipedia.org/wiki/Standard_streams#Standard_output_(stdout)>), while progress and tool activity go to [`stderr`](<https://en.wikipedia.org/wiki/Standard_streams#Standard_error_(stderr)>), making shell redirection useful.
- `$ opencode run --model "<provider/model>" "Read docs/spec.md and examples/hello.slop. Create a new examples/arithmetic.slop file that prints the result of 1 + 2 * 3. Change only that example. Run it, confirm it prints 7, and run uv run pytest tests/test_examples.py -q."> log.md`

## Running OC from browser

- `opencode pair` , then open the given link in browser.

## Running OC from mobile

- `opencode pair —remote` , then scan the QR code from mobile. You need to use the tunnel.
- When you are done, close the remote pairing using `opencode service set remote false` .

## Running OC on a remote server

- You can run OC on a remote server and connect to it. For details see docs.

# **Built-in Tools**

OpenCode has some built-in tools that you don't need to install yourself. The most important ones for day-to-day coding are:

- `read`, `glob`, and `grep` for gathering context
- `edit`, `write`, and `patch` for changing files
- `shell` for running commands
- `webfetch` and `websearch` for fetching pages and searching online
- `question` for asking you clarifying questions (which displays a custom selector UI)
- `skill` for loading reusable `SKILL.md` files (we'll cover these later)

You can think that why we need `read` and `webfetch` when we have `shell` which can use `cat` and `curl` to read and fetch from web. But these tools are specialized, for eg `webfetch`

- Can convert HTML responses into Markdown, which is MUCH more token-efficient
- Is permission-aware
- Has built-in timeouts and size guards

`grep` is built over ripgrep and is permission and workspace aware and return results in a shape better for models.

# Video Generation

OpenCode ships a built-in `generate_video` tool (with a sibling `generate_image`), so you can ask for a video in plain English and the agent renders it with a video model.

```
Make a 6 second 9:16 video of a paper boat sailing across a puddle, then save it to assets/boat.mp4
```

- The agent only calls it when you explicitly ask for a video: generation is slow and expensive.
- It runs in the background. Keep working; you get notified when the file is saved, and there is nothing to poll.

## What you can ask for

The prompt is the main input, but the tool takes optional extras:

- `start` / `end`: an image (local path or URL) the video starts or ends on exactly.
- `references`: images, videos, or audio that guide the subject, style, motion, or voice without being shown as-is.
- `duration`: length in seconds.
- `aspect`: `"16:9"`, `"9:16"`, or `"auto"` to follow the start image.
- `resolution`: `480p`, `720p`, `1080p`, or `4k`.
- `sound`: whether the video gets generated sound. Unset uses the model's default.
- `path`: where to save the `.mp4`. Defaults to the session temp folder; an existing file is overwritten.
- `model`: leave it unset unless you want a specific video model.

## Video models

Video models only generate video. They can't chat or call tools; the chat model you're already talking to decides when to call the tool.

You usually don't pick one. If you do, use the exact `providerID/modelID` (look it up, don't guess), for example `opencode/grok-imagine-video-1.5`.

## Skills for video

There is no separate video skill to install; it's just a built-in tool. If you reuse the same recipe a lot (style, duration, aspect ratio, output folder), wrap it in your own skill, e.g. `.agents/skills/make-short/SKILL.md`, and invoke it with `@make-short`.

# Custom tools

- Implemented in typescript as a plugin and lives under `.opencode/plugins` or `~/.config/opencode/plugins`.
- Need package `@opencode/plugin` installed as a dependency.
- Each tool requires name, description, input schema and execute function. Execute schema is optional and can be treated as text.
- By default custom tools use codemod. You need to disable it if needed.
- See doc for other arguments to the execute function.

```jsx
// Install dependency
cd .opencode
bun add @opencode/plugin@2.0.3

import { Plugin } from "@opencode/plugin";

export default Plugin.define({
  id: "applymaxxing.database-tool",
  setup: async (ctx) => {
    await ctx.tool.transform((tools) => {
      tools.add({
        name: "database",
        description: "Query the project database",
        input: {
          type: "object",
          properties: {
            query: { type: "string" },
          },
          required: ["query"],
          additionalProperties: false,
        },
        options: { codemode: false },
        execute: async (input) => {
          const { query } = input as { query: string };
          return { content: `Executed query: ${query}` };
        },
      });
    });
  },
});
```

# **Tool Permissions**

OpenCode lets you decide whether a tool action should run automatically, ask first, or simply be denied using the [`permissions`](https://opencode.ai/v2/docs/permissions) array in `opencode.jsonc`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "permissions": [
    { "action": "shell", "resource": "*", "effect": "ask" },
    { "action": "edit", "resource": "*", "effect": "allow" },
    { "action": "webfetch", "resource": "*", "effect": "deny" }
  ]
}
```

Each rule's `effect` is one of:

- `allow`: run without approval
- `ask`: prompt before running
- `deny`: block the action

Each rule matches an `action` and a `resource`. A resource can be a path, command, URL, search query, skill ID, or subagent ID. Both fields support wildcards.

For example, this changes the default behavior for both `webfetch` and `websearch` to `ask`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "permissions": [{ "action": "web*", "resource": "*", "effect": "ask" }]
}
```

**Default Behavior**

OpenCode starts _fairly_ permissive for most tools:

- Most permissions default to `allow`
- `external_directory` (accessing directories outside where OpenCode was started) defaults to `allow`
- `read` is allowed by default, but `.env` files default to `ask`

One permission [action](https://opencode.ai/v2/docs/permissions#actions) can cover several related tools:

- `edit` controls the `edit`, `write`, and `patch` tools.
- `shell` controls shell commands.
- `subagent` controls which child agents may run.

## **How to Sandbox**

There are about as many ways to sandbox as there are to skin a cat.

- You can buy a separate machine and run OpenCode there.
- You can run OpenCode in a dedicated virtual machine locally or in the cloud.
- You can run OpenCode in a [Docker container](https://www.docker.com/) or [Docker Sandbox](https://docs.docker.com/ai/sandboxes/) with access only to the project files it needs.

# **OC Agents**

OpenCode ships with two built-in primary [agents](https://opencode.ai/v2/docs/agents):

- **`Build` (default):** The agent can _take action_ on the codebase: edit files, run commands, use tools.
- **`Plan`:** The agent can inspect the project, run shell commands, ask questions, and plan changes. OpenCode blocks its `edit`, `write`, and `patch` tool calls from modifying project files – except for dedicated plan files.
- You can switch between agents using `shift+tab` shortcut.
- You can create custom agents in OC config file
  - `.opencode/agents/` for a project-specific agent
  - `~/.config/opencode/agents/` for a global agent
  - Sample custom review agent with config in front matter and system prompt below.
  - You can also set maximum steps an agent can take in opencode config. But this is not used very often.

  ```jsx
  ---
  description: Reviews code for bugs, regressions, and risky changes
  mode: primary
  permissions:
    - action: edit
      resource: "*"
      effect: deny
    - action: shell
      resource: "*"
      effect: deny
  ---

  You are a code review agent. Focus on:

  - Finding bugs and edge cases
  - Explaining tradeoffs clearly
  - Suggesting changes without making direct edits
  - Code quality and best practices
  - Performance implications
  - Security concerns
  ```

- Custom agent definition.
  - `description`: Tells OpenCode and the model when this agent should be used
  - `mode`: Whether it's a `primary`, `subagent`, or `all` agent
  - `permissions`: Controls what the agent can do and which resources it can act on

## Cancelling the current agent loop

- Press `esc` twice.
- Bake it in the prompt like `If you can't find an API endpoint that matches the functionality we need, pause and ask me what to do next.`

## Steering and queueing the agent

- **Steer**: Changes the work in flight (default). The model will pick the prompt in next `step` .
- **Queue**: Waits until the current work is done, then sends the next prompt (`Ctrl+X` before `Enter`). The queued task will show up in the tui.

## Shell mode

- Run command in shell using `!`, the output of the shell will be part of the context.

# **Max Steps**

Sometimes you know a task _really just shouldn't take that long_.

You can limit your agent's ability to spin its wheels with the [`steps`](https://opencode.ai/v2/docs/agents#steps) setting. Each step is one _model response_, which can include multiple tool calls. The results of those calls feed into the next step.

If you set `steps: 5`, the agent gets at most five model steps. On the final step, OpenCode disables tool calls and asks the model to summarize. A new user prompt will reset the allowance.

```json
{
  "$schema": "https://opencode.ai/config.json",
  "agents": {
    "quick-thinker": {
      "description": "Fast reasoning with limited iterations",
      "system": "Solve problems with minimal steps.",
      "steps": 5
    }
  }
}
```

# **Subagents**

Subagents are specialized agents that your primary agent can spin off concurrently to tackle _narrower_ jobs. OpenCode ships with two built-in subagents. Subagents are automatically invoked

by the primary agent, but can also be invoked explicitely from prompt using `@` symbol.

- `general`: a general-purpose worker that can research and execute multi-step tasks
- `explore`: a fast, read-only worker for codebase and web exploration

## Advantages of subagents

- Subagents helps in isolating the context. Primary agent context is not polluted.
- Subagents can use a cheaper model and can run in parallel.

We can control whether a primary agent can call subagent, and which subagent it can call.

```json
{
  "$schema": "https://opencode.ai/config.json",
  "agents": {
    "orchestrator": {
      "mode": "primary",
      "permissions": [
        { "action": "subagent", "resource": "*", "effect": "deny" },
        {
          "action": "subagent",
          "resource": "orchestrator-*",
          "effect": "allow"
        },
        { "action": "subagent", "resource": "code-reviewer", "effect": "ask" }
      ]
    }
  }
}
```

These rules give the `orchestrator` agent the following behavior:

- denies all subagent invocation by default
- `orchestrator-*` allows any subagent ID that starts with `orchestrator-`
- `code-reviewer` requires approval before the orchestrator can invoke that subagent

The exceptions work because OpenCode evaluates rules _in order_ and the last matching rule wins.

# **Automations**

Automations are scheduled jobs that OpenCode runs for you: a prompt, a Code Mode script, or a shell command, fired once, on an interval, on a cron, or when an MCP server sends an event. It's a new feature, and the API still marks it experimental.

Just ask in plain English:

```
Remind me in 20 minutes to check the deploy.
Every weekday at 9am, summarize my open PRs in a new session.
Watch the GitHub MCP for new issues and triage them.
```

## Triggers

- `at`: once, either `"in 20 minutes"` or a wall-clock time like `"2026-10-27T09:00"`.
- `every`: a repeating interval, e.g. `"90 seconds"`, `"5 minutes"`, `"2 hours"`.
- `cron`: a cron expression, e.g. `"0 9 * * 1-5"` for 9am on weekdays.
- `event`: fired by a connected MCP server that advertises push delivery. You can list a server's events with `list_mcp_events`.

Each trigger accepts an optional `tz` time zone.

## Actions

- `prompt`: sends a prompt to a session, or starts a subagent. This is the only action that uses a model.
- `code`: runs a Code Mode script with no model. It receives `{ state, now, runs, args }` (plus `event` for event triggers), can keep JSON state between runs, and can send at most one message per run. Returning `{ done: true }` stops it.
- `shell`: runs a fixed shell command. No model involved.

## Managing automations

- Automations belong to the project, not to the chat where you created them.
- Ask the agent to list, pause, resume, run once, or delete them. `expires` can stop one automatically.
- Status is `active`, `paused`, or `done`, and `lastOutcome` tells you what happened: `fired`, `late`, `skipped`, `disabled`, `failed`, or `expired`.
- They're also exposed under `/api/experimental/automation` if you want to script them.

## Safety

Automations run **unattended**. A `prompt` automation is a full agent run, so it inherits the session's permissions; a `code` automation has each tool authorized once at creation, then runs without asking. Keep permissions tight (see Tool Permissions) and prefer `shell` or `code` for jobs that don't need a model.

# **What Is Context?**

**Context** is all the information your AI model can "see" when it's generating a response. A "[context window](https://www.ibm.com/think/topics/context-window)" is the limit on how much of that information the model can work with at once. It is shown in right hand side bar.

What goes into context

- [System prompts](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/prompts/system-instruction-introduction)
- Previous messages
- Reasoning tokens
- Tool calls and their results
- Your prompt (latest user message)

You can clear context by starting a new session using `/new` command.

List all sessions using `/sessions` command.

## Session storage

Sessions live in your local data directory, which on this machine is:

```
~/.local/share/opencode/
```

In V2 they're in a SQLite database, not individual files:

```
~/.local/share/opencode/opencode.db        # main DB (WAL mode: -shm / -wal alongside)
```

## Ignoring files to save context and time

- Keep `.gitignore` updated as OC search uses ripgrep which respects this file and help in saving context by ignoring giant chunks of noisy, irrelevant files.

To override `ripgrep`'s default search behavior, create a [`.ignore`](https://github.com/BurntSushi/ripgrep/blob/master/GUIDE.md#automatic-filtering) file in your project root:

```
!dist/
fixtures/xl-dump.json
```

The `!` pattern _re-includes_ `dist/` in search results, while the regular pattern excludes `fixtures/xl-dump.json`.

# **File Watcher**

OpenCode watches the filesystem for relevant changes, and those events let it reload watched skills and plugins while it's still running.

File-watching _cannot_ merge conflicting edits. OpenCode's edit tools use the current file contents and may fail when the text they expected has changed. Review the diff whenever you and an agent edit the same file.

The [`watcher.ignore`](https://opencode.ai/v2/docs/config#watcher) option in `opencode.jsonc` suppresses filesystem events for matching files and folders. This can reduce noise from frequently rebuilt artifacts; it doesn't stop the agent from searching or reading them:

```json
{
  "watcher": {
    "ignore": ["node_modules/**", "dist/**", ".git/**"]
  }
}
```

It is advisable not to touch the watcher settings unless you are running into watcher related issues.

## Compaction

- OC automatically compacts the session as user approaches context window limit.
- Compaction is automatic, but can be triggered using `/compact` command.
- Compaction is lossy, but OC has improved a lot.
- Earlier messages remain saved on disk, but the model continues the session using the shorter context. The summary might contain:
  - A list of relevant files and what matters about them
  - A summary of the goal and what's been tried so far
  - Constraints and decisions that should persist
  - Suggested next steps

You can configure [compaction settings](https://opencode.ai/v2/docs/compaction#settings) in `opencode.jsonc`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "compaction": {
    "auto": true,
    "keep": {
      "tokens": 10000
    },
    "buffer": 20000
  }
}
```

- `auto`: whether to compact automatically near context limits. It defaults to `true`, and usually you want it to stay that way.
- `keep.tokens`: the _approximate_ number of tokens of recent context that OpenCode tries to preserve (in addition to the summary).
- `buffer`: the safety margin, in tokens, below the model's limit; increasing it can trigger compaction earlier.

# **Undo and Redo**

I like to think of my session contexts more as "resources" than "conversations." They're ultimately logs of text, so it's easy to build tools for manipulating them. Just like `git` makes manipulating code changes super powerful, some agent session management tools can edit session context in ingenious ways.

The [`/undo` command](https://opencode.ai/v2/docs/snapshots) rolls back the last _response_ the model gave you. If OpenCode captured a matching filesystem snapshot, it also **restores the files** changed by that response!

After running `/undo` and _before submitting another prompt_, you can use `/redo` to restore the conversation and files to the state that you just rolled back from. That said, submitting a new prompt makes the undo permanent, so you can no longer redo it!

OpenCode's snapshot capture requires a Git repository and is on a best-effort basis. `/undo` can't reverse all side effects of shell commands, e.g., changes to databases or files outside the working repo, effects on running processes, and network operations. So, it's a convenience, but not a replacement for good [Git hygiene and backups](https://about.gitlab.com/topics/version-control/version-control-best-practices/).

# **Forking** (🔥)

Another powerful context-manipulation command is `/fork`. It creates a `new session` with the same context as the current session – while also letting you quickly choose a "fork point" from the recent message history.

Sometimes I want to try a different approach, but I don't want to recreate all the context and history of my current session from scratch. I just fork off the latest message that has the context I actually want, and keep going in the new session.

1. Branch to try a risky idea.
2. Keep the main session clean.
3. Return to the main session if the experiment fails.

The fork separates the conversation, but **both sessions share the same working directory**. Returning to the original session does _not_ undo file changes made in the fork... that said, you can always `/fork` and instruct the model to copy the files into a new worktree.

# **Secrets in Context**

Anything you put in an OpenCode session _can_ become part of the model's context. That includes pasted text, file contents, and shell output. Copying or exporting the session can spread that information further.

So yes, developer secrets (passwords, API keys, tokens, etc.) can leak into "context" in many ways, not _just_ through committed code.

## **Why Are Secrets in Context Bad?**

Even if your provider doesn't use your data for training, putting secrets in context still _sends_ them to that provider. Giving a remote model access to your plain-text secrets is a BIG risk and should **absolutely be avoided**.

Now, if you're running a model _locally on your own hardware_, the risk is much lower because at least the secret isn't leaving your machine. But even then, you should be careful about what secrets you put into context: you might accidentally _reuse_ that session later with a different model. Also, your session history gets saved on disk, so if a session includes a plain-text secret, now there's another copy of it to worry about.

## **The Good News**

OpenCode's [default permissions](https://opencode.ai/v2/docs/permissions#defaults) allow `read` for most files, but `.env` files ask for your approval by default.

The `shell` tool runs with your user's host permissions, so **treat shell access as real terminal access**, not as a filesystem sandbox.

## **The Bad News**

Not all secrets are in `.env` files. You can still leak secrets by:

- Pasting API keys directly into the chat
- Approving a shell command that prints secret values
- Letting logs dump authentication tokens into the terminal
- Allowing OpenCode to run a script that accesses other parts of the filesystem
- Copying or exporting a contaminated session into another system

## **Best Practices**

Tune your permissions to deny reads of files you use for secrets, or require explicit approval. For example, this rule in `opencode.jsonc` blocks the `read` tool from opening `.secrets` files:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "permissions": [
    { "action": "read", "resource": "*.secrets", "effect": "deny" }
  ]
}
```

And just _be careful_. No single list can cover all the potential ways to leak secrets into context. If you notice a risk of leaking secrets in one of your projects, make a change to your workflow.

# **AGENTS.md**

It gets _super tiresome_ to give the **same** instructions to your agent `every time you start a new session`. You can keep your project-specific instructions in an [`AGENTS.md`](https://opencode.ai/v2/docs/instructions) file so you don't need to copy and paste them every time!

### **Where It Lives**

OpenCode automatically looks for `AGENTS.md` in two places:

- **Project-level:** OpenCode starts from your current working directory and walks _up_ to your home directory. If your project is outside of your home directory, the search stops at the project root instead. So, if you start OpenCode in `~/project/src/` and have a `~/project/src/AGENTS.md` file and another at the project root `~/project/AGENTS.md`, _both get loaded_.
- **Global:** at `~/.config/opencode/AGENTS.md`. This is for _personal_ defaults you want across _all your projects_ (like "Always leave changes unstaged for my review" or "You can find examples of my writing style in `~/prose`").

Project-level rules and global rules are **combined**, not replaced. The agent sees **all** of them.

# **Rule Precedence**

In a large project, you might store agent rules in several places:

- A repo-root `AGENTS.md`
- A nested `AGENTS.md` in a subdirectory for a specific package
- A global `~/.config/opencode/AGENTS.md` on your machine

Those rules are **all combined** into your agent's context window. OpenCode doesn't throw out one set of rules just because another exists.

## **Nested AGENTS.md File**

You can put `AGENTS.md` files in _subdirectories_ within your project, and they'll be loaded **dynamically** when the agent reads files in that directory. Say you have a monorepo with the following rules files:

```
AGENTS.md               # root-level rules
packages/api/AGENTS.md  # API-specific rules
packages/web/AGENTS.md  # web-specific rules
```

The root `AGENTS.md` is always part of the initial instructions, but OpenCode only loads `packages/api/AGENTS.md` once the agent successfully reads a file or lists a directory inside `packages/api/`. It then adds those rules to the session once and keeps them for the rest of the conversation.

We have a monorepo at Boot.dev, and we use nested `AGENTS.md` files for our frontend, backend, and course content directories. No sense injecting a bunch of frontend-specific rules into context when a session only cares about backend code.

# **Writing an AGENTS.md**

Writing a _good_ `AGENTS.md` is simple, but not easy. A good rules file _will_ differ from any "prompt template" you've seen online because every team, project, and domain is different.

## **Goal**

The real _goal_ of the `AGENTS.md` file is to save yourself from having to _retype_ the same information into each new session. So at the end of the day, the most important criterion for deciding what goes into it is:

> "What do I want to tell the agent every time I start a new session?"

So, let's go over common sections your `AGENTS.md` might have, and what to include in them.

## **Style Guide**

Include code patterns that you _do_ and _don't_ like. As you're coding with AI, whenever you notice it writing code you don't like, fix it, but also tell it to update this section with the example. A brief explanation and an example are perfect.

````markdown
- Avoid unnecessary destructuring. Use dot notation to preserve context.

```ts
// Good
obj.a;
obj.b;

// Bad
const { a, b } = obj;
```
````

## **Testing Guide**

This section should include *how* and *when* to write tests, but also any instructions about how to run them, and how to set up dependencies if there are any.

```markdown
- Avoid using mocks to the extent possible. Refactor functions to make business logic more easily testable without them.
- Use`go test` to run tests, but only test the specific function you're working on when iterating; our test suite is large.
````

## **Database Schema**

Depending on your project's setup, it might be simple enough to point the agent at your migration files or ORM models to give it an understanding of the schema. If your schema lives outside the codebase, I'd recommend finding _some_ way to make it easily accessible to the agent, and telling the agent how to find it here.

## **Project Structure**

Give a _very_ high-level overview of the repo so the agent knows where to look for things.

```markdown
- `cmd/` – CLI entrypoints
- `internal/api/` – HTTP handlers
- `internal/store/` – Database layer (PostgreSQL)
- `migrations/` – SQL migration files
```

Be careful about being _too_ detailed here. The agent is really good at traversing file trees, and an out-of-date summary is worse than none at all. That said, it can save "startup" time in new sessions by not forcing the agent to relearn the structure.

## **Git Workflow**

This section _may_ live in the project repo, but it may also be a better fit in your personal (global) `~/.config/opencode/AGENTS.md` if it contains _personal_ preferences rather than _team_ preferences. It should explain how you want your agent to interact with Git (if at all) when making a change. For example, I use this:

```markdown
- Never assume that you should stage or commit a change unless I ask you to. I like to review your changes unstaged.
- When I ask you to commit and push, push to a new feature branch (not`main`) if you aren't already on one.
- Rebase off of the`main` branch before pushing, unless I ask for something else.
- Look at the`git log` after rebasing. If there are any sloppy "wip" or "fixup" commits, squash them into the most logical commit message before pushing.
- Use short, single-sentence conventional commit messages.
- Never create a pull request without being asked to.
```

## **Tools / Scripts**

We'll talk more about some alternative strategies for tools and scripts later, but if you have some that you want your agent to use on a _very_ regular basis, it makes sense to list them here.

For example, at Boot.dev, we have a custom script that formats the Markdown files of our lessons in a specific way, and we point it out to the LLM here.

## **What to Leave Out**

- Don't duplicate what's already in your `README.md` or other documentation. Just tell your agent where to find those files if they're needed.
- Don't be redundant; state each rule once with just one or two examples.
- Don't put secrets or credentials in here (duh). This file should be committed.
- Omit anything that the base model likely _already knows_. You don't need to re-teach it how to write Python code, for example.

# **AGENTS vs. README**

Should you put your project info in `AGENTS.md` or `README.md`?

The answer is "both"... but please **don't repeat yourself**. The files can simply _reference_ each other!

## **README Is for Humans**

Your `README.md` is documentation for _humans_. Sometimes that's other maintainers, but sometimes it's just users! In many projects it doubles as a landing page on GitHub.

It can be long, include narrative, have badges, screenshots, installation steps, a changelog link – whatever humans want to know at a glance about the project.

An agent _can_ read it, but you should only _instruct_ it to read it on an as-needed basis.

## **AGENTS Is for Clankers**

`AGENTS.md` is loaded into the system prompt at the start of _every single session_. Every token in it has a recurring cost, and it competes with your actual prompt for attention, so keep it _tightly scoped_.

| **Content**                                    | **README** | **AGENTS** | **Other**     |
| ---------------------------------------------- | ---------- | ---------- | ------------- |
| "Always use `slog`, never `fmt.Println`"       |            | X          |               |
| "Run tests with `go test ./...`"               |            | X          |               |
| "NEVER USE `.then` OVER `await` YOU CRAZY BOT" |            | X          |               |
| Setup instructions for new human devs          | X          |            |               |
| "To install this program locally..."           | X          |            |               |
| API endpoint documentation                     |            |            | `docs/api.md` |

# **Updating Rules**

An out-of-date `AGENTS.md` is _worse_ than no `AGENTS.md` at all.

Stale rules **actively mislead** the agent. For example, if your rules say "use the `users` table," but you renamed it to `accounts`, the agent might confidently write queries against a table that doesn't exist (at least, until the tests fail). Worse, it would have _discovered_ the correct name right off the bat if you simply didn't have a bad `AGENTS.md` file.

## **Update Often**

Update your `AGENTS.md` whenever you:

- Rename or restructure important directories
- Change your test/lint/build commands
- Add or remove major dependencies
- Establish a new convention (or retire an old one)
- **Notice the agent repeatedly doing something wrong**

As models improve, revisit your rules and remove instructions that are no longer useful... the models are getting smarter over time and need less hand-holding.

## **Let the Bot Update Itself**

I have a line in my _personal_ `AGENTS.md` that says:

When I ask you to undo an AI-written change, and the mistake isn't obvious or already covered in `AGENTS.md`, suggest an `AGENTS.md` edit to prevent the same problem. Always ask permission before making the edit.

This helps the bot remind me to keep my rules files up to date. Quite often the suggested edit needs a bit of work, but it has at least gotten me in a better habit of documenting my preferences.

# **Feedback Loops**

AI agents are better when they can get fast, accurate, and **automated** feedback about their work. A feedback loop is simple:

1. Attempt a change
2. Run a check
3. Inspect the results of the check
4. Repeat

- Click to hide video

Humans do best with tight feedback loops as well, but it's even _more_ important for AI because if the checks are good, the AI can get pretty dang far without needing to be babysat the whole way. Examples of "checks" include:

- Unit tests (or integration and even end-to-end tests)
- Formatters
- Linters
- Type checkers
- Compilers

Great feedback loops do two things:

1. **Catch bad changes quickly** (before the agent builds on top of them)
2. **Give the agent precise feedback** about what failed so it can make a fix without guessing

# **Static Typing**

Personally, I'm a _big_ fan of statically typed languages. With AI coding, the value of static types becomes even more, well, _valuable_. Static analysis can immediately tell the model that it:

- Called a function with the wrong arguments
- Returned a value of the wrong type from a function
- Accessed a field that doesn't exist
- Broke an interface contract somewhere downstream

Most importantly, the model can learn these things _quickly_, before it actually runs the code. Types act as guardrails that catch the agent's mistakes the _instant_ they happen, rather than letting bad assumptions compound across a dozen files. Which, as we all know, can cost quite a bit of time and money in this token-hungry world.

# **Automatic Formatting**

Without a strict formatter, your agent will spend tokens worrying about indentation, trailing commas, and line length. Not only will it waste tokens, but it will also (like any human) be inconsistent.

So, just like when working with humans, always add a _code formatter_ to your workflow and put the problem to rest. For example:

- [oxfmt](https://oxc.rs/docs/guide/usage/formatter.html) for JavaScript/TypeScript, HTML, CSS, Markdown, and more
- [ruff](https://docs.astral.sh/ruff/) for Python
- [gofmt](https://pkg.go.dev/cmd/gofmt) for Go

It's just one less thing for your agent to worry about.

## Users comments

I prompt my agent to make formatting changes _only_ as a _last step_, after all the logic changes are done. If I don't, I've found it can really slow things down.

I think the models are pretty good now at realizing that they're approaching the end of their work, and they'll call things like type checking and formatting on their own. If they don't, steer them in `AGENTS.md`.

# **Tests**

Linters and type checks tell the agent whether the code is _structurally_ valid. Tests tell it whether the code _does the right thing_. There are two types of tests, generally speaking:

- [**Unit tests**](https://dave.cheney.net/2019/05/07/prefer-table-driven-tests) for fast, local correctness checks
- [**Integration tests**](https://en.wikipedia.org/wiki/Integration_testing) for realistic end-to-end behavior

If your agent keeps "fixing" one bug while creating another, that's a strong signal that your test coverage is too thin or your test loop is too slow. When the agent can run `go test ./...` or `pytest` after every change and get an immediate pass/fail, it self-corrects _much_ more reliably.

# **AI and Test Economics**

Writing tests with AI is _way_ cheaper than writing them by hand, which changes the ol' "How many tests are enough tests" debate in an interesting way.

These days, you can be more aggressive about adding targeted tests because the cost of writing them has come down. But "cheap to write" does **not** mean "generate 1,000 brittle, low-quality tests."

Good tests communicate _expected behavior_. You still don't want redundant, brittle, or meaningless tests just because someone told you 100% test coverage is a "best practice."

That said, if there's undertested code that's been running correctly and _deserves_ to be covered by tests, it's great to get the agent to help you increase the test coverage.

## **Should I Keep AI-Written Tests?s**

I've had people ask me:

> "My agent makes a lot of new tests for each change. Should I commit them all? Or let the agent discard them after it ensures the code works?"

Some developers assume that _all correct tests_ are _keepers_. But I actually have a higher standard:

- If I'm confident that the current expected behavior of the code _will be around long-term_, I **keep** tests. Good tests help prevent regressions.
- If the behavior _is likely to change_ as the code is refactored, extended, or deleted, or as business logic changes, then I'll **discard** those tests after validating that the code works. Less code to maintain and change later.

I do this because I don't want thousands of tests for specific behavior that _happens_ to be correct now, but that will likely get _respecified_ later. For example:

- A function that extracts email addresses from PDF files will likely _always_ do that, and keeping tests for that **saves me work later**.
- A function that sends a specific greeting message to new Discord users is very likely to _change_ as the marketing team experiments with different messaging, so keeping tests for that **creates more work later**.

# **Skills**

A ["skill"](https://opencode.ai/v2/docs/skills) is (mostly) just a reusable prompt for an agent.

They sit in the sweet spot between "type the same giant prompt again" and "stuff every possible instruction into `AGENTS.md` forever."

## **Why Skills Exist**

The problem with typing a new hyper-detailed prompt is the fundamental problem all AI aims to solve: _we're lazy af and don't like to type_.

The problem with using `AGENTS.md` and other documentation for _all_ your reusable prompts is that there are a lot of prompts you'll want to reuse _often_, but not in **literally every session**.

> Skills are prompts that you reuse frequently, but not in _every_ session.

A skill is a directory with a Markdown file and optional additional assets, like scripts or other resources. The agent can load the skill automatically, or you can load it manually. For example, I have a `talk-to-database` skill. It tells the agent how to connect to my production database safely (and in read-only mode) so that it can answer questions about the data without having to re-explain all the steps specific to my setup each time.

# **Writing Skills**

Again, a skill is just a directory with a Markdown file that has [YAML](https://yaml.org/) frontmatter at the top. Here's an example from the OpenCode maintainers:

```markdown
---
name: pull-request
description: Finalize approved changes into a pull request by adding, committing, rebasing, squashing, and drafting a new pull request
---

## Checklist

1. Run the CI steps locally to ensure everything passes. If it doesn't, inform the developer.
2. Stage and commit the approved changes.
   1. If there are any sloppy "wip," "fixup," or "draft" commits, squash them into the previous most logical commit.
3. Rebase onto`main`.
4. Create a draft pull request:
   1. Check if an open PR already exists.
   2. If no open PR exists yet, open a new one.
   3. If a PR already exists, update the existing branch and PR.
   4. If the branch history was rewritten locally, push with`--force-with-lease` when updating the PR.
   5. Use this format for the title:`[ticket number] - [short description of the change]`
   6. Include a more detailed description in the body, preferring single sentence bullet points.
      1. If the work is related to a GH issue, link it in this format:`related to #1234`
      2. If the work fully resolves a GH issue, link it in this format:`resolves #1234`

## Rules

- NEVER push direct to`main`
- Sign off all PR bodies with "pr drafted by ai slop cannon"
```

## **Where Skills Live**

- **Project-specific skills:** `.agents/skills/<name>/SKILL.md`
- **Global (personal) skills:** `~/.agents/skills/<name>/SKILL.md`

The directory name determines the skill's ID; its frontmatter `name` is just a display label, so keep them the same unless you enjoy creating confusion for yourself.

We'll use `.agents/skills` because multiple coding agents understand it. OpenCode's native location is `.opencode/skills`, and it also discovers `.claude/skills` for compatibility reasons.

## **Invoking Skills**

A skill at `.agents/skills/pull-request/SKILL.md` becomes `@pull-request`. Invoking it loads the skill's Markdown content into the conversation. You can also use `/skills` to open a searchable list of skills if you can't remember the exact name.

# **Skills Are Tools**

[Skills](https://opencode.ai/v2/docs/skills) aren't _just_ manually invocable Markdown files. OpenCode also exposes them through the native `skill` tool. That means your agent can see which skills are available and choose one automatically when it fits the task.

You might be thinking, `Wait, aren't skills literally just a tool that returns a hard-coded string?`

Well... mostly yes. I mean, the skill directory can contain scripts and other files related to the prompt, but it's not much more than that.

# (🔥)**Skill Permissions**

Just like tools, skill permissions can be controlled via [`opencode.jsonc`](https://opencode.ai/v2/docs/skills#permissions):

```json
{
  "$schema": "https://opencode.ai/config.json",
  "permissions": [
    { "action": "skill", "resource": "*", "effect": "allow" },
    { "action": "skill", "resource": "internal-*", "effect": "deny" },
    { "action": "skill", "resource": "experimental-*", "effect": "ask" }
  ]
}
```

The modes are the same, and wildcard rules work the same way:

- `allow`: the skill loads immediately
- `ask`: OpenCode asks before loading it
- `deny`: the skill is hidden from the agent and inaccessible to it

(🔥🔥) You can also give one agent its own skill rules :

```json
{
  "$schema": "https://opencode.ai/config.json",
  "agents": {
    "plan": {
      "permissions": [
        { "action": "skill", "resource": "*", "effect": "deny" },
        { "action": "skill", "resource": "internal-*", "effect": "allow" }
      ]
    }
  }
}
```

Rules are ordered, so the narrower `internal-*` allow wins because it comes _after_ the wildcard deny.

# **Composable Skills**

The best skills are small and narrow enough that they're useful for many different types of tasks.

Try to follow the time-tested [Unix philosophy](https://en.wikipedia.org/wiki/Unix_philosophy) of "do one thing and do it well." If you have a massive skill, consider _breaking it up_ into a few more reusable ones.

Bad:

- `cracked-engineer-god-mode`

Better:

- `run-ci`
- `connect-to-database`
- `pr-review`

To give a more concrete example, I _could_ create a `gitstuff` skill that goes like this:

```markdown
1. Review the current working directory for any changes, and call attention to any issues.
2. If there are no issues, stage the changes.
3. Commit the changes with a conventional commit message, no more than one sentence long.
4. Rebase onto`main`, resolve any conflicts, and squash all my commits into one.
5. Push to a new feature branch in the format`myname_three_word_description`.
6. Create a draft pull request with the same name as the branch, and a body that includes a bullet point list of the changes, and any relevant issue links.
7. Sign off the PR body with`pr drafted by ai slop cannon`.
8. Request a review from Allan (he has nothing better to do).
```

Or I could break this up into a few smaller skills:

- `review` – Reviews the current working directory for any changes, and calls attention to any issues
- `commit` – Stages and commits changes with a conventional commit message, no more than one sentence long
- `sync` – Rebases the current branch onto `main`, resolves conflicts, and squashes
- `publish` – Pushes to the feature branch and creates a PR for Allan

Now if I (or my agent) want to use one _part_ of the workflow, we can. And the best part is, I can **still make the full skill as well**. But I don't rewrite the same instructions, just have a high-level skill that _references_ the smaller skills in order!

# **Skill, Tool, or Agent?**

Skills, tools, and agents all _feel_ like "things that do stuff," which makes it hard to know which is best for a given task that you're trying to automate. Here's how I think about it.

1. Is it mostly custom _code_ with defined inputs and outputs? **It's a tool.**
2. Is it a mostly a custom _prompt_ with some optional assets on disk? **It's a skill.**
3. Is it a "mode of operation" that _uses tools and skills_ with a specific set of _permissions and settings_? **It's an agent.**

The reality is that there usually isn't just one right answer. From "smallest" to "largest", in terms of how much code and prompting is involved, I typically think of them like this:

1. Tools
2. Skills
3. Agents

# **Custom Commands** (🔥)

[Custom commands](https://opencode.ai/v2/docs/commands) and [skills](https://opencode.ai/v2/docs/skills) are _very_ similar. Both are basically reusable prompt templates. Both help you avoid retyping the same instructions. Both can live at the project level or globally.

But there _are_ a couple of important differences.

- A skill is exposed through OpenCode's native `skill` tool, meaning `it's in context` and can be `loaded when the agent chooses` to.
- A command is primarily a **`user-invoked` TUI shortcut**.

You run a command directly with a slash, like:

```
/review-changes
```

- If you want something _the agent can proactively choose_ because it's semantically relevant, that's usually a **skill**.
- If you want a fast manual shortcut that _only you_ trigger, that's usually a **command**.
- Command location `.opencode/commands/commit.md` or `~/.opencode/commands/commit.md`

# **Dynamic Prompts** (🔥)

OpenCode's command pipeline supports a few useful prompt features:

- Positional arguments like `$1`, `$2`, and `$ARGUMENTS`
- Shell output injection like `!`bun test``

These are **command** features. Invoking a skill with `@skill-id` activates the skill body without parsing command arguments or shell blocks (but it's still valid to invoke a skill and provide additional instructions in the same prompt).

For example, a file at `.opencode/commands/linusfunc.md` could contain:

```markdown
---
description: Builds a function like Linus Torvalds would
---

Write a new function, complete with tests the way Linus Torvalds would. The function is $ARGUMENTS
```

The `$ARGUMENTS` variable is replaced by whatever you type after the command:

```
/linusfunc a sum function that adds two numbers together
```

You can also break the arguments into separate positional variables if you like:

```
The function is $1
It should $2 include tests
```

```
/linusfunc sum not
```

Which produces this prompt:

```
The function is sum
It should not include tests
```

## **File References**

While using `@path-to-file` works in the OpenCode prompt box to select a file and include its contents, it _doesn't_ work in a command prompt: it just stays plain text. Instead, just tell the agent to read the file:

```markdown
Read`src/asteroid.py`, then make me a new asteroid with jaggier
```

# **MCP**

[MCP](https://modelcontextprotocol.io/docs/getting-started/intro), or **Model Context Protocol**, is an open standard for systems (usually web APIs, but not necessarily) to expose tools, prompts, and data to AI agents.

That means an MCP server can give your agent access to things like:

- Issue trackers
- External docs
- Databases
- Internal APIs

![MCP diagram](https://storage.googleapis.com/qvault-webapp-dynamic-assets/course_assets/goxChws-1280x636.png)

While yes, you _could_ just expose a REST API and a publicly hosted `SKILL` file and call it a day, MCP was actually released _before_ SKILLs, and it's a more tight-knit integration than just "here's some docs and an API, good luck with `curl`."

An MCP server is _not just a prompt_. It's more like an **`external tool provider`**. So instead of having to write 17 custom tools to integrate with the Stripe API, Stripe exposes a publicly hosted MCP server. You connect to it once, and you get [all those tools](https://docs.stripe.com/mcp?agent=none#tools) through a standardized interface.

## **Architecture**

[MCP's architecture](https://modelcontextprotocol.io/docs/learn/architecture) is pretty interesting. It certainly got rolled out in a big hurry and it hasn't been without its critiques. However, it was [revised](https://blog.modelcontextprotocol.io/posts/2026-07-28/) and has gained a lot of adoption and, as such, is likely here to stay.

There are three main components to an MCP system:

- **MCP Host:** The AI application that coordinates and manages one or multiple MCP clients
- **MCP Client:** A component that maintains a connection to an MCP server and obtains context from the server for the MCP host to use
- **MCP Server:** A program that provides context to MCP clients

As a user, the "MCP Host" and "MCP Client" kinda feel like the same thing. For example, in OpenCode, OpenCode itself is the "MCP Host", and as you add new MCP server connections, OpenCode creates a new dedicated "MCP Client" for each one.

## **Communication Protocol**

MCP servers can run [locally or remotely](https://modelcontextprotocol.io/docs/learn/architecture#transport-layer). For local connections, [`stdio`](https://en.wikipedia.org/wiki/Standard_streams) _direct process_ transport is used for maximum performance. For remote connections, [streamable HTTP](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http) is used.

As far as the actual [data format](https://modelcontextprotocol.io/docs/learn/architecture#data-layer) being sent on those transports, MCP uses [JSON-RPC 2.0](https://www.jsonrpc.org/). It's a simple JSON-based protocol that feels more like function calls than an HTTP "REST" API.

# **Configure MCP**

You [configure MCP servers](https://opencode.ai/v2/docs/mcp-servers) in your OpenCode config:

- Project-level: `opencode.jsonc` (in the project root)
- Global: `~/.config/opencode/opencode.jsonc`

It ends up looking something like this:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "context7": {
        "type": "remote",
        "url": "https://mcp.context7.com/mcp",
        "oauth": false,
        "headers": {
          "CONTEXT7_API_KEY": "{env:CONTEXT7_API_KEY}"
        }
      }
    }
  }
}
```

[Context7](https://context7.com/docs/overview) is a remote MCP documentation server that gives current library/framework docs and examples on demand.

Keep credentials out of the file with `{env:CONTEXT7_API_KEY}`. OpenCode reads the value from the environment when it loads the config.

## **Authentication**

Most remote MCP servers require authentication of some sort. After all, the big idea behind MCP is usually to provide "programmatic" access to some data or service, and those services are almost always gated behind some kind of auth.

[API keys](https://en.wikipedia.org/wiki/API_key) are common for internal/dev tools for their simplicity. They require you to manage the key yourself and don't have a built-in flow for refreshing tokens.

Context7 also offers access without an API key, but at a [lower rate limit](https://context7.com/docs/api-guide#rate-limits).

# **OAuth**

OpenCode supports two forms of authentication:

- API-key-style auth through custom headers
- [OAuth flows](https://oauth.net/2/) that OpenCode can kick off and manage

For simple OAuth-enabled servers, OpenCode can detect the auth requirement, kick off the flow, and store the resulting tokens for future use. The config is usually simple:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "notion": {
        "type": "remote",
        "url": "https://mcp.notion.com/mcp"
      }
    }
  }
}
```

When the server reports that it needs authentication, start the sign-in flow from OpenCode's MCP interface or with `opencode mcp auth <name>`. Open the authorization URL it gives you in a browser.

OpenCode stores the resulting credentials outside your project configuration. You shouldn't need to manage that storage directly. Use `opencode mcp logout <name>` when you want to remove credentials.

## **More Complex Flows**

Where this gets a _bit_ hairier is if the MCP server doesn't support [Dynamic Client Registration](https://oauth.net/2/dynamic-client-registration/). In that case (like with the GitHub MCP), you need to register and provide a client ID and secret in the config (guh):

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "github": {
        "type": "remote",
        "url": "https://api.githubcopilot.com/mcp/",
        "oauth": {
          "client_id": "{env:GITHUB_MCP_CLIENT_ID}",
          "client_secret": "{env:GITHUB_MCP_CLIENT_SECRET}"
        }
      }
    }
  }
}
```

## **CLI Commands**

If you're having trouble with [authentication](https://opencode.ai/v2/docs/mcp-servers#oauth), here are a few of the commands that can help you debug:

- `opencode mcp list`: List all servers and their authorization status.
- `opencode mcp auth <name>`: Authenticate with an MCP server.
- `opencode mcp logout <name>`: Remove stored credentials.

# **Code Mode**

When presented with too many tools, models can [struggle](https://blog.cloudflare.com/code-mode/#whats-wrong-with-this) with calling the right tool or calling it correctly.

One thing models _are_ trained to do is write code. [Code Mode](https://github.com/anomalyco/opencode/tree/v2/packages/codemode#opencodecodemode) bridges what models do really well, and what MCP does well. It exposes tools through a JavaScript API so the model can [`execute`](https://opencode.ai/v2/docs/tools/#execute) code to search for tools, call tools, and process the results.

## **Compose Tool Calls**

With the [GitHub MCP server](https://github.com/github/github-mcp-server), an agent could generate:

```jsx
const issuePage = await tools.github.list_issues({
  owner: "anomalyco",
  repo: "opencode",
  state: "OPEN",
  orderBy: "CREATED_AT",
  direction: "DESC",
  perPage: 20,
  fields: ["number", "title", "assignees"],
});

return issuePage.issues
  .filter((issue) => !issue.assignees?.length)
  .map((issue) => ({
    number: issue.number,
    title: issue.title,
  }));
```

This example demonstrates an API tool call and programmatically processing the result. The result is way smaller yet so much more _relevant_.

`Code Mode isn't limited to MCPs. It can run built-in and plugin tools.`

## **Deferred Discovery**

OpenCode routes MCP tools through Code Mode by default. It shows the model a _limited catalog_, then lets it _discover_ additional tool signatures using the `search` function inside `execute`. Instead of dumping an MCP's entire list of tools into context, the model can use Code Mode to filter for relevant tools when needed.

## **Disabling Code Mode**

You can disable Code Mode in an MCP server's configuration. Only set [`codemode: false`](https://opencode.ai/v2/docs/mcp-servers/#permissions) for an MCP server when the provider _needs_ to see its tools in its native tool list.

# **Context Bloat**

MCP servers can be useful, but just like everything in LLMs: **tool bloat becomes context bloat**.

Once you configure an MCP server, OpenCode has to describe its tools to the model. That catalog eats context whether the model calls a tool or not. _Disable servers you're not using._

The OpenCode team uses very few MCPs. I'm sure they can be useful occasionally, but you shouldn't add _all_ the integrations that you might possibly ever use. If your agent needs a tool, add it, but too many tools can actually confuse the models.

I have 2 active MCPs, and neither of them is shared across the team. One connects to PostHog so that my agent can read product metrics, and one connects to our marketing tool's API so I can ask it about budgets.

## **Disable a Server**

Luckily, it's super easy to disable an MCP server:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "context7": {
        "type": "remote",
        "url": "https://mcp.context7.com/mcp",
        "disabled": true
      }
    }
  }
}
```

Setting [`disabled: true`](https://opencode.ai/v2/docs/mcp-servers#config) keeps the configuration but prevents OpenCode from connecting.

## **Deny Individual Tools**(🔥)

You can also disable individual tools exposed by an MCP server by adding a [permission rule](https://opencode.ai/v2/docs/mcp-servers#permissions):

```json
{
  "$schema": "https://opencode.ai/config.json",
  "permissions": [
    { "action": "context7_query-docs", "resource": "*", "effect": "deny" }
  ]
}
```

MCP tool actions use the format `<mcp-name>_<tool-name>`. OpenCode normalizes unsupported characters to underscores. If you need the exact name, literally just ask your agent! The catalog is already in its context.

> "List all tool names currently available to you, one per line."

# **Computer Use**

Coding agents are happiest when they can use _precise_ tools. Reading a file is easier with a `read` tool than by opening an editor and dragging a mouse over the text. Sometimes, though, the graphical user interface (GUI) _is_ the thing that needs to be tested.

**Computer use** lets a model inspect a screen and operate graphical applications with actions like clicking, typing, scrolling, and switching windows. [ChatGPT Computer Use](https://learn.chatgpt.com/docs/computer-use) and [Claude's computer use](https://claude.com/resources/articles/dispatch-and-computer-use) build these controls directly into their desktop applications.

`OpenCode doesn't currently include a general-purpose desktop controller`. That said, `it can still operate browsers through external tools`, which is where most coding-related computer use happens anyway!

## **Feedback Loop**

Computer use gives an agent another way to gather runtime evidence:

1. Observe the current interface.
2. Perform an action.
3. Inspect what changed.
4. Repeat until the behavior is correct.

That's the same feedback loop used with tests, logs, and compiler errors, but now the evidence is "closer to the user" because it's the same graphical interface they interact with.

I recommend using a direct API, command, or structured tool for feedback **when one exists**. Having a model click through a UI is slower and less reliable, but sometimes it's the only reasonable option! If you're making changes to the UI of a website, it's great that the model can check that the [DOM](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model) looks good, but that's not much consolation if the rendered button is bleeding halfway outside its container.

Computer-use tools can read visible data, use active browser sessions, click destructive controls, and submit forms. It's like giving another person access to your mouse and keyboard, so be very careful about what permissions you allow – particularly to an all-encompassing multimodal agent like Claude Cowork or ChatGPT Desktop.

# **Browser Automation**

Now, a browser is still a graphical application, but it does expose way more structure than your typical native desktop app. It makes sense: web apps are built on structured text! So text-based browser automation tools can easily inspect:

- The document structure
- The accessibility tree
- Console messages
- Network requests
- Page layout measurements

That means a text-first agent like OpenCode can still fill the `Company` field by name, click the `Add application` button, and then check that the new row appeared. It doesn't even need an image model to guess where the button's pixels happen to be.

## **Browser Feedback Loops**

OpenCode can drive a browser automatically to run a full validation loop, like this:

1. Start the application.
2. Open the page in a (usually [headless](https://developer.chrome.com/docs/automation-and-testing/headless)) browser.
3. Reproduce the bug with the same clicks a user would make.
4. Inspect the DOM, developer console, and network activity.
5. Fix the code and run the flow again.

This works _incredibly well_ for exploration and debugging – and you'll get much better results than if you just had the model one-shot a solution before you checked it manually. That said, you **still do need to check** it manually.

Vision-enabled models that can actually use the computer will catch _more_ visual bugs than a text-only model, but they won't catch everything, and they still lack _taste_.

# **Accessibility Trees**

A screenshot can tell a model what a page _looks like_, but an [accessibility tree](https://developer.mozilla.org/en-US/docs/Glossary/Accessibility_tree) tells it what all the controls _mean_.

Luckily, browsers build the accessibility tree straight from the DOM. It contains semantic information that assistive technology and browser tools can understand:

- **Name:** `Add application`
- **Role:** `button`
- **State:** `enabled`
- **Description:** Extra context when the name isn't enough

A simplified snapshot looks kinda like this:

```
- heading "Applications" [level=1]
- button "Add application"
- textbox "Company"
- combobox "Status" [value="Applied"]
```

Because the accessibility tree (when snapshotted) is just concise plain text, an agent can target those controls by _meaning_ instead of trying to estimate screen coordinates. So for most use cases, it's faster, more reliable, and works with a text-only model.

## **What the Tree Misses**

The accessibility tree doesn't describe every pixel. It won't reliably tell the agent that:

- Two buttons overlap
- Text is clipped
- A mobile layout overflows the screen
- A chart drawn on a canvas looks wrong

Also, bad HTML can produce a bad accessibility tree. If your front-end code sucks – like using `div`s for everything instead of [semantic HTML5](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Accessibility/HTML) – the accessibility tree will miss a lot of important information.

If you write clean semantic HTML (and instruct your agent to do so as well), agents will have a much better time working on your project.

# **Vision Models**

A **vision model** can accept image input along with text. Instead of reading a semantic description of a page, it can inspect the screenshot's pixels.

OpenCode [supports image attachments](https://opencode.ai/v2/docs/attachments) and passes image results from tools to models that can accept them. Not every model does, so be sure to check a model's capabilities before you pay for a bunch of tokens or a subscription.

Pixels sometimes expose problems that structured browser data simply can't:

- Awkward spacing
- Clipped or overlapping content
- Broken responsive layouts
- Charts, canvases, and other graphical output
- A page that technically works but looks like a Craigslist ad from 2004

I actually find it refreshing when a page looks like 20-year-old basic HTML, but that's beside the point...

## **Pixels Are Bad Selectors**

Images are great for judging the rendered result, but they're a ~~bad~~ slow and clunky way for an agent to actually interact with the page.

A vision model can estimate where a button sits and click those coordinates. That _usually_ works, but the coordinates are brittle, and frankly, computer use is pretty slow compared to interacting with structured browser data. Let your agent use browser data to find and operate normal controls, _then_ have it use image input to judge the rendered result.

The accessibility tree handles the clicks, and the vision model answers, "Does this page look right?" To be fair, most agents' idea of "right" is probably different from yours, but it should at least be able to notice and fix _obvious_ visual problems.

# **Browse MCP**

`browse` is the browser MCP server that OpenCode can use. Unlike Playwright or Chrome DevTools MCP, it attaches to your **real browser**: Chrome-family through the browse extension, or Firefox-family through WebDriver BiDi (beta). Your logins, extensions, and open tabs are all there, and you can watch or take over while the agent works.

## Setup

```sh
browse install -a opencode   # install, add the MCP entry, connect the extension
browse status                # relay, extension and pairing state
```

It's a local MCP server named `browse` that runs `browse mcp`. `opencode mcp list` should show it as connected.

If the browser is on another computer, use `browse install --remote` and pair with `browse pair`. Manage paired browsers with `browse pair --list` and `browse pair --revoke <browser>`.

## How it works

- `navigate` with a URL and no tab opens a background tab and returns its id; pass that `tab` to every other tool.
- `snapshot` first: it returns a compact outline of the page with refs (`e12`) for every interactive element. Then act on refs with `click`, `fill`, `type`, `select`, `hover`, or `drag`.
- Refs expire when the page changes, so snapshot again after each action. A click that returned is not proof it worked: verify with a fresh snapshot, `screenshot`, or `eval`.
- Prefer the most specific tool over `eval`: `navigate` for URLs, `press` for keys, `scroll`, `wait_for`.
- For debugging there's `console` (opt-in capture), `network` (start/stop capture), and `screenshot_diff` against a baseline image.
- Extras: `demonstrate` records a flow the user performs, `recording` records a tab to video, `emulate` changes viewport/color scheme/media features, `upload` sets file inputs, and `webmcp` calls tools the page exposes via `navigator.modelContext`.

## Tabs and handoff

- Use only tabs you opened, were given, or that the user lent (`tabs` lists them). Popups a page opens arrive as `newTabs` and are yours.
- Logins, 2FA, passkeys, and payment confirmations are for the user: call `handoff` with the tab and what to do, then wait. Try the captcha first; hand it off if it doesn't clear. Never retry a blocked site in a loop.
- Close the tabs you opened when you're done (`tabs` action `close`).
- If no browser is connected, `status` explains why in `nextStep`.

# **Playwright MCP**

[Playwright MCP](https://github.com/microsoft/playwright-mcp) gives an agent control of a real browser via the Model Context Protocol (MCP). It can navigate pages, inspect accessibility snapshots, fill forms, click controls, and capture screenshots. To enable this MCP server, add the following to `opencode.jsonc`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "playwright": {
        "type": "local",
        "command": [
          "bunx",
          "--bun",
          "@playwright/mcp@0.0.80",
          "--isolated",
          "--browser",
          "chromium"
        ]
      }
    }
  }
}
```

The `--isolated` flag starts the browser with a temporary profile. Cookies and local storage disappear when the session closes, which is exactly what we want for repeatable local testing. The `--browser chromium` option selects Chromium.

## **Structured Control**

Playwright MCP uses accessibility snapshots by default. A text-only model can locate a button by its role and name, click it, then inspect the updated page. Coordinate-based vision tools are optional, and you'll be able to use them only if you're working with an image-capable model:

```json
"command":["bunx", "--bun", "@playwright/mcp@0.0.80", "--isola, "--browser", "chromium", "--caps=vision"]
```

# **Chrome DevTools MCP**

[Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp) can navigate, click, fill forms, inspect semantic page snapshots, and take screenshots. That overlaps with Playwright MCP, to be fair, but Chrome DevTools goes deeper into Chrome itself.

This tool can also inspect:

- Console messages and source-mapped errors
- Network requests and responses
- [Lighthouse audits](https://developer.chrome.com/docs/lighthouse/overview)
- Performance traces
- JavaScript memory usage (with the `-memory-debugging` flag)

To enable this MCP server in `opencode.jsonc`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "chrome-devtools": {
        "type": "local",
        "command": ["bunx", "--bun", "chrome-devtools-mcp@latest", "--isolated"]
      }
    }
  }
}
```

You'll need [Bun](https://bun.com/docs/installation) and [Google Chrome](https://www.google.com/chrome/) installed for this to work.

## **Which to Use**

I often use the **Playwright MCP** for user flows and cross-browser automation, and **Chrome DevTools MCP** to let my agent dig deeper into browser internals like network requests, console messages, and performance traces.

Chrome DevTools also has optional coordinate-based tools behind the `--experimental-vision` flag, but the same rule applies: prefer semantic targets when the browser provides them.

# **Plugins**

[Plugins](https://opencode.ai/v2/docs/build/plugins) extend OpenCode _itself_. They run code inside the agent harness, kinda like editor extensions for VS Code or Neovim.

Plugins can do things like:

- Hook into tool execution
- Modify model context before a model call
- Add support for a new authentication flow
- Register new agents, commands, skills, or tools

For example, maybe you want to:

- Save all TODOs generated by the agent to a GitHub issue tracker
- Keep a local audit log of tool calls
- Force a custom "initialize" script to run before each new session is started

For personal use, I just make my OpenCode's default experience match what I want, so I don't need plugins. That said, if you're trying to share a specific experience across a team or publicly, they can make a lot of sense.

## **How Plugins Work**

Each OpenCode plugin has a unique `id` and (typically) a `setup` function. Export the result of `Plugin.define` as the module's default export:

```tsx
import { Plugin } from "@opencode/plugin";

export default Plugin.define({
  id: "bootdev.example",
  setup: async (ctx) => {
    // Register transforms, hooks, or tools here
  },
});
```

For example, this plugin keeps a local audit log so you can inspect which tools the agent used and whether they succeeded:

```tsx
import { appendFile } from "node:fs/promises";
import { join } from "node:path";
import { Plugin } from "@opencode/plugin";

export default Plugin.define({
  id: "bootdev.audit-log",
  setup: async (ctx) => {
    const logPath = join(ctx.location.directory, "audit.jsonl");

    await ctx.tool.hook("execute.after", async (event) => {
      const entry = {
        timestamp: new Date().toISOString(),
        sessionID: event.sessionID,
        tool: event.tool,
        status: event.status,
      };

      try {
        await appendFile(logPath, JSON.stringify(entry) + "\n");
      } catch (error) {
        console.error("could not write audit log:", error);
      }
    });
  },
});
```

`execute.after` is a [hook](https://opencode.ai/v2/docs/build/plugins#hooks) that runs the provided code after any tool call succeeds or fails. We'll get into hooks a bit later.

# **Loading Plugins**

OpenCode automatically loads `.ts` and `.js` plugin files from these directories:

- Project-level: `.opencode/plugins/`
- Global: `~/.config/opencode/plugins/`

Project plugins are for _team_ behavior in a given repo; global plugins (i.e., global to your system user account) are personal.

For example, the plugin that maintains an audit log for a project belongs at `.opencode/plugins/audit-log.ts`:

```tsx
import { appendFile } from "node:fs/promises";
import { join } from "node:path";
import { Plugin } from "@opencode/plugin";

export default Plugin.define({
  id: "bootdev.audit-log",
  setup: async (ctx) => {
    const logPath = join(ctx.location.directory, "audit.jsonl");

    await ctx.tool.hook("execute.after", async (event) => {
      const entry = {
        timestamp: new Date().toISOString(),
        sessionID: event.sessionID,
        tool: event.tool,
        status: event.status,
      };

      try {
        await appendFile(logPath, JSON.stringify(entry) + "\n");
      } catch (error) {
        console.error("could not write audit log:", error);
      }
    });
  },
});
```

## **Plugin Dependencies**

Since the plugin code imports from [`@opencode/plugin`](https://www.npmjs.com/package/@opencode/plugin), you'll also need to add a `package.json` file in the `.opencode` directory with that dependency listed:

```json
{
  "name": "course-learn-ai-coding",
  "private": true,
  "type": "module",
  "dependencies": {
    "@opencode/plugin": "2.0.3"
  }
}
```

Run `bun install` from `.opencode` to install local plugin dependencies. _You'll want to `.gitignore` the `node_modules` directory_.

##

# **Install Plugins**

If you want to install someone else's plugin, just add the relevant [npm](https://www.npmjs.com/) package name to the [`plugins`](https://opencode.ai/v2/docs/plugins#configure) array in `opencode.jsonc`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": ["opencode-example-plugin", "@my-org/custom-plugin"]
}
```

OpenCode installs each package and its dependencies in a separate cache directory.

Again, list the plugin in project config if it's meant to be shared with collaborators, or in your global config for personal setup.

## **List Plugins**

The CLI can list the currently configured plugins, showing the ID, version, and source of each:

```bash
opencode plugin list
```

By default, OpenCode's built-in plugins are excluded. To include those as well:

```bash
opencode plugin list --builtin
```

# **Plugin Transforms**

[Transforms](https://opencode.ai/v2/docs/build/plugins#transforms) let plugins change the definitions OpenCode uses for tools, agents, models, and other features. For example, a plugin can adjust a tool's description or choose a default agent.

This is useful when you're packaging a customized OpenCode experience for a team. The plugin can inspect existing definitions and apply changes in code.

## **Updating a Tool**

Suppose you're working on a project that includes generated files. This plugin adds a reminder to the `read` tool's description:

```tsx
import { Plugin } from "@opencode/plugin";

export default Plugin.define({
  id: "bootdev.generated-files",
  setup: async (ctx) => {
    await ctx.tool.transform((tools) => {
      tools.update("read", (tool) => {
        tool.description +=
          "\nFor generated files, find the source template before proposing edits.";
      });
    });
  },
});
```

`ctx.tool.transform()` lets the plugin inspect and modify OpenCode's tool definitions. `tools.update("read", ...)` then finds the `read` tool and makes the specified changes.

## **Plugin Hooks**

[Hooks](https://opencode.ai/v2/docs/build/plugins#hooks) let plugins intercept live OpenCode operations and inspect or modify them.

OpenCode provides a variety of runtime hooks. Here are some examples (_not_ exhaustive):

- `ctx.tool.hook("execute.before", callback)` runs before a tool executes
- `ctx.tool.hook("execute.after", callback)` runs after a tool succeeds or fails
- `ctx.session.hook("context", callback)` modifies the system prompt, messages, or tools before a model call
- `ctx.session.hook("http.request", callback)` inspects or modifies a provider request
- `ctx.session.hook("http.response", callback)` inspects or replaces a provider response

**Transforms** change the _definitions_ of tools, skills, agents, etc. **Hooks** intercept live _operations_.

Hook callbacks run in the order they're registered. If one throws, the operation that it intercepted can fail – so keep hooks fast and handle any expected errors inside the callback.

# **Plugin Tools**

OpenCode registers every custom tool through a plugin. A published plugin can bundle tools with commands, skills, agents, or hooks so other developers can install the whole extension at once.

Use a skill or agent when a workflow needs only _instructions_. Add a tool when it _needs code_, for example to query an API or database.

To register a tool in a plugin, call `tools.add()` inside a [`ctx.tool.transform()`](https://opencode.ai/v2/docs/build/plugins#tools) callback. Here's a plugin that fetches the top comment on a [Hacker News](https://github.com/HackerNews/API) post:

```tsx
import { Plugin} from "@opencode/plugin";

type HNItem = {
  text?: string;
  kids?: number[];
};

async function getItem(id: number): Promise<HNItem | null> {
  const res = await fetch(
    `https://hacker-news.firebaseio.com/v0/item/${id}.json`,
  );
  if (!res.ok) {
    throw new Error(`failed to fetch Hacker News item${id}`);
  }
  return (await res.json()) as HNItem | null;
}

export default Plugin.define({
  id: "bootdev.hn-top-comment",
  setup: async (ctx) => {
    await ctx.tool.transform((tools) => {
      tools.add({
        name: "hn_top_comment",
        description: "Get the top comment for a Hacker News post by ID",
        input: {
          type: "object",
          properties: {
            post_id: { type: "number" },
          },
          required: ["post_id"],
          additionalProperties: false,
        },
        output: {
          type: "object",
          properties: {
            comment: { type: "string" },
          },
          required: ["comment"],
          additionalProperties: false,
        },
        execute: async (input) => {
          const { post_id } = inputas { post_id: number };
          const post = await getItem(post_id);
          if (!post) {
            throw new Error(`Hacker News post${post_id} was not found`);
          }
          const topCommentID = post.kids?.[0];
          const item = topCommentID? await getItem(topCommentID) : null;
          const comment =
            item?.text?? "The top comment's text is unavailable.";
          return {
            output: { comment},
            content: comment,
          };
        },
        options: { codemode: false },
      });
    });
  },
});
```

Tool names are normalized, and duplicate names can collide. Use a specific name or namespace instead of trying to replace a built-in tool.

# **Publishing Plugins**

An OpenCode plugin published on npm uses the same default export as a local plugin. So if you want to publish a plugin, you can treat it as a normal ECMAScript module (ESM), with the plugin runtime listed in `dependencies`:

```json
{
  "name": "my-slop-opencode-plugin",
  "version": "0.1.0",
  "type": "module",
  "exports": "./dist/index.js",
  "dependencies": {
    "@opencode/plugin": "2.0.3"
  }
}
```

The `exports` field identifies the file OpenCode loads. There are two options:

- **Compiled JavaScript:** Use `"exports": "./dist/index.js"` as above, compile the plugin's TypeScript code, and include the generated files in the published package.
- **TypeScript source:** Use `"exports": "./src/index.ts"` and include the source files in the published package. OpenCode [can load TypeScript directly](https://opencode.ai/v2/docs/build/plugins#publish).

# **Accountability**

As an AI-enabled software engineer, now more than ever (although this has _always been true_), the value you provide to your team is **not** the number of lines of code you ~~generate~~ write.

Also, no matter how great an agent is at producing code, the CEO of a company isn't going to spend all their time prompting the agent to code for them. **They have other things to do** (at least, the good ones...).

- Click to hide video

You _do_ offer value in your:

- Ability to understand the code the agent produces – not just _what_ it does, but _why_ that's **a good way** to do it.
- Expertise to protect the codebase from vulnerabilities.
- Judgment to know when to push back on a feature because it will add too much complexity/latency/cost for the value it provides.
- Time and care that you put into prompting, re-prompting, and fixing AI-generated code, and ensuring its safe rollout.

Perhaps most importantly, you provide **`your own end-to-end accountability`** for the code you ship.

## **It's Not How the Sausage Is Made**

It really doesn't matter to your users _or your team_ how each individual line of code in your PRs was written.

- Did you type it at 150 wpm in Neovim?
- Did you copy/paste it from Stack Overflow?
- Did your agent generate it for you?

_No one cares_.

The bottom line is that the code is _your responsibility_, and saying "The agent wrote it" is _not_ an excuse for bad code. In fact, it's a _worse_ excuse than "I wrote it" because if you wrote it, at least you were trying. **I'd rather have a team member who tries and fails than one who wants to be lazy and redirect blame.**

# **Evidence Debugging**

Agents are _pretty good_ at reading code and guessing what might be wrong, but "pretty good at guessing" is not the bar for production code.

The most effective tactic for AI debugging is to push it toward **concrete evidence** as quickly as possible:

- Traces
- Structured logs
- Failing test outputs
- Reproduction scripts
- User reports/issues
- Real request/response payloads with secrets removed

## **Don't Let It Patch Blindly**

For debugging tasks, use prompts that explicitly _forbid_ speculative fixes:

> Before changing behavior, generate hypotheses, add temporary structured instrumentation, reproduce the bug, and explain which evidence confirms the root cause.

When AI can't immediately solve a problem, it loves to make guesses and start applying patches, and nothing bloats a codebase more than hacky band-aid code that doesn't actually solve the problem.

##

# **Refactoring**

[Refactoring](https://en.wikipedia.org/wiki/Code_refactoring) is when you take some code that does something, and change it!

... to do the exact same thing.

Well, the same thing **in a better way**. By "better," we usually mean:

- More readable
- More maintainable
- More extensible

The behavior of the code doesn't change, but the structure does. Sometimes you can remove hundreds of lines of code (yay!). Sometimes you add a few lines, but now it's so much easier to understand (also yay!).

My favorite refactors are when you update the architectural structure of the code (oftentimes by moving around the abstraction layers), and now a feature that was going to touch 500 lines of code now only changes 40. **This is common, but it requires developer expertise.**

## **Be Purposeful About Refactoring**

Almost all changes to a codebase are one of three types:

1. New features
2. Bug fixes
3. Refactors

New developers often underestimate the importance of _dedicated refactor commits_. Do them!

## **AI Is Good at Refactoring**

Refactoring is _more_ important with AI, not less. Because AI agents can sling so much garbage text so fast, you don't need to optimize for the number of lines written (sorry [Garry](https://bcantrill.dtrace.org/2026/04/12/the-peril-of-laziness-lost/)). Try to maximize the percentage of AI-produced lines of code **that you don't have to manually fix**.

AI is really good at refactoring. It has all the file-editing tools. You can give it style guides. It has context; it has examples.

The problem is that _it won't do it_, or at least _it won't do it well_, if you don't tell it how. Make that part of your workflow.

# **Good Code**

Perhaps counterintuitively, in a world with AI coding agents, _great codebases_ are more important than before. You'll hear business people opining that "the code doesn't matter anymore" or "the cost of producing software is going to zero," but those are **uninformed opinions** from non-technical people. Sorry not sorry.

Agents **primarily** want to finish the task in front of them. They do **not** inherently care about:

- The engineer who will read this code two months from now
- The next task in your Jira backlog that will build on this change
- The function on line 117 that seems to do nothing, but which Steve said NOT TO TOUCH because prod breaks in weird ways if you delete it

It's **your** job to care about that stuff. You have much more than a single ephemeral window of context about your codebase, team, company, and users.

## **Two Truths**

1. AI agents can make you _more_ productive in a great codebase.
2. AI agents can turn a good codebase into a bad one _rapidly_.

## **Aiming the Slop Cannon**

When you prompt, be sure to demand things that you care about:

- Minimal diffs
- Existing patterns over novelty
- Clear naming conventions

But just asking the clanker _is still not enough_. You always have to review the code, understand the architecture of the project, and yes, **very often** you will still need to force the agent to go down a different path from what it initially thought was best.

# **Incremental Changes**

I'm not gonna lie, it does feel _really_ nice when you write a fat, detailed prompt and refine it with the agent, then the agent one-shots a 1,000-line change in almost exactly the way you wanted it.

And that _does_ happen.

But you can also waste a lot of time pulling the slot machine lever again and again, hoping for that sweet jackpot.

When you _can_ break a change into smaller steps, it's still a good idea to do so. Context isn't infinite, and the smaller the changeset, the quicker it is to get the agent back on track when it inevitably isn't doing quite what you want.

# **Workflow**

The tasks you work on will vary from single-line changes to multi-file features that require new infrastructure to be deployed.

That means sometimes your workflow will be as simple as one-shotting a single-sentence prompt. Other times, it will be a full 30-message back and forth with the agent before you even let it change a single line. And sometimes, you'll still execute the change (gasp) _by hand_.

That said, in most cases, the following basic workflow will serve you well. Have the agent:

1. **Explore** the codebase and constraints
2. **Plan** the change if it's non-trivial
3. **Implement** the smallest correct version
4. **Verify** with real feedback loops

## **Why This Works**

Planning and implementing are obvious steps – and hopefully, verifying is too. The most overlooked part in my experience is the first step: **exploring** the codebase, the constraints, documentation, and more.

Without _really good context_, the agent's plan is going to be suboptimal. The "way to build a notes feature" is going to look very different for a local-first app like Obsidian than it will for a realtime web-based app like Google Docs. Don't be afraid to force the agent to go read!

And exploring shouldn't be limited to the codebase. Agents have the `webfetch` tool! Make it do research about common approaches, which libraries exist, and anything else you think might be relevant.

# **Multiple Agents**

Are you _ready for the hack_? The one trick that can **finally make you a 10x engineer**?

... okay, maybe not. But a 1.2x engineer? Or a 2x engineer? In my experience, it's closer to 1.5x.

The trick is **multiple agents**.

If all you do is prompt your agent, and then just sit there with a blank stare on your face ~~while you contemplate the meaninglessness of this existence and whether you'll ever find true love~~, you probably won't be much more productive than if you were to just type the change yourself. Agents can produce code quickly, but part of the reason their slop is _remotely tolerable_ is because they go through **so many** tool calls and iterations before showing you the result.

And that's _slow_.

So, oftentimes the real productivity boost comes from the fact that you can go do something else while you wait. Unfortunately, if you just spin up another instance of OpenCode in the same directory, the two agents can step on each other's work.

## **Use Git Worktrees**

While you _can_ simply copy your entire codebase into another directory and have a second agent work there, that's pretty clunky. Frankly, I almost never used the [`git worktree`](https://git-scm.com/docs/git-worktree) command before I started coding with AI, but now I use it **all the time**.

A Git worktree is a way to switch to another [`git branch`](https://git-scm.com/docs/git-branch), but actually work on that branch in another directory on the same machine. The worktree is still linked to the original Git repository, so you can easily share and merge the changes when you're done.

We cover worktrees in our [Git 2](https://www.boot.dev/courses/learn-git-2) course. I won't rehash it all here, but the basic commands are:

```bash
# create a new worktree at FILEPATH
git worktree add FILEPATH

# list all worktrees
git worktree list
```

The key benefit of a worktree is that it provides a separate working directory while sharing the same Git repository and history. Each agent can work on its own branch without touching another agent's in-progress files.

I usually have two worktrees per project, one agent running in each. Honestly, I've tried to run three agents at a time, but the context-switching (at least for me) gets to be too much at that point. I'd only go that far if an agent were going to churn for literal _hours_ unsupervised.

# **Keep Learning**

Compared to current agents, agents from six months ago are _mouthbreathers_. Until proven otherwise, we can expect that pace of change to continue.

This course contains the current best practices, but we can expect the SOTA to change. This course is updated constantly to stay evergreen, but realize _you_ need to stay up to date, too.

## **Models Are Increasingly Capable**

Each new SOTA model release seemingly aims to correct the previous model's flaws based on users' feedback. It's not that they are necessarily _smarter_, they are just _trained_ on more relevant data and tasks. What that means for you is your AGENTS.md, skills, and tools might already be **obsolete**.

The newest models:

- Don't make the same mistakes
- Know how to do more things
- Need less babysitting

Review your setup for each new model to see what you simply don't need anymore. Over time, you should _remove more prompting_ than you add.

## **Agent Harnesses Are Constantly Improving**

OpenCode and (most) other coding agents are constantly updated to adapt to the latest models and use cases. What you use a plugin or tool for now could become a feature later. A feature you rely on currently might be eliminated down the road.

Embrace the change to your workflow. `You should customize your preferred coding agent *as little as possible*` for best results.
