# Before You Ask Codex to Code

[简体中文](./README.md) | English

<p align="center">
  <i>“Give a man a fish and you feed him for a day; teach a man to fish and you feed him for a lifetime”</i><br>
  <sub>Lao Tzu</sub>
</p>

This is an open-source guide to using Codex well. The point is not to hand you a neat little bundle of skills or config templates for one narrow scenario. The point is to show which habits noticeably improve the Codex experience, reduce hallucinations to some extent, and help you build real working chemistry with Codex. The most useful part of this repo is not the files themselves; it is the written guidance below. I mainly use Codex for research-oriented work, and that is the perspective behind this guide.

## 1. Using Codex, and Learning How to Work With It

I do not actually want to start with a wall of config files and parameters. I want to start with one basic premise: Codex is a helper. It is not the brain of your project, and it is definitely not the leader. You are.

Talking through architecture and technical details with Codex before asking it to write code is usually the more stable first step. If you jump straight to “figure it out and code it,” it will often go wrong, whether that means immediate runtime issues or deeper problems that show up later.

My first point, and probably the most important one in this whole README, is this: ***start by shaping ideas and architecture with Codex before you ask it to implement***. You should first understand the key architectural and technical points yourself, then say your thoughts out loud and let Codex reason within that frame. That may sound less exciting than some fancy skill pack, but honestly, compared with this habit, a lot of the other tricks are secondary.

If you want to use Codex well, what you really need is **a small set of shared techniques, plus repeated use and repeated feedback**.

This loop is much closer to how high-quality work actually happens than “just have Codex do everything in one shot”:

```mermaid
flowchart TB
    A["Use a few basic<br/>AGENTS.md and prompt techniques"]
    B["Talk with Codex about<br/>technical details, boundaries, and architecture"]
    C["Once the direction is clear<br/>give feedback and let Codex start coding"]
    D["During the task, hit problems<br/>discover new constraints or new consensus"]
    E["Feed the stable conclusions<br/>and shared rules back into AGENTS.md"]
    F["Keep discussing technical choices<br/>implementation details and the next round"]

    A --> B --> C --> D --> E --> F
    F --> C
```

Three parts of this loop matter the most:

- `prompt` is where you explain the current task clearly.
- `AGENTS.md` is where repeated consensus gets written down.
- feedback is not just patching mistakes; it is how you gradually build a working collaboration model with Codex.

So the takeaway is not that Vibe Coding is some deep mystical art. It is not. But at the current stage, you also cannot expect it to go from “idea” to “code” to “fully working final result” without your involvement. ***It is more like leveling up in a game: start with beginner gear, fight small battles, build skill over time, and eventually Codex becomes part of your toolkit for harder work.***

## 2. Basic Setup

Keep one rule in mind: put long-term personal defaults in `~/.codex/config.toml`, and repo-level behavior in `.codex/config.toml`. In plain language: the first one is for your default Codex behavior, and the second one is for permissions or behavior you want in a specific project. The official best-practices docs also recommend this layered approach instead of squeezing everything into one-off prompts.

In practice, people usually use Codex in a few ways:

- Desktop Codex: great for local development, and its biggest advantage is that it is feature-complete. Some Plugins can be browsed and installed directly, which is very convenient. If you are just getting started, though, the different Codex surfaces are not as different as they may look. Personally, I think one of the nicest uses is setting up an Automation to collect technical updates every day.
- IDE Extension: good when you want to ask questions while reading code. Research work often involves SSH access, and I personally think the Extension version of Codex is already enough for many cases. *If it is not enough, you can start a few Codex CLI conversations on the server side to handle the setup work that feels awkward in the Extension, then later continue from the Extension once those sessions show up there.*
- CLI: good for shell-heavy workflows, scripting, and remote environments. I do not use it the most, but **feature-wise it is not dramatically behind Desktop Codex**.

A conservative but practical starter config looks like this:

```toml
model = "gpt-5.4"
approval_policy = "on-request"
sandbox_mode = "workspace-write"

[sandbox_workspace_write]
network_access = false
writable_roots = ["YOUR_PROJECT_PATH"]
```

The rough meaning of this setup is:

- `model = "gpt-5.4"`: this is the model shown in the official sample config for most users. I would recommend starting here too. The quality is strong enough, and token burn usually stays reasonable.
- `approval_policy = "on-request"`: Codex asks you when approval is needed. If you are feeling brave and want to run a lot of windows in parallel, you can switch to `"never"`.
- `sandbox_mode = "workspace-write"`: Codex can edit inside the current workspace without wandering everywhere else.
- `network_access = false`: network access is off by default and only opened when really needed. It is not exactly the same thing as what most people casually mean by “fully offline”; in practice, the normal search-related capabilities are often still enough.
- `writable_roots = ["YOUR_PROJECT_PATH"]`: you can think of this as specifying extra project paths that Codex is allowed to write to.

## 3. AGENTS.md and Skills

### `AGENTS.md` is for long-term repo rules

This file is basically where you put the rules Codex is expected to follow. **But do not think you need to find some polished, battle-tested AGENTS.md written by someone else before you can even begin.** You can absolutely start with a first draft based on the kinds of content listed below. Later, when the model starts getting slippery and prompts are no longer enough, that is when you refine AGENTS.md based on your real problems.

`AGENTS.md` is usually the right place for:

- project background and goals
- required commands such as `test`, `lint`, or `build`
- style rules, directory conventions, and naming rules
- risk boundaries such as “do not change schema” or “do not touch production config”
- the definition of done, such as “must add tests” or “must update docs”

