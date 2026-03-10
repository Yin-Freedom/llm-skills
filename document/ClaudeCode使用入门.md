# ClaudeCode使用入门

## ClaudeCode简介

ClaudeCode 是 Anthropic 官方推出的 AI 编程助手 CLI 工具。核心创建者是 Boris Cherny ，最初从“终端里的Agent”原型一路演化到逐步具备读代码、改文件、循环执行任务的能力。

**与其他工具的对比：**

| 工具 | 形态 | 工作方式 | 适用场景 |
|------|------|----------|----------|
| GitHub Copilot | IDE 插件 | 行级代码补全 | 编码辅助 |
| Cursor | IDE | 对话式辅助 | 编程辅助 |
| LangChain | 框架/库 | 链式调用、代理编排 | 构建 LLM 应用 |
| PocketFlow | 轻量级框架 | 工作流编排 | 构建 Agent 应用 |
| ClaudeCode | CLI agent | 任务级自主完成 | 编程助手 |

**适用场景：** 创建新项目、重构代码、调试问题、编写测试、探索陌生代码库。

**不适用场景：** 替代人类思考和决策、理解复杂的业务逻辑、处理超大型代码库时的全局架构理解。

**核心差异：** Agentic Loop（代理循环）—— ClaudeCode 不是简单的一问一答，而是自主迭代完成任务。你描述需求，它规划、执行、验证、修正，直到目标达成。

ClaudeCode官方文档：https://code.claude.com/docs/en/overview

## 不要和要

由于ClaudeCode的背后仍是LLM，因此需要遵循一些简单的道理让我们不要踩坑。

**不要做什么**

- 不要从RAG开始
- 不要从MCP开始

RAG 和 MCP 是进阶功能，复杂度高。建议先掌握 CLAUDE.md、Plan 模式、Skill 等核心功能，再考虑使用它们。

**可以做什么**

- 从system prompt开始。`CLAUDE.md` 会作为提示语的一部分加入到每次的对话中，一些需要LLM注意和遵守的规则可以写在这个文件中。
- 从写计划开始
- 每一步都要验证。运行测试、检查代码、确认结果。
- 任务越小效果越好

## Plan模式

Plan 模式的价值：在执行前确定目标，避免方向错误。

**如何进入：** `/plan` 命令或 `Shift + Tab` 快捷键。

**工作流程：** 对话讨论 → 生成计划文件 → 用户确认 → 退出计划模式执行。

**plan 文件位置：** 默认 `~/.claude/plans`，可在系统设置中自定义。

大家使用对话式LLM时常常是直接告诉它我要做什么，但是只能一句句地输入，因此需求充满了不确定性。比如

> User：帮我写个办公管理系统
> LLM：好的，我来帮你生成整个系统
> User：用户页面缺少字段
> LLM：好的，我来给用户页面添加缺少的字段
> User：考勤模块缺少页面、功能、字段
> LLM：好的，我看一下确实缺少，我来修改

**具体案例：**

```
用户：制定计划，帮我创建一个简单的待办事项 CLI 工具，支持添加、列出、完成任务

ClaudeCode 进入 Plan 模式，生成计划：
1. 创建项目结构
2. 实现数据存储（JSON 文件）
3. 实现 add 命令
4. 实现 list 命令
5. 实现 done 命令
6. 添加测试

用户确认后，ClaudeCode 退出计划模式，开始执行。
```

如果已经熟练使用Plan模式，则可以直接告诉ClaudeCode先制定一个计划。然后阅读计划，和你的LLM讨论需要修改什么。

```
User：制定后端开发计划，包含checklist
LLM：已经在/plans生成计划文件backend-development-checklist.md， 请告诉我需要修改什么。
```

## CLAUDE.md

CLAUDE.md 是项目级系统提示语，每次对话都会加载。它让 Claude 了解项目规则、用户偏好、编码规范。

**文件位置：**
- 项目级：项目根目录下的 `CLAUDE.md`
- 全局级：`~/.claude/CLAUDE.md`

**优先级：** 项目级会覆盖全局级。

**建议：** 保持简洁，避免过长影响上下文。

**示例：**

```
# CLAUDE.md
## Plan Mode
- plan文件放到`./plans/`目录下
## User
- 称呼用户为Iron Man
```

## SKILL

Skill 扩展 Claude 的能力。创建一个 `SKILL.md` 文件，Claude 就会把它加入工具箱。当相关时 Claude 会自动使用，或者你可以直接用 `/skill-name` 调用。

> **IMPORTANT**: 不要担心使用skill-creator skill创建的skill会不会不够好，毕竟anthropics官方提供的skills也不全是自己写的，而是由LLM协助生成的。

