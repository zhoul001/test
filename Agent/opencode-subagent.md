在 OpenCode 中，Subagent 是主 Agent 可以调用的**专用助手**，用于将复杂任务拆解给具备特定技能或权限的“专家”去处理。你既可以让主 Agent 自动委派，也可以通过 `@` 符号手动指定。

### 🧩 如何调用 Subagent

- **自动调用**：主 Agent 会根据 Subagent 的 `description`（描述），在遇到合适的任务时**自动**将它调用起来。因此，写清楚 Subagent 的描述至关重要。
- **手动调用**：在对话中直接 `@` 提及 Subagent 的名称即可。例如 `@Explore 帮我找一下所有与登录相关的文件`。这种方式让你能精确控制由哪个“专家”来处理当前问题。

### 🛠️ 内置 Subagent 与选择

OpenCode 内置了几个 Subagent，各有明确的权限和用途：

| Subagent | 核心用途 | 工具权限 | 适用场景 |
| :--- | :--- | :--- | :--- |
| **General** | 研究复杂问题，执行多步骤任务 | **完整权限**，可修改文件 | 需要“边查边改”的综合性开发任务 |
| **Explore** | 快速探索代码库 | **只读**，无法修改文件 | 按模式查找文件、搜索关键词、回答代码库相关问题 |

> **注意**：`General` 拥有完整工具权限，适合执行实际修改；而 `Explore`  专为“只读调查”设计，能安全地帮你收集信息而不会意外改动代码。

### ✍️ 自定义 Subagent

如果内置的 Subagent 不能满足需求，你可以创建自己的专用代理。配置方式有两种：

**方式一：通过 `opencode.json` 配置**
```json
{
  "agents": {
    "my-reviewer": {
      "description": "用于代码审查的只读代理",
      "mode": "subagent",
      "model": "anthropic/claude-sonnet-5-5#high"
    }
  }
}
```

**方式二：通过 Markdown 文件定义**
在 `.opencode/agent/`（项目级）或 `~/.config/opencode/agent/`（全局）目录下创建 `.md` 文件，文件名即为代理名称。例如创建 `review.md`，就得到了一个名为 `review` 的 Subagent。

`description` 是**必填项**，主 Agent 依赖它来决定何时自动调用该 Subagent。

### 🚀 关键技巧：并行调用 Subagent

Subagent 的一大优势是**并行处理**。在**同一条消息**中发起多个 `task()` 调用，即可让多个 Subagent 同时工作，能大幅缩短多组件功能的实现时间。

```markdown
task(subagent_type="CoderAgent", description="创建 auth 服务", prompt="...")
task(subagent_type="CoderAgent", description="创建 user 服务", prompt="...")
```

**⚠️ 并行调用的硬性前提**：任务必须**完全独立**，不能操作同一个文件或共享可变状态，否则会产生冲突。同时，OpenCode 对并行数有上限，通常**同时活跃的 Subagent 不超过 10 个**，实际有效的并行度可能更低。

### 💡 使用要点

- **描述决定自动调用**：主 Agent 是根据 `description` 来判断何时调用 Subagent 的，因此描述应清晰、具体地说明该 Subagent 的专长和适用场景。
- **善用只读代理**：在需要广泛搜索或调研时，优先使用 `Explore`，避免 `General` 在调查过程中意外修改文件。
- **并行前先加载共享上下文**：如果多个并行任务需要相同的背景信息（如编码规范、安全策略），应在发起并行调用**之前**，在主会话中**一次性**读取这些内容，避免每个 Subagent 重复加载。
- **导航子会话**：Subagent 会创建独立的子会话。你可以使用 `<Leader>+Right` / `<Leader>+Left`（或自定义快捷键）在父会话与各个子会话之间循环切换，查看它们的执行过程。