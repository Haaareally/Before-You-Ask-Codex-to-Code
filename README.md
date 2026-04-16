# What is all you need using codex 

简体中文 | [English](./README.en.md)

<p align="center">
  <i>“授人以鱼不如授人以渔”</i><br>
  <sub>老子</sub>
</p>

一个开源的Codex讲解，本项目的重点不是针对某个非常具体特定的场景去给一套skills或者配置模版，而是告诉大家哪些能显著提高codex使用体验，一定程度降低模型幻觉，以及如何和codex进行磨合。***这个repo中的文件本质上不会有很大帮助，帮助大的是下面的文字内容，希望大家耐心看完，一定会有收获***。本人是用codex进行一些研究性质工作的，这是我的使用背景，那么就让我们开始吧！！！

## 1. 使用Codex以及和Codex磨合
我一开始并不想介绍一堆文件和配置参数文件，我想告诉大家的是，codex是一个助手，他不是你一个项目的大脑或者说领导者，相反，你才是。

和codex先聊的很透彻一起吃透一些架构和技术点才是让他写代码的第一步，如果一上来让他想然后让他写肯定会出错--不管是立马运行代码或者未来出现深层次问题。

我的第一个想法以及我觉得最重要的点就是***一定一定要和codex先从打磨想法和架构开始***，你要理解一些重要架构和技术点，然后说出你的想法，让他带入思考。或许这听起来没有什么skills靠谱，但是相信我，和我这个建议相比下面很多的想法都没那么重要。

关于如何用好codex其实我们需要的是**采纳一些共性的使用技巧，然后多用多给codex反馈**。

下面这个循环，比“一上来就让 Codex 直接写完”更接近真实且高质量的使用方式：

```mermaid
flowchart LR
    A["使用一些基础的 AGENTS.md 和 prompt 技巧"]
    B["开始和 Codex 聊技术点、边界和架构想法"]
    C["聊得差不多后，给出反馈并让 Codex 开始写代码"]
    D["任务过程中碰到问题、发现新约束或新共识"]
    E["把稳定结论和通用规则反馈进 AGENTS.md"]
    F["继续接着聊技术点、实现方式和下一轮方向"]

    A --> B --> C --> D --> E --> F
    F --> C
```

这个流程里有三个点尤其重要：

- `prompt` 负责把这一次任务讲清楚。
- `AGENTS.md` 负责把多次任务里反复出现的共识沉淀下来。
- 反馈不是“修修补补”，而是在逐步建立你和 Codex 的协作方式。

因此不难看出，Vibe Coding不是什么很复杂的技术，也不会有太多能玩出花的东西，但是当下阶段不能指望他从有想法到写代码到完全落地跑通一气呵成，在没有你的介入下。***现在的Vibe Coding把它当作打怪升级，先用一套新手村装备，慢慢打怪，慢慢磨练你驾驭他的技术，最后它就好比你身上的装备武器能带你完成更难的任务。***

## 2. 基础配置
先记住一个核心原则：`~/.codex/config.toml` 放个人长期偏好(**人话: 让codex写代码的默认权限等设置**)，`.codex/config.toml` 放仓库级行为(**人话: 特定文件夹你想让codex获取的权限**)。官方最佳实践也明确建议把个人默认配置和 repo 配置分层维护，而不是把所有东西都塞进一次性的 prompt 里。

Codex 使用有以下几种方法：

- Desktop Codex：适合本地开发，最大的优点是功能全面。一些plugins可以直接浏览安装，非常方便，但是如果是一开始用codex其实下面的一些codex使用方法差别不大。个人觉得最有用的是写一个automations，每天整理技术前沿信息。
- IDE Extension：适合边看文件边提问，科研任务很多时候需要ssh链接，个人觉得extension的codex也完全够用，*如果不够用，那就服务器那边去codex cli起一些对话然后进行一些extension没法操作的配置，然后过一会extension中可以看到cli开启的对话*。
- CLI：适合 shell-heavy 工作流、脚本化使用、远程环境，我不常用，但是**功能和Desktop Codex差别不大**



推荐先用一个保守但实用的起步配置：

```toml
model = "gpt-5.4"
approval_policy = "on-request"
sandbox_mode = "workspace-write"

[sandbox_workspace_write]
network_access = false
writable_roots = ["YOUR_PROJECT_PATH"]
```

这套配置的意思很简单：

- `model = "gpt-5.4"`：官方示例配置里给多数用户的推荐模型，这里建议大家基本就用这个模型，效果足够，token也不会烧很快。
- `approval_policy = "on-request"`：需要时再请求你批准。如果你胆子大又需要一堆窗口一起跑任务，可以换成"never"
- `sandbox_mode = "workspace-write"`：允许在当前工作区改代码，但不越界。
- `network_access = false`：默认不放网络，只有确实需要时再开，不是我们理解的离线，正常的search有需求时候会联网。
- `writable_roots = ["YOUR_PROJECT_PATH"]`: 主要是在项目内部的.codex/设置，就是可以让codex操作的文件



## 3. 关于 AGENTS.md 和 skills