Codex, like most models, tends to hallucinate more when a task becomes rare, weird, or simply too long. On top of that, as context gets compressed, rules slowly fall out of memory.

Based on my own experience, these are the kinds of additions that are especially worth putting in, because they can help **reduce hallucinations and slow down context bloat during more complex tasks**:

```md
# AGENTS.md

## Communication style
- Be objective, rigorous, and critical.
- Do not flatter, overpraise, or agree too quickly.
- Maintain a sober, evidence-seeking tone when discussing ideas; do not present speculative claims as established facts.

## Workflow
- Do not rely only on internal model knowledge for research discussions when external evidence is important.

## Coding workflow
- Before writing substantial code, first propose a minimal implementation plan.
- Prefer the smallest runnable slice first.
- Keep changes localized unless a broader refactor is explicitly requested.

## Tool usage
- Use external tools such as GitHub or paper/document access when external evidence is needed.
- When discussing ideas, related work, or external implementations, proactively search for relevant evidence when it is likely to improve accuracy or sharpen criticism.
- Use subagents only for clearly separable tasks.
- Avoid spawning subagents for casual brainstorming or small edits.
- For complex tasks, it is acceptable to spawn a small number of subagents when doing so materially improves parallel exploration, implementation, or verification.
```

Those points often make Codex less eager to flatter and more willing to think critically. They also help with harder or less common tasks, where hallucinations usually become more obvious and context gets consumed faster.

The intuition is simple. Humans also get stuck in bad loops if they do not use outside references or previous work. That is one close analogy for model hallucination. And when nobody else is helping, the amount you need to remember yourself keeps growing, which is basically what long context feels like too.

### `Skills` are reusable workflows

Here is my very personal opinion: **most of your tasks do not need skills, and many open-source skills will probably create more trouble than value for your actual work.** They are fun to look at. They are much less fun when you try to rely on them for real work. ***If you do not have a highly vertical, highly repeatable workflow, you can safely skip this very fashionable topic for now.***

That said, the official definition is still useful: skills are reusable workflows. They are not just “one more prompt.” They are a packaged way to turn a repeated task into something triggerable, reusable, and shareable.

A skill directory usually looks like this:

```text
.agents/skills/release-notes/
├── SKILL.md
├── references/
│   └── checklist.md
└── scripts/
    └── collect_changes.sh
```

If you are still reading this part with great enthusiasm, my practical advice is: stop here for now. Come back and study skills when you actually have a real need for them.

## 4. Extra Capabilities

### MCP

MCP is for connecting external docs, internal tools, knowledge bases, and system interfaces to Codex. The official docs present the setup very simply:

- manage it with `codex mcp`
- or edit `config.toml` directly
- set it globally or only for trusted projects

Here is a very plain example: what is the difference between GitHub MCP and using my basic AGENTS.md approach, then asking Codex to search GitHub? One very intuitive difference is that GitHub MCP can let the agent access some of your private repos, while ordinary web search only reaches public ones. Whether that is worth the trouble for you is something you can judge for yourself.

### Plugins

If you have polished a task until it feels good to use, and then package it so other people can use the same workflow comfortably too, that is where Plugins become genuinely useful. In essence, this is distribution and installation for a workflow.

Good cases for plugins:

- a team needs the same set of skills
- you want to package external connections such as GitHub, Slack, or Drive
- you already have a stable workflow and want others to install it quickly

### Subagents

As mentioned above, subagents can help relieve context pressure to some extent. They can also make certain complex tasks run faster. **In plain language, the main Codex agent you talk to has now become a team lead with a few helpers.** That usually means more speed, but also more token cost. That tradeoff is not hard to understand.

As for how to get Codex to use subagents, you can put a small amount of guidance in AGENTS.md, or you can just say it directly in the prompt: “this task is a bit complex, use 2-3 subagents.” If you want to be more explicit, something like this works:

```text
First understand this repository, then use 2-3 subagents in parallel to:
1. map the core modules and call paths
2. identify tests and risk areas related to this change
3. propose the smallest viable implementation plan
Then have the main agent consolidate the result and execute.
```

Is there a big difference between explicitly assigning subagent work yourself and letting Codex split it up on its own? Sometimes yes, sometimes no. Personally, I usually let Codex decide. If I am the boss, I do not want to micromanage every individual contributor; I want one team lead reporting back to me.

### Automations

The official docs support recurring tasks inside the *Codex App*, and these can also be combined with skills. Good examples include:

- checking error logs or failed CI every day
- summarizing recent code changes on a schedule
- checking dependencies, docs, alerts, or review queues on a recurring basis

Once a task becomes stable enough that you no longer need to explain it every single time, it probably should stop living as a manual prompt and become an automation instead.

*And if none of that sounds useful, there is still a fun use case: have Codex act as your morning news digest. If there are topics you do not care about, just add that to the instruction.*

## 5. Summary

By this point, I think the overall picture is clearer: Codex-style Vibe Coding is not some secret technique that requires a giant bag of tricks. Codex is better understood as a bridge between human language, human judgment, and code execution. Your ideas and your experience still come first. So instead of rushing to copy everyone else’s shiny tools, it is often better to sharpen your own gear first, use Codex often, give it feedback often, and build the workflow gradually. That is much closer to what good Vibe Coding actually looks like.

## 6. Acknowledgments

Thanks to [@GuoLuPM](https://github.com/GuoLuPM). He also open-sourced an interesting [skills](https://github.com/GuoLuPM/skills) project that activates the relevant skills when the trigger conditions are met during development, and it is well worth a look.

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
