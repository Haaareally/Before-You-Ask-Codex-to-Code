# What is all you need using codex 

[简体中文](./README.md) | English

<p align="center">
  <i>“Give a man a fish and you feed him for a day; teach a man to fish and you feed him for a lifetime”</i><br>
  <sub>Lao Tzu</sub>
</p>

An open-source guide to using Codex well. The point is not just learning how to open Codex, but how to turn it into a stable, reusable, and verifiable engineering workflow.

This guide is written from official OpenAI Codex documentation and a common bilingual README pattern used across GitHub repositories.

## 1. Basic Setup

Keep one rule in mind: put personal defaults in `~/.codex/config.toml`, and put repo-specific behavior in `.codex/config.toml`. OpenAI's own best-practices guide recommends this layered setup instead of stuffing everything into one-off prompts.

You can start using Codex from four surfaces:

- App: best for local development, review, worktrees, and recurring tasks.
- IDE Extension: best when you want file context and fewer context switches.
- CLI: best for shell-heavy workflows, scripting, and remote environments.
- Cloud: best for background runs, parallel work, and GitHub repository tasks.

According to the official quickstart, the app is available on macOS and Windows, while the CLI supports macOS, Windows, and Linux. You can sign in with either a ChatGPT account or an OpenAI API key.

A practical starter config looks like this:

```toml
# ~/.codex/config.toml
model = "gpt-5.4"
approval_policy = "on-request"
sandbox_mode = "workspace-write"

[sandbox_workspace_write]
network_access = false
```

Why this is a good baseline:

- `model = "gpt-5.4"`: the official sample config uses it as the recommended example for most users.
- `approval_policy = "on-request"`: approval stays in the loop when needed.
- `sandbox_mode = "workspace-write"`: Codex can edit inside the active workspace, but not freely outside it.
- `network_access = false`: no outbound network by default.

If you are new to coding agents, OpenAI recommends starting with tighter defaults and only loosening permissions for trusted repos or clear workflows. Another underrated habit from the quickstart docs is using Git checkpoints before and after each task so Codex output stays easy to compare and revert.

A good setup sequence is:

1. Configure your global `config.toml`.
2. Add `.codex/config.toml` only when a repo needs overrides.
3. Create a Git checkpoint.
4. Ask Codex to explain the project before asking it to modify the project.

## 2. AGENTS.md and Skills

People often mix these up, but they solve different problems.

### `AGENTS.md` is for durable project rules

The official docs state that Codex reads `AGENTS.md` before doing work, then builds an instruction chain from global guidance, repo guidance, and deeper directory-specific guidance.

In practice:

- `~/.codex/AGENTS.md`: your personal defaults
- repo root `AGENTS.md`: project-wide expectations
- nested `AGENTS.override.md` or `AGENTS.md`: more specific local rules

That makes `AGENTS.md` the right place for:

- project goals and background
- required commands such as `test`, `lint`, or `build`
- style and naming conventions
- risk boundaries such as "do not change schema" or "ask before touching CI"
- a clear definition of done

A useful repo-level example:

```md
# AGENTS.md

## Repository Rules

- Prefer minimal, high-confidence changes.
- Run `pnpm test` and `pnpm lint` before finishing.
- Update docs when public behavior changes.
- Ask before adding dependencies or changing CI.
```

The official docs also support fallback filenames through `project_doc_fallback_filenames`, so existing files such as `TEAM_GUIDE.md` or `.agents.md` can join the discovery chain.

### `skills` are reusable workflows

OpenAI defines skills as reusable workflows. A skill is not just another prompt. It packages a repeatable task into something Codex can trigger, load, and reuse consistently.

A typical skill directory looks like this:

```text
.agents/skills/release-notes/
├── SKILL.md
├── references/
│   └── checklist.md
└── scripts/
    └── collect_changes.sh
```

`SKILL.md` is required, and it should at least include `name` and `description`:

```md
---
name: release-notes
description: Draft release notes when the user asks for changelog or version summary.
---

Produce a concise release note with notable changes, risks, and follow-ups.
```

One important detail from the official docs: skills use progressive disclosure. Codex starts with a skill's metadata and only loads the full `SKILL.md`, references, and scripts when it decides the skill is relevant. That is why the `description` has to be specific and scoped.

The simple rule of thumb is:

| Situation | Put it in |
| --- | --- |
| durable repo-wide rules | `AGENTS.md` |
| deeper directory-specific rules | nested `AGENTS.override.md` |
| repeatable workflows | `skills` |
| one-off task-specific instructions | the current prompt |

If you want to get truly good at Codex, one high-return move is this: anything you have explained three times belongs in `AGENTS.md`; anything you have done three times belongs in a `skill`.

## 3. Extra Capabilities

The real difference between casual and serious Codex usage often comes from the supporting capabilities, not just the model.

### MCP