### `AGENTS.md` 是仓库长期规则

这个文件就是codex必须遵守的一些规范，**但是不要觉得必须要用别人写好的成熟的AGENTS.md文件**，可以先按照我下面建议包含的内容有一个初版，*感觉什么时候模型不听话了，prompt也没法阻止的时候可以根据自己的问题修AGENTS.md*

因此，`AGENTS.md` 最适合放这些内容：

- 项目背景和目标
- 必跑命令，例如 `test`、`lint`、`build`
- 代码风格、目录约定、命名规范
- 风险边界，例如“不要改 schema”“不要碰线上配置”
- 完成定义，例如“必须补测试”“必须更新 docs”

Codex甚至大部分的模型在完成任务的时候一些见的少的以及一个任务做久了幻觉会很严重，同时因为context的压缩一些规矩会忘掉。

这里结合我的经验给大家两个建议必须加上的一些内容，能够有效**缓解模型幻觉和复杂任务上下文消耗过快**:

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
就是上面几点能让大部分时候codex不再阿谀奉承有辩证思考，并且在解决稍微复杂点的任务或者说没有太多人做过的任务时候幻觉减轻，以及一定程度降低context消耗速度。
具体原理大家可以问AI，让我解释的话其实就好比人干活的时候如果不借助外部的资料和他人做过的成果，就会钻牛角尖，这就是模型幻觉；当没人一起合作时候你要记住的东西就特别多，这就造成了context很长。


### `skills` 是可复用工作流

先说一个个人观点: **你的大部分任务都不需要skills，并且别人开源的skills很多时候对你弊大于利**，图一乐可以，真干起活来会出现各种问题，***如果你没有特别垂直的任务，跳过这个现在爆火的技术即可。***

官方把 skills 定义成 reusable workflows。它不是“再写一份提示词”，而是把一类重复任务沉淀成可触发、可复用、可分发的能力包。

一个 skill 目录通常长这样：

```text
.agents/skills/release-notes/
├── SKILL.md
├── references/
│   └── checklist.md
└── scripts/
    └── collect_changes.sh
```

还在饶有兴致的看skills?止步于此吧，如果你真的需要skills的时候再去了解学习吧。

## 4. 关于额外的功能

### MCP

MCP 适合把外部文档、内部工具、知识库、系统接口接进 Codex。官方文档给出的配置方式很直接：

- 用 `codex mcp` 管理
- 或者直接改 `config.toml`
- 既可以配全局，也可以只配在可信项目里

举个简单的例子，Github的MCP和你用了我的最基础的AGENT.md然后关键时候agent去在GitHub上搜索有什么区别吗？GitHub的MCP能让agent访问到你的一些私人repo，单纯的agent的web search只能搜到公开的repo。其他区别呢？基本没了。所以你可以自己衡量一下有没有必要去了解和配置。

### Plugins

自己做一个任务用着舒服了打包丢给别人让别人再做这个任务也舒服的一个功能。本质上就是可安装分发包。

适合上插件的场景：

- 团队里很多人都需要同一组 skills
- 你想把 GitHub、Slack、Drive 之类的外部连接打包交付
- 你已经有一套稳定工作流，想让别人一装就能用

### Subagents

上面说到subagents能一定程度缓解context飞速消耗，除此之外也能让你的一些复杂任务跑起来快一点，**本质上就是你之前对接的codex的main agent现在当小组长了，有自己一个团队一起干活了**，你说速度快不快？但是你付的工资--也就是token，会增加，很好理解吧。

关于怎么开始让subagent除了像我上面说的AGENTS.md中写一下，还可以prompt里直接说"任务有点复杂开2-3个subagent"，想要让prompt更加精细一点可以这么说:

```text
先理解这个仓库，再用 2-3 个 subagents 并行做以下事情：
1. 梳理核心模块和调用链
2. 找出和本次改动相关的测试与风险点
3. 给出最小可行实现方案
最后由主 agent 汇总结论并实施。
```

但是你指定subagent和让codex自己分配任务效果差别大吗？我只能说得看情况，我个人习惯让codex自行去分配subagent，就好比我是老板，我不想管下属的工作，我希望一个组长和我直接汇报。

### Automations

官方支持在 *Codex app* 里跑 recurring tasks，并且可以和 skills 组合使用。适合做这些事：

- 每天巡检错误日志或失败 CI
- 定期汇总最近代码变更
- 定时检查依赖、文档、告警、review 队列

如果某件事已经稳定到“不需要你每次重新解释”，它就不该一直靠手动 prompt 重复触发，而应该被做成 automation。

*没有以上需求的还有个很有意思的玩法，就是每天早上让他当你的新闻速递，当你觉得有些信息你不敢兴趣可以加在给他的指令中。*


## 5. 总结
怎么样，看到这儿是不是也觉得Codex这种vibe coding没那么很复杂的技术要掌握，Codex这种产品是连接人的语言想法和代码实现的桥梁，你的想法和经验永远是第一位，因此与其一下子用好多别人用的趁手的“武器”，不如打磨好自己的“装备”，多用多反馈，这才是Vibe Coding。


## 参考资料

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