**常见Skill结构**

```
my-skill/
├── SKILL.md           # 主指令（必需）
├── reference/       # 参考文档（按需加载）
├── examples/          # 示例文件
└── scripts/           # 可执行脚本
```

**如何使用：** `/skill-name` 调用，或让 Claude 根据描述自动加载。

**Skill 文件位置：**

| 位置 | 路径 | 适用范围 |
|------|------|----------|
| 个人 | `~/.claude/skills/<skill-name>/SKILL.md` | 所有项目 |
| 项目 | `.claude/skills/<skill-name>/SKILL.md` | 当前项目 |

**官方 Skills**

从 `https://github.com/anthropics/skills` 下载然后放到用户目录下 `~/.claude/skills/` 。

目前使用以下skill，根据需要尝试

| Skill            | 用途                                           |
| ---------------- | ---------------------------------------------- |
| `/skill-creator` | 创建自定义 Skill，按提示描述你想要的功能即可。 |
| `/docx`          | 操作Word文档                                   |

**Bundled Skills（内置）：**

| Skill | 用途 |
|-------|------|
| `/simplify` | 审查代码并优化（代码复用、质量、效率） |
| `/batch` | 大规模并行变更代码库 |
| `/debug` | 调试当前 Claude Code 会话 |
| `/loop` | 定时重复运行提示 |
| `/claude-api` | 加载 Claude API 参考材料 |

## Subagent

子代理（Subagent）是专门化的 AI 助手，处理特定类型的任务。每个子代理在独立的上下文窗口中运行，有自己的系统提示、工具访问权限和独立权限。

**好处：** 保持主对话上下文清晰、同时执行多个任务。

**要点**：

1. subagent是独立请求，每个都有自己的系统消息
2. 每个subagent都有自己的上下文窗口
3. 主会话为subagent写prompt，作为subagent的第一条user message
4. subagent完成工作后，将工作摘要返回给主会话

**注意**：

- 同时使用多个subagent看起来很强大，但是现实很复杂，独立任务效果较好，复杂关联任务较为复杂。

**如何使用**：

**1. 查看可用子代理**

```
/agents
```

**2. 使用子代理**

- **自动派遣**：Claude 根据任务描述和子代理的 `description` 字段自动决定是否派遣
- **手动指定**：在请求中明确指定子代理

```
使用 code-reviewer 子代理审查最近的代码变更
```

**3. 并行使用多个子代理**

```
研究 authentication、database 和 API 模块，使用独立的子代理并行执行
```

**4. 创建自定义子代理**

使用 `/agents` 命令，选择"Create new agent"，按提示配置：

- 名称和描述
- 可用工具
- 使用的模型
- 系统提示

**内置子代理：**

| 子代理 | 用途 |
|--------|------|
| Explore | 快速只读的代码搜索和分析 |
| Plan | 计划模式下的代码库研究 |
| general-purpose | 复杂多步骤任务 |

## 持续运行的秘密

![代理循环](https://mintcdn.com/claude-code/TBPmHzr19mDCuhZi/images/agentic-loop.svg?w=2500&fit=max&auto=format&n=TBPmHzr19mDCuhZi&q=85&s=9413880a191409ff3c81bafc8f7ab977)

**Agentic Loop 工作原理：** 思考 → 执行 → 观察结果 → 调整 → 再执行，直到任务完成。

**传统模式 vs Agentic Loop：**

| 模式         | 工作方式                                  | 用户角色            |
| ------------ | ----------------------------------------- | ------------------- |
| 传统一问一答 | 用户提问 → AI 回答 → 用户追问 → AI 再回答 | 每步指挥            |
| Agentic Loop | 用户描述目标 → AI 自主迭代 → 完成后汇报   | 目标描述 + 结果验收 |

**就像结对编程：** 你和 ClaudeCode 是两个程序员一起工作。你负责方向和决策，它负责执行细节。给它足够的上下文，信任它的过程，看到日志了解它在做什么。

## 本地ClaudeCode使用说明

- 需要单独申请ApiKey，`llmapp.tp-link.co.mcn` 的用户ApiKey有每小时限制

最后，ClaudeCode的官方有非常详细的文档，介绍了ClaudeCode如何使用，以及每个功能怎么用，想要上手可以直接看官方文档。

## 参考

[Claude Code Docs](https://code.claude.com/docs/en/overview)

[Inside Claude Code With Its Creator Boris Cherny](https://www.youtube.com/watch?v=PQU9o_5rHC4&t=1087s)

[Vibe Coding - Claude Code 7大进阶实战技巧指南](https://blog.csdn.net/yangshangwei/article/details/157941667)