MCP is the right layer when you want Codex to access external docs, internal tools, knowledge bases, or custom services. The official docs describe two main ways to manage it:

- use `codex mcp`
- or edit `config.toml` directly
- scope it globally or per trusted project

If you frequently need Codex to read documentation, inspect internal systems, or call custom tools, MCP is usually the first capability worth adding.

### Plugins

OpenAI defines plugins as installable bundles of skills, app integrations, and MCP servers. The practical way to think about them is: package the workflow, not just the prompt.

Plugins make sense when:

- multiple teammates need the same set of skills
- you want to bundle GitHub, Slack, Drive, or other external connections
- you already have a stable workflow and want others to install it quickly

### Subagents

This is one of the most valuable features for complex work. The official docs explicitly say two things:

- subagents are useful for highly parallel work such as codebase exploration or a multi-step feature plan
- Codex only spawns them when you explicitly ask, and they cost more tokens than a single-agent run

So the right pattern is not "always use subagents", but "use 2-3 subagents only when the task is truly parallel", for example:

- one agent maps architecture
- one agent finds tests and risks
- one agent implements or drafts the plan

You can prompt it like this:

```text
First understand this repository, then use 2-3 subagents in parallel to:
1. map the core modules and call paths
2. identify tests and risk areas related to this change
3. propose the smallest viable implementation plan
Then have the main agent consolidate the result and execute.
```

### Automations

The Codex app supports recurring background tasks, and the official docs explicitly note that automations can be combined with skills. Good uses include:

- daily failure or error triage
- scheduled summaries of recent code changes
- recurring checks for docs, dependencies, alerts, or review queues

Once a task becomes stable enough that you no longer need to re-explain it every time, it should probably stop living as a manual prompt and become an automation.

### Worktrees, built-in Git, and the integrated terminal

These features are easy to underestimate, but they decide whether Codex fits a real development workflow:

- `Worktree`: isolate changes and avoid polluting your current branch.
- built-in Git diff / commit / PR support: keep review and iteration close together.
- integrated terminal: let Codex read command output and continue working from test or build results.

If you want Codex in daily engineering work, these are not optional details. They are part of the operating model.

## 4. How to Actually Get Good at Codex

Getting good at Codex is not about memorizing clever prompts. It is about becoming a workflow designer instead of staying only a prompt writer.

### Learn to define task boundaries

A weak prompt:

```text
Fix this.
```

A much better prompt:

```text
Goal: fix the intermittent no-response issue after login form submission
Constraints: do not change the API contract, do not add dependencies
Acceptance: add one regression test, run relevant tests, summarize remaining risk
Process: read the related files first, give me a plan, then implement
```

Codex becomes much more stable when the goal, constraints, and acceptance criteria are explicit.

### Make it understand before you make it modify

For unfamiliar repos, the first turn should usually not be "write code now". A better sequence is:

1. ask it to explain the structure, key modules, and call flow
2. ask it to identify the change surface, risks, and test surface
3. then ask for the smallest viable implementation

That one habit removes a lot of rework.

### Always include verification in the task

The official best-practices guide is explicit here: do not stop at asking Codex to make a change. Ask it to add tests when needed, run relevant checks, confirm the result, and review the work before you accept it.

A reliable finishing template is:

```text
Before you finish:
1. run the relevant tests or checks
2. tell me whether they all passed
3. if validation is incomplete, list the remaining risks clearly
4. then give me the final conclusion
```

### Productize what works

This is the real line between "using Codex" and "using Codex well":

- temporary instruction -> keep it in the prompt
- durable rule -> move it into `AGENTS.md`
- repeatable workflow -> turn it into a `skill`
- recurring task -> turn it into an automation
- parallel complex work -> explicitly ask for `2-3` subagents

Once you start organizing Codex this way, it stops being just a chat window and becomes an engineering system that improves over time.

### Practice on real tasks, not only demos

The fastest way to improve is not collecting prompt tricks. It is repeatedly using Codex on your own real work:

- explain an unfamiliar module
- fix a low-risk bug
- add a missing test
- review a diff or PR
- convert a repeated task into a skill

After a few cycles, the pattern becomes obvious: the ceiling is not just the model. The ceiling is how well you set up the environment, durable rules, tools, and verification loop around it.

## References

- [Codex Quickstart](https://developers.openai.com/codex/quickstart)
- [AGENTS.md Guide](https://developers.openai.com/codex/guides/agents-md)
- [Skills](https://developers.openai.com/codex/skills)
- [Subagents](https://developers.openai.com/codex/subagents)
- [MCP](https://developers.openai.com/codex/mcp)
- [Plugins](https://developers.openai.com/codex/plugins)
- [Automations](https://developers.openai.com/codex/app/automations)
- [Codex App Features](https://developers.openai.com/codex/app/features)
- [Agent Approvals & Security](https://developers.openai.com/codex/agent-approvals-security)
- [Best Practices](https://developers.openai.com/codex/learn/best-practices)